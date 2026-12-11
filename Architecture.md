# hr-bank 도메인 설계, ERD, 배치 프로세스

hr-bank의 도메인 모듈 구성, 데이터베이스 구조(ERD), 데이터 백업 배치가 실행되는 흐름을 정리한 문서다. 2026-12-11 `develop` 기준이며, 스키마는 `src/main/resources/hrbank.sql`, 배치는 `BasicBackupService`를 따른다. 설계 결정의 배경은 [ADR 문서](ADR)에 있다.

## 목차

1. [도메인 모듈 설계](#1-도메인-모듈-설계)
   - [1-1. 도메인 모듈 목록](#1-1-도메인-모듈-목록)
   - [1-2. 모듈 의존 관계](#1-2-모듈-의존-관계)
   - [1-3. 모듈 내부 계층](#1-3-모듈-내부-계층)
   - [1-4. 공통 모듈](#1-4-공통-모듈)
2. [ERD](#2-erd)
   - [2-1. 관계도](#2-1-관계도)
   - [2-2. 테이블 정의](#2-2-테이블-정의)
   - [2-3. 관계와 삭제 규칙](#2-3-관계와-삭제-규칙)
   - [2-4. 설계 포인트](#2-4-설계-포인트)
3. [배치 프로세스 플로우](#3-배치-프로세스-플로우)
   - [3-1. 실행 경로](#3-1-실행-경로)
   - [3-2. 전체 흐름](#3-2-전체-흐름)
   - [3-3. 단계별 설명](#3-3-단계별-설명)
   - [3-4. 백업 상태 전이](#3-4-백업-상태-전이)
   - [3-5. 트랜잭션 경계](#3-5-트랜잭션-경계)

---

## 1. 도메인 모듈 설계

### 1-1. 도메인 모듈 목록

| 모듈 | 책임 | API | 주요 클래스 |
|---|---|---|---|
| 부서 | 부서 등록·수정·삭제·검색, 소속 직원 수 집계 | `/api/departments` | `DepartmentController`, `BasicDepartmentService`, `DepartmentRepository(Impl)`, `Department` |
| 직원 | 직원 등록·수정·삭제·검색, 사원번호 발급, 프로필 이미지 연결 | `/api/employees` | `EmployeeController`, `BasicEmployeeService`, `EmployeeRepository(Impl)`, `Employee` |
| 대시보드 | 직원 수, 기간별 추이, 부서·직함별 분포 | `/api/employees/count`, `/api/employees/stats/*` | `EmployeeCountController`, `BasicEmployeeCountService` |
| 변경 이력 | 직원 등록·수정·삭제 이력 기록, 변경 전후 비교, 이력 검색 | `/api/change-logs` | `ChangeLogController`, `BasicChangeLogService`, `ChangeLogRepository(Impl)`, `ChangeLog`, `ChangeLogDiff`, `EmployeeDiffCalculator` |
| 데이터 백업 | 수동·자동 백업 실행, 변경 감지, CSV 생성, 이력 조회 | `/api/backups` | `BackupController`, `BackUpScheduler`, `BasicBackupService` 외 백업 서비스 6개, `BackupRepository(Impl)`, `Backup` |
| 파일 | 파일 저장·삭제·다운로드, 메타데이터 관리 | `/api/files` | `FileController`, `BasicStoredFileService`, `FileStorage`, `LocalFileStorage`, `StoredFile` |

### 1-2. 모듈 의존 관계

화살표는 "왼쪽 모듈이 오른쪽 모듈을 사용한다"는 뜻이다.

```
                      ┌──────────────┐
                      │    대시보드    │
                      └──────┬───────┘
                             │ 직원 수 집계
                             ▼
┌──────────┐  소속 부서   ┌──────────────┐  이력 기록   ┌──────────────┐
│   부서    │◀────────────│     직원      │────────────▶│   변경 이력    │
└──────────┘             └──────┬───────┘             └──────────────┘
     ▲                          │ 프로필 이미지                ▲
     │ 소속 직원 수 / 삭제 가능 여부 │                            │
     └──────────────────────────┤                            │
                                ▼                            │
                         ┌──────────────┐                    │
                         │     파일      │                    │
                         └──────────────┘                    │
                                ▲                            │
                                │ CSV·로그 저장                │ 변경 여부 확인
                         ┌──────┴───────┐                    │
                         │  데이터 백업   │────────────────────┘
                         └──────────────┘
                           │ 직원 CSV 조회, 부서 수정 시각 확인
                           └──────────▶ 직원 · 부서 (Repository)
```

- **부서 → 직원**: 부서 서비스가 `EmployeeRepository`로 소속 직원 수를 세고, 직원이 있으면 삭제를 막는다.
- **직원 → 부서·파일·변경 이력**: 직원은 부서에 속하고, 프로필 이미지를 파일 모듈에 저장하며, 등록·수정·삭제할 때마다 변경 이력을 남긴다.
- **데이터 백업 → 변경 이력·직원·부서·파일**: 마지막 성공 백업 이후의 변경 이력과 부서 수정 시각으로 백업 필요 여부를 판단하고, 직원 전체를 CSV로 만들어 파일 모듈에 저장한다.
- **파일**은 다른 도메인을 모르는 공통 모듈이다. 용도(`PROFILE_IMAGE`, `BACKUP_CSV`, `BACKUP_LOG`)만 구분한다.
- **변경 이력**은 직원 엔티티를 참조하지 않는다. 사번과 이름을 값으로 복사해 저장하므로 직원이 삭제돼도 이력이 남는다.

### 1-3. 모듈 내부 계층

모든 도메인은 같은 계층 구조를 따른다.

```
Controller ── 요청 검증, 응답 변환 (dto/request, dto/response)
    │
    ▼
Service (인터페이스) ── Basic*Service (구현체, service/basic)
    │        업무 규칙, 트랜잭션, ErrorCode 예외
    ├──────────▶ Mapper (MapStruct, Entity ↔ DTO)
    ▼
Repository ── JpaRepository + *RepositoryCustom ── *RepositoryImpl (QueryDSL)
    │
    ▼
Entity (entity, entity/type) ── PostgreSQL
```

### 1-4. 공통 모듈

| 패키지 | 역할 |
|---|---|
| `exception` | `ErrorCode`, `BusinessException`, `GlobalExceptionHandler` (전 도메인 공통 오류 응답) |
| `config` | `QuerydslConfig`(JPAQueryFactory), `SchedulingConfig`(@EnableScheduling), 요청 파라미터 컨버터 |
| `storage` | `FileStorage` 인터페이스와 `LocalFileStorage` 구현 (디스크 입출력) |
| `util` | `ClientIpExtractor`(요청자 IP), `EmployeeDiffCalculator`(변경 전후 비교) |
| `dto/response` | `CursorPageResponse<T>`, `ErrorResponse` 등 공통 응답 |

---

## 2. ERD

### 2-1. 관계도

```
┌─────────────────────────┐          ┌──────────────────────────────┐
│ department              │          │ file_metadata                │
├─────────────────────────┤          ├──────────────────────────────┤
│ PK id            BIGINT │          │ PK id                 BIGINT │
│ UK name    VARCHAR(100) │          │    file_name    VARCHAR(255) │
│    description     (500)│          │    content_type VARCHAR(100) │
│    established_date DATE│          │    size               BIGINT │
│    created_at TIMESTAMPTZ│         │ UK storage_path VARCHAR(500) │
│    updated_at TIMESTAMPTZ│         │    purpose       VARCHAR(20) │
└────────────┬────────────┘          │    created_at    TIMESTAMPTZ │
             │ 1                     └───────┬──────────────┬───────┘
             │                               │ 1            │ 1
             │ N                             │ 0..1         │ 0..1
┌────────────┴────────────────────────┐      │              │
│ employee                            │      │              │
├─────────────────────────────────────┤      │              │
│ PK id                        BIGINT │      │              │
│    name                 VARCHAR(50) │      │              │
│ UK email               VARCHAR(255) │      │              │
│ UK employee_number      VARCHAR(30) │      │              │
│ FK department_id             BIGINT │      │              │
│    position             VARCHAR(50) │      │              │
│    hire_date                   DATE │      │              │
│    status               VARCHAR(20) │      │              │
│ FK,UK profile_image_id       BIGINT ├──────┘              │
│    resigned_at                 DATE │                     │
│    created_at / updated_at          │                     │
└─────────────────────────────────────┘                     │
                                                            │
┌─────────────────────────────────────┐   ┌─────────────────┴───────────┐
│ change_log                          │   │ backup                      │
├─────────────────────────────────────┤   ├─────────────────────────────┤
│ PK id                        BIGINT │   │ PK id                BIGINT │
│    type                 VARCHAR(20) │   │    worker       VARCHAR(45) │
│    employee_number      VARCHAR(30) │   │    started_at   TIMESTAMPTZ │
│    employee_name        VARCHAR(50) │   │    ended_at     TIMESTAMPTZ │
│    memo                VARCHAR(500) │   │    status       VARCHAR(20) │
│    ip_address           VARCHAR(45) │   │ FK,UK file_id        BIGINT │
│    changed_at           TIMESTAMPTZ │   └─────────────────────────────┘
└────────────┬────────────────────────┘
             │ 1
             │ N
┌────────────┴────────────────────────┐
│ change_log_diff                     │      시퀀스: employee_number_seq
├─────────────────────────────────────┤      (사원번호 순번 발급)
│ PK id                        BIGINT │
│ FK change_log_id             BIGINT │
│    property_name        VARCHAR(50) │
│    before_value        VARCHAR(500) │
│    after_value         VARCHAR(500) │
└─────────────────────────────────────┘
```

`change_log.employee_number`는 외래 키가 아니다. 직원이 삭제돼도 이력이 남도록 값을 복사해 둔다.

### 2-2. 테이블 정의

**department** — 부서

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `id` | BIGSERIAL | PK | |
| `name` | VARCHAR(100) | NOT NULL, UNIQUE | 부서 이름 |
| `description` | VARCHAR(500) | | 부서 설명 |
| `established_date` | DATE | NOT NULL | 설립일 |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL | 생성·수정 시각 (JPA Auditing). `updated_at`은 백업 변경 감지에 쓰인다 |

**employee** — 직원

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `id` | BIGSERIAL | PK | |
| `name` | VARCHAR(50) | NOT NULL | 이름 |
| `email` | VARCHAR(255) | NOT NULL, UNIQUE | 이메일 |
| `employee_number` | VARCHAR(30) | NOT NULL, UNIQUE | 사원번호 `EMP-YYNNNN` |
| `department_id` | BIGINT | NOT NULL, FK → department | 소속 부서 |
| `position` | VARCHAR(50) | NOT NULL | 직함 |
| `hire_date` | DATE | NOT NULL | 입사일 |
| `status` | VARCHAR(20) | NOT NULL, 기본 `ACTIVE` | `ACTIVE`, `ON_LEAVE`, `RESIGNED` |
| `profile_image_id` | BIGINT | UNIQUE, FK → file_metadata | 프로필 이미지 (없을 수 있음) |
| `resigned_at` | DATE | | 퇴사 처리일 |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL | 생성·수정 시각 |

**change_log** — 직원 변경 이력

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `id` | BIGSERIAL | PK | |
| `type` | VARCHAR(20) | NOT NULL | `CREATED`, `UPDATED`, `DELETED` |
| `employee_number` | VARCHAR(30) | NOT NULL | 변경 당시 사번 (값 복사) |
| `employee_name` | VARCHAR(50) | NOT NULL | 변경 당시 이름 (값 복사) |
| `memo` | VARCHAR(500) | | 수정 메모 |
| `ip_address` | VARCHAR(45) | NOT NULL | 요청자 IP (IPv6 길이까지) |
| `changed_at` | TIMESTAMPTZ | NOT NULL | 변경 일시 |

인덱스: `(changed_at, id)`, `(ip_address, id)` — 정렬·커서 조회용, `(employee_number)` — 사번 검색용

**change_log_diff** — 변경 항목별 전후 값

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `id` | BIGSERIAL | PK | |
| `change_log_id` | BIGINT | NOT NULL, FK → change_log (CASCADE) | 소속 이력 |
| `property_name` | VARCHAR(50) | NOT NULL | 바뀐 항목 (예: 직함) |
| `before_value` / `after_value` | VARCHAR(500) | | 변경 전·후 값 |

인덱스: `(change_log_id)`

**backup** — 백업 이력

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `id` | BIGSERIAL | PK | |
| `worker` | VARCHAR(45) | NOT NULL | 요청자 IP 또는 `system`(자동 백업) |
| `started_at` | TIMESTAMPTZ | NOT NULL | 시작 시각 |
| `ended_at` | TIMESTAMPTZ | | 종료 시각 (진행 중이면 NULL) |
| `status` | VARCHAR(20) | NOT NULL | `IN_PROGRESS`, `COMPLETED`, `FAILED`, `SKIPPED` |
| `file_id` | BIGINT | UNIQUE, FK → file_metadata | 성공 시 CSV, 실패 시 로그 파일 |

**file_metadata** — 파일 메타데이터 (엔티티 이름 `StoredFile`)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `id` | BIGSERIAL | PK | |
| `file_name` | VARCHAR(255) | NOT NULL | 원래 파일 이름 |
| `content_type` | VARCHAR(100) | NOT NULL | MIME 타입 |
| `size` | BIGINT | NOT NULL | 바이트 크기 |
| `storage_path` | VARCHAR(500) | NOT NULL, UNIQUE | 저장소 안의 경로 |
| `purpose` | VARCHAR(20) | NOT NULL | `PROFILE_IMAGE`, `BACKUP_CSV`, `BACKUP_LOG` |
| `created_at` | TIMESTAMPTZ | NOT NULL | 저장 시각 |

### 2-3. 관계와 삭제 규칙

| 관계 | 카디널리티 | 외래 키 | 삭제 규칙 | 의미 |
|---|---|---|---|---|
| department — employee | 1 : N | `employee.department_id` | RESTRICT | 소속 직원이 있는 부서는 지울 수 없다 (서비스에서도 먼저 검사) |
| file_metadata — employee | 1 : 0..1 | `employee.profile_image_id` (UNIQUE) | RESTRICT | 연결된 프로필 파일 정보는 직원보다 먼저 지울 수 없다 |
| file_metadata — backup | 1 : 0..1 | `backup.file_id` (UNIQUE) | RESTRICT | 백업에 연결된 CSV·로그는 지울 수 없다 |
| change_log — change_log_diff | 1 : N | `change_log_diff.change_log_id` | CASCADE | 이력을 지우면 항목별 전후 값도 함께 지워진다 |
| employee ··· change_log | 논리적 1 : N | 없음 (사번 값 복사) | — | 직원이 삭제돼도 이력은 남는다 |

### 2-4. 설계 포인트

- **이력의 독립성**: `change_log`는 직원을 외래 키로 참조하지 않고 사번·이름을 복사한다. 직원 삭제 후에도 "누가 무엇을 바꿨는지"를 볼 수 있다.
- **파일 1:1 연결**: `profile_image_id`, `file_id`에 UNIQUE를 걸어 파일 하나가 여러 곳에 연결되지 않게 했다.
- **RESTRICT 기본값**: 연결된 데이터가 있는 행은 DB가 삭제를 막아, 서비스 검사를 놓쳐도 데이터가 깨지지 않는다.
- **시퀀스 사번**: `employee_number_seq`가 겹치지 않는 순번을 발급한다.
- **커서 조회용 인덱스**: 변경 이력은 `(정렬 값, id)` 복합 인덱스로 커서 페이지네이션을 받친다.
- **스키마 관리**: 테이블은 `hrbank.sql`로 만들고, 애플리케이션은 시작할 때 엔티티와 일치하는지만 검증한다 (`ddl-auto: validate`).

---

## 3. 배치 프로세스 플로우

hr-bank의 배치는 **직원 데이터 백업** 하나다. 전체 직원을 CSV 파일로 저장하고, 결과를 백업 이력으로 남긴다.

### 3-1. 실행 경로

| 경로 | 실행 주체 | 작업자(`worker`) | 중복 실행 시 |
|---|---|---|---|
| 자동 백업 | `BackUpScheduler` — `@Scheduled(cron = "${hrbank.backup.cron:0 0 * * * *}")`, 기본 매시 정각 | `system` | 이번 회차를 건너뛰고 로그만 남긴다 |
| 수동 백업 | `POST /api/backups` | 요청자 IP | 409 `BACKUP_ALREADY_IN_PROGRESS` |

두 경로 모두 같은 `BackupService.runBackup(worker)`를 호출한다.

### 3-2. 전체 흐름

```
   [자동] BackUpScheduler (매시 정각)        [수동] POST /api/backups
                 │                                    │
                 └──────────────┬─────────────────────┘
                                ▼
                 ┌──────────────────────────────┐
                 │ ① 실행권 획득                  │  Semaphore(1).tryAcquire()
                 └──────────────┬───────────────┘
                     실패 ◀─────┤ 성공
          (자동: 건너뜀 / 수동: 409)  │
                                ▼
                 ┌──────────────────────────────┐
                 │ ② 백업 필요 여부 판단            │  마지막 COMPLETED 백업의 started_at 이후
                 │                              │  변경 이력 또는 부서 수정이 있는가?
                 └──────────────┬───────────────┘
                    변경 없음 ◀──┤ 변경 있음 (또는 첫 백업)
                       │        ▼
                       │  ┌──────────────────────────────┐
                       │  │ ③ IN_PROGRESS 이력 저장·커밋    │  REQUIRES_NEW
                       │  └──────────────┬───────────────┘
                       │                 ▼
                       │  ┌──────────────────────────────┐
                       │  │ ④ 직원 CSV 생성                │  임시 파일에 BOM + 헤더
                       │  │   500명씩 ID 순으로 조회해 기록   │  (메모리에 전체를 올리지 않음)
                       │  └──────────────┬───────────────┘
                       │                 ▼
                       │  ┌──────────────────────────────┐
                       │  │ ⑤ CSV 파일 저장                │  file_metadata(BACKUP_CSV)
                       │  │   임시 파일 삭제                │  + 디스크 저장
                       │  └──────────────┬───────────────┘
                       │       예외 ◀────┤ 성공
                       │        │        ▼
                       │        │  ┌──────────────────────────────┐
                       │        │  │ ⑥ COMPLETED 처리·커밋          │  행 잠금 후 CSV 연결,
                       │        │  └──────────────┬───────────────┘  ended_at 기록
                       │        │       예외 ◀────┤
                       │        ▼                │
                       │  ┌──────────────────────────────┐
                       │  │ ⑦ 실패 처리                    │  미연결 CSV 삭제
                       │  │   .log 파일 저장, FAILED 커밋    │  로그 파일을 이력에 연결
                       │  └──────────────┬───────────────┘
                       ▼                 │
          ┌──────────────────────┐       │
          │ SKIPPED 이력 저장·커밋 │       │
          └───────────┬──────────┘       │
                      └────────┬─────────┘
                               ▼
                 ┌──────────────────────────────┐
                 │ ⑧ 실행권 반환 (finally)         │
                 └──────────────┬───────────────┘
                                ▼
                       BackupDto 반환
```

### 3-3. 단계별 설명

| 단계 | 담당 | 내용 |
|---|---|---|
| ① 실행권 획득 | `BasicBackupService` | `Semaphore(1)`로 수동·자동 백업이 동시에 돌지 않게 한다. 단일 인스턴스 기준이다. |
| ② 필요 여부 판단 | `BasicBackupRequirementService` | 마지막 `COMPLETED` 백업의 **시작 시각** 이후에 변경 이력이 있거나, 소속 직원이 있는 부서가 수정됐으면 백업한다. 성공한 백업이 없으면 무조건 백업한다. 시작 시각 기준이라 백업 도중의 변경도 다음 백업에서 잡힌다. |
| 생략 | `BasicBackupSkipService` | 변경이 없으면 `SKIPPED` 이력(시작·종료 시각 포함)만 남기고 끝낸다. |
| ③ 진행 이력 | `BasicBackupHistoryService.createInProgress` | `IN_PROGRESS`를 별도 트랜잭션으로 먼저 커밋해, CSV를 만드는 동안 다른 요청에서 진행 상태를 볼 수 있다. |
| ④ CSV 생성 | `BasicEmployeeCsvExportService`, `EmployeeCsvWriter` | 임시 파일에 UTF-8 BOM을 쓰고, 직원을 ID 순으로 500명씩 조회해 한 행씩 기록한다. 쉼표·따옴표·줄바꿈이 있는 값은 따옴표로 감싼다. |
| ⑤ 파일 저장 | `BasicBackupCsvStorageService`, `BasicStoredFileService` | 임시 파일 크기를 재고 공통 파일 서비스로 `backup-{id}.csv`를 저장한다. 성공·실패와 관계없이 임시 파일은 지운다. |
| ⑥ 완료 처리 | `BasicBackupHistoryService.completeBackup` | 별도 트랜잭션에서 `findByIdForUpdate`로 백업 행을 잠그고, `COMPLETED`·종료 시각·CSV 파일을 기록해 커밋한다. |
| ⑦ 실패 처리 | `BasicBackupFailureService` | 저장됐지만 연결되지 않은 CSV를 지우고, 오류 내용을 `backup-{id}-failure.log`로 저장한 뒤 `FAILED`로 바꾼다. 로그 저장에 실패해도 `FAILED` 이력은 남는다. 이미 `COMPLETED`된 행은 바꾸지 않는다. |
| ⑧ 실행권 반환 | `BasicBackupService` | 예외가 나도 `finally`에서 반환해 다음 백업이 막히지 않는다. |

### 3-4. 백업 상태 전이

```
            (변경 없음)
   시작 ─────────────────────────────▶ SKIPPED
     │
     │ (변경 있음)
     ▼
 IN_PROGRESS ── CSV 저장·완료 처리 성공 ──▶ COMPLETED   (file_id = CSV)
     │
     └──────── 처리 중 예외 ─────────────▶ FAILED      (file_id = 실패 로그, 없을 수 있음)
```

- `SKIPPED`, `COMPLETED`, `FAILED`는 최종 상태이고 다시 바뀌지 않는다.
- 상태 전환은 `Backup` 엔티티의 `complete()`, `fail()`이 맡고, `IN_PROGRESS`가 아닌 행에 호출하면 예외를 던진다.
- 백업 필요 여부 판단과 `GET /api/backups/latest`의 기본값은 `COMPLETED` 이력을 기준으로 한다.

### 3-5. 트랜잭션 경계

```
runBackup()                      @Transactional(NOT_SUPPORTED) — 흐름만 조율, 트랜잭션 없음
 ├─ createSkipped()              @Transactional ── 새 트랜잭션으로 커밋
 ├─ createInProgress()           REQUIRES_NEW ── 커밋
 ├─ saveEmployeeCsv()
 │   └─ storedFileService.save() 파일 메타데이터 커밋 (롤백되면 디스크 파일 정리)
 ├─ completeBackup()             @Transactional ── 행 잠금 → COMPLETED 커밋
 └─ recordFailure()              NOT_SUPPORTED
     ├─ storedFileService.save() 실패 로그 저장
     └─ failBackup()             REQUIRES_NEW ── 행 잠금 → FAILED 커밋
```

`runBackup`에 트랜잭션이 없으므로 `@Transactional`인 단계도 각자 새 트랜잭션을 열어 따로 커밋한다. `REQUIRES_NEW`인 단계는 바깥 트랜잭션이 있어도 항상 따로 커밋된다. 단계마다 따로 커밋하기 때문에, 중간에 실패해도 그때까지의 이력(`IN_PROGRESS`, `FAILED`)이 남는다. 서버가 강제 종료되면 `IN_PROGRESS` 이력이 남을 수 있는데, 이를 정리하는 작업은 아직 없다. → [ADR-010](ADR#adr-010-백업-단계별-트랜잭션-경계-분리-45-46), [ADR-011](ADR#adr-011-백업-중복-실행-방지-54)
