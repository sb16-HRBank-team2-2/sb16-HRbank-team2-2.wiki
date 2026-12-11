# Backup API Guide

## 백업 API 코드 정리

HR Bank의 백업 요청이 Controller에서 Service와 Repository를 거쳐 이력과 파일을 남기는 과정을 설명한다. 코드와 리뷰는 `develop`의 `20ffbc1` 기준이다.

## 목차

1. [전체 구조와 요청 흐름](#1-전체-구조와-요청-흐름)
2. [Controller](#2-controller)
3. [Service](#3-service)
4. [Repository](#4-repository)
5. [Entity와 DTO](#5-entity와-dto)
6. [예외 처리](#6-예외-처리)
7. [한 번에 따라가 보기](#7-한-번에-따라가-보기)
8. [코드 리뷰](#8-코드-리뷰)
9. [API 호출 예제](#9-api-호출-예제)

## 1. 전체 구조와 요청 흐름

```text
POST /api/backups → BackupController ─┐
BackUpScheduler → worker = system ────┴→ BackupService → BasicBackupService
  ├─ BackupSkipService → BackupRequirementService
  ├─ BackupHistoryService → BackupRepository, ChangeLogRepository, DepartmentRepository
  ├─ BackupCsvStorageService → EmployeeCsvExportService → EmployeeRepository
  └─ BackupFailureService → 로그 저장과 실패 이력 갱신

GET /api/backups, /api/backups/latest
  → BackupController → BackupQueryService → BasicBackupQueryService
  → BackupRepository → JPA 쿼리 메서드 또는 QueryDSL 커스텀 조회

GET /api/files/{id}/download → FileController → StoredFileService
```

수동 요청과 스케줄러는 같은 실행 서비스에 들어간다. 조회는 별도 서비스로 처리하므로 CSV 작성 도중에도 이미 커밋된 진행 이력을 확인할 수 있다. 스케줄러의 기본값은 매시 정각이며 `HRBANK_BACKUP_CRON`으로 조정한다. [BackUpScheduler.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/scheduler/BackUpScheduler.java)

## 2. Controller

`@RequiredArgsConstructor`로 두 서비스 인터페이스를 주입받는다. POST는 요청 본문 없이 공통 `ClientIpExtractor`에서 작업자 IP를 얻어 `runBackup`에 전달한다. 목록 GET은 `@ModelAttribute BackupSearchRequest`로 쿼리 파라미터를 묶는다. 최신 GET은 결과가 비어 있으면 `NullNode`를 사용해 HTTP 200 본문에 JSON `null`을 보낸다. [BackupController.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/controller/BackupController.java)

## 3. Service

### 3-1. 실행권과 트랜잭션

```java
// 수동·자동 요청이 같은 실행권을 사용하도록 공통 서비스에서 획득한다.
if (!backupPermit.tryAcquire()) {
    throw new BusinessException(ErrorCode.BACKUP_ALREADY_IN_PROGRESS);
}
try {
    return executeBackup(worker);
} finally {
    backupPermit.release();
}
```

실행 흐름은 `NOT_SUPPORTED`로 전체를 한 DB 트랜잭션에 묶지 않는다. `createInProgress`는 `REQUIRES_NEW`로 먼저 커밋한다. 완료와 실패는 같은 백업 ID를 잠금 조회한 뒤 상태를 변경한다. 잠금 조회는 한 이력의 갱신을 보호하고, 세마포어는 한 앱 인스턴스에서 여러 백업의 실행이 겹치는 것을 막는다. [BasicBackupService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupService.java) · [BasicBackupHistoryService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupHistoryService.java)

### 3-2. 백업 필요 여부와 늦은 커밋

미처리 직원 변경이나 소속 직원이 있는 부서의 미처리 이름 변경이 있으면 백업한다. 그런 변경이 없으면 최신 완료 이력을 찾아 파일 크기와 읽기 가능 여부를 확인한다. 정상 파일이 있으면 `SKIPPED` 이력을 남긴다. [BasicBackupRequirementService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupRequirementService.java)

CSV 작성 전에 미처리 변경 이력 ID들과 부서 리비전을 읽어 둔다. 완료 시 그때 읽은 직원 변경만 처리 완료로 표시하고, 부서 리비전은 읽어 둔 값과 현재 값이 같을 때 비운다. 예를 들어 백업 중에 부서명 변경 트랜잭션이 늦게 커밋되면 새 리비전이 대기로 남아 다음 백업에서 반영된다. 변경 시각과 실제 커밋 순서가 달라져도 다음 실행이 변경을 확인할 수 있게 한 설계다. [BasicBackupHistoryService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupHistoryService.java)

### 3-3. CSV 작성과 실패 처리

직원을 ID 기준으로 500명씩 조회하고, 각 배치를 출력 스트림에 순서대로 쓴다. 전체 직원을 메모리에 펼쳐 두는 대신 한 배치씩 처리한다. 임시 CSV를 공통 파일 저장 서비스에 넘긴 뒤 임시 파일을 정리한다. [BasicEmployeeCsvExportService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicEmployeeCsvExportService.java) · [BasicBackupCsvStorageService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupCsvStorageService.java)

CSV 저장 뒤 이력 연결이 실패하면 새로 만든 미연결 CSV의 삭제를 시도한다. 실패 로그를 저장할 수 있으면 해당 ID를 `FAILED` 이력에 연결한다. 로그 저장 실패 시에도 실패 상태와 종료 시각을 기록한다. [BasicBackupFailureService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupFailureService.java)

### 3-4. 조회와 DTO 변환

`BasicBackupQueryService`는 날짜 범위와 페이지 크기를 검증하고, 상태와 정렬 문자열을 enum으로 변환한다. 읽기 트랜잭션 안에서 `Backup`의 파일 ID까지 읽어 `BackupDto`를 만든다. 최신 백업에서는 기본 상태를 `COMPLETED`로 정한다. [BasicBackupQueryService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupQueryService.java)

## 4. Repository

### 4-1. JPA와 QueryDSL

`BackupRepository`는 기본 JPA 연산과 `findFirstByStatusOrderByStartedAtDescIdDesc` 같은 쿼리 메서드를 제공한다. 동적 검색은 `BackupRepositoryCustom`과 `BackupRepositoryImpl`로 처리한다. QueryDSL의 `.where(...)`에는 작업자 부분 일치, 시작 시각의 양쪽 경계, 상태 완전 일치를 전달한다. 조건이 없으면 해당 조건만 빠지고, 나머지는 AND로 결합된다. [BackupRepository.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/repository/BackupRepository.java) · [BackupRepositoryImpl.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/repository/BackupRepositoryImpl.java)

### 4-2. 정렬과 커서

```java
// 정렬값이 같을 때 ID를 비교해 페이지 경계에 걸친 행도 이어서 가져온다.
BooleanExpression nextValue = ascending ? path.gt(value) : path.lt(value);
return nextValue.or(path.eq(value).and(nextId));
```

예를 들어 시작 시각 내림차순이면 마지막 행보다 더 이른 이력이나, 같은 시각에 ID가 더 작은 이력이 다음에 온다. 종료 시각 정렬에서는 NULL이 마지막이다. NULL 구간으로 들어간 뒤에는 종료 시각이 없는 행끼리 ID를 비교한다.

요청 크기보다 한 건 더 조회해 다음 페이지 유무를 판단한다. 전체 건수 쿼리에는 커서 조건을 빼므로 페이지를 이동해도 같은 검색 범위의 총건수를 돌려준다. `idAfter`만 오면 해당 행에서 정렬값을 복원하고, `cursor`만 오면 400을 반환한다. [BackupRepositoryImpl.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/repository/BackupRepositoryImpl.java)

## 5. Entity와 DTO

`Backup`은 작업자, 시작·종료 시각, 상태와 파일 참조를 보관한다. 완료·실패 전이를 엔티티 메서드에 모아 진행 중인 이력만 전이하도록 검사한다. 응답 DTO의 `fileId`는 연결 파일의 ID이며 다운로드 경로에 사용한다. 요청 DTO는 기본 페이지 크기 10과 `startedAt DESC`를 제공한다. [Backup.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/entity/Backup.java) · [BackupSearchRequest.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/dto/request/BackupSearchRequest.java) · [BackupDto.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/dto/response/BackupDto.java)

## 6. 예외 처리

잘못된 날짜 범위나 커서는 서비스 또는 저장소에서 `BusinessException`으로 전달한다. `GlobalExceptionHandler`가 오류 코드의 HTTP 상태에 맞춰 공통 오류 응답을 만든다. 이미 다른 백업이 실행 중인 수동 요청은 409를 받고, 실행 중 백업 자체가 실패하면 먼저 실패 이력을 기록한 뒤 컨트롤러가 500으로 응답한다. [ErrorCode.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/exception/ErrorCode.java) · [GlobalExceptionHandler.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/exception/GlobalExceptionHandler.java)

## 7. 한 번에 따라가 보기

1. 테스트 직원의 직함을 변경하고 `POST /api/backups`를 요청한다.
2. 실행권을 획득하고 미처리 변경을 확인한다. 진행 이력을 먼저 커밋한 뒤 변경 목록을 읽고 CSV를 쓴다.
3. 완료 처리에서 파일을 이력에 연결하고 반영한 변경을 처리 완료로 표시한다.
4. 응답의 `fileId`로 다운로드하고 새 직함을 확인한다. 변경 없이 한 번 더 요청하면 파일이 정상인 경우 `SKIPPED`가 반환된다.
5. `GET /api/backups/latest`는 기본값으로 완료 이력을 찾으므로, 방금 생긴 생략 이력보다 직전 완료 백업을 보여 준다.

## 8. 코드 리뷰

### 8-1. 잘된 점

- 진행 이력 커밋과 파일 작업을 분리해 백업 중에도 화면에서 진행 상태를 조회할 수 있다.
- 파일 저장, 성공·실패 상태 전이, 조회 책임이 각각 분리되어 실패 지점별 테스트를 작성할 수 있다.
- 정렬값과 ID를 동시에 써서 같은 시각에 생성된 행을 안정적으로 이어서 조회한다. 응답 크기는 실제 `content` 개수로 계산한다.
- 직원과 부서 변경을 미처리 상태로 추적해 늦게 커밋한 변경을 다음 백업에서 다시 확인할 수 있다.

### 8-2. 개선 제안과 팀에서 확인할 점

- **날짜 필터**는 선택한 종료일을 자정으로 전송하면 그날 낮의 이력이 빠진다. API는 전달된 시각까지 포함하므로 화면의 날짜 선택을 하루 범위로 어떻게 변환할지 확인한다.
- **파일 처리 중 앱이 종료되는 경우**에는 예외 처리 블록이 실행되지 않을 수 있다. 오래된 진행 이력과 미연결 파일의 정리 주체를 정할 수 있다.
- **다중 인스턴스**에서는 앱 내부 세마포어의 실행권이 공유되지 않는다. 현재의 단일 백업 실행 인스턴스와 영속 저장소 전제를 변경할 경우 실행권 공유와 파일 접근 방식을 함께 검토한다.
- **데이터가 늘어나는 경우**에는 목록의 매 페이지 COUNT 비용과 CSV 생성 시간·저장소 사용량을 따로 측정한다. `BackupRepositoryCursorTest`, `BackupConcurrencyTest`, `BackupEmployeeFileIntegrationTest`를 보면 이 세 영역 중 조회 경계, 실행 중복, 파일 연동을 각각 어떻게 검증하는지 확인할 수 있다.

### 8-3. 리뷰 요약

백업의 핵심은 다른 요청에서도 진행 상태를 볼 수 있게 이력을 먼저 커밋하고, 파일 저장과 상태 전이를 단계별로 처리하는 데 있다. 조회 쪽에서는 정렬값과 ID가 함께 페이지 경계를 결정한다. 배포할 때는 기존 DB에 #157 마이그레이션이 적용됐는지 확인한다.

## 9. API 호출 예제

### API 목록

| Method | Path | 설명 |
| --- | --- | --- |
| POST | `/api/backups` | 수동 백업 실행 |
| GET | `/api/backups` | 백업 이력 검색, 정렬, 커서 페이지네이션 |
| GET | `/api/backups/latest` | 지정한 상태의 최신 백업 조회 |
| GET | `/api/files/{id}/download` | 백업 CSV 또는 실패 로그 다운로드 |

아래 예시는 로컬 서버 `http://localhost:8080`을 사용합니다.

### 1. 수동 백업 실행

`POST /api/backups`에 요청 본문 없이 호출합니다. 수동 실행의 작업자는 요청 IP로 기록됩니다. 자동 백업은 스케줄러가 기본적으로 매시 정각에 실행하며, 작업자는 `system`입니다.

```bash
curl -i -X POST 'http://localhost:8080/api/backups'
```

백업이 완료되면 HTTP 200으로 다음과 같은 응답을 받습니다.

```json
{
  "id": 42,
  "worker": "127.0.0.1",
  "startedAt": "2026-12-11T08:17:51Z",
  "endedAt": "2026-12-11T08:17:52Z",
  "status": "COMPLETED",
  "fileId": 17
}
```

| 상태 | 의미 | 파일 |
| --- | --- | --- |
| `IN_PROGRESS` | 백업 중이며 목록에서 조회 가능 | `fileId`와 `endedAt`은 `null` |
| `COMPLETED` | CSV 저장 완료 | `fileId`로 CSV 다운로드 |
| `SKIPPED` | 백업이 필요하지 않아 생략 | `fileId`는 `null` |
| `FAILED` | 백업 실패 | 실패 로그 저장에 성공하면 `fileId`로 다운로드 |

첫 성공 백업이 없거나 반영할 직원·부서명이 변경되면 백업을 실행합니다. 최신 완료 CSV를 읽을 수 없거나 저장한 크기와 다를 때도 새 백업을 생성합니다. 변경 없이 다시 실행하면 일반적으로 HTTP 200과 `SKIPPED`를 반환합니다. 다른 백업이 진행 중이면 수동 요청은 HTTP 409를 반환하고, 자동 실행은 해당 회차를 건너뜁니다. 실행 실패 시 이력은 `FAILED`로 남고 수동 요청은 HTTP 500을 반환합니다.

### 2. 백업 이력 조회

`GET /api/backups`는 전달한 검색 조건을 모두 만족하는 이력을 반환합니다.

| 파라미터 | 설명 | 기본값 |
| --- | --- | --- |
| `worker` | 작업자 부분 일치. 예를 들어 `sys`로 `system` 검색 | 전체 |
| `status` | 상태 완전 일치 | 전체 |
| `startedAtFrom` | 시작 시각 하한. 경계 포함 | 없음 |
| `startedAtTo` | 시작 시각 상한. 경계 포함 | 없음 |
| `sortField` | `startedAt`, `endedAt`, `status` 중 하나 | `startedAt` |
| `sortDirection` | `ASC` 또는 `DESC` | `DESC` |
| `size` | 요청할 최대 건수. 1~100 | 10 |
| `cursor` | 직전 응답의 `nextCursor`. 전달할 때 `idAfter`도 필요 | 없음 |
| `idAfter` | 직전 응답의 `nextIdAfter` | 없음 |

시각은 ISO 8601 형식으로 전달합니다. 한국 시간으로 12월 11일 하루를 조회하려면, 종료값을 11일 자정이 아닌 **11일의 마지막 시각**으로 지정합니다.

```bash
curl -sS --get 'http://localhost:8080/api/backups' \
  --data-urlencode 'startedAtFrom=2026-12-11T00:00:00+09:00' \
  --data-urlencode 'startedAtTo=2026-12-11T23:59:59.999999+09:00'
```

#### 다음 페이지 요청

```bash
# 첫 페이지
curl -sS 'http://localhost:8080/api/backups?size=1'

# 다음 페이지. 값은 실제 첫 페이지의 응답으로 바꿉니다.
curl -sS --get 'http://localhost:8080/api/backups' \
  --data-urlencode 'size=1' \
  --data-urlencode 'cursor=2026-12-11T08:17:51Z' \
  --data-urlencode 'idAfter=42'
```

- `content`는 이번 페이지의 백업 이력 배열입니다.
- `size`는 이번 응답에 실제로 포함된 건수입니다. `totalElements`는 검색 조건에 해당하는 전체 건수입니다.
- `hasNext`가 `true`이면 같은 필터와 정렬 조건에 `nextCursor`와 `nextIdAfter`를 넣어 이어서 조회합니다. 필터나 정렬을 바꾸면 첫 페이지부터 다시 조회합니다.
- 정렬값이 같으면 ID를 보조 정렬에 사용합니다. `endedAt`이 없는 이력은 정렬 방향과 관계없이 마지막에 배치되며, 서버가 문자열 `"null"`을 커서로 반환하면 그 값을 그대로 보냅니다.

### 3. 최신 백업 조회

```bash
# 가장 최근에 시작한 완료 백업
curl -sS 'http://localhost:8080/api/backups/latest'

# 실패 이력 중 가장 최근에 시작한 백업
curl -sS 'http://localhost:8080/api/backups/latest?status=FAILED'
```

`status`를 생략하면 `COMPLETED`를 조회합니다. 시작 시각이 같으면 ID가 큰 이력을 반환합니다. 해당 이력이 없으면 HTTP 200과 JSON `null`을 반환합니다.

### 4. 백업 파일 다운로드

다운로드 경로의 ID에는 **백업 이력의 `fileId`**를 넣습니다. 아래 예시의 `17`을 실제 응답 값으로 바꿉니다.

```bash
curl -fSLo employees-backup.csv 'http://localhost:8080/api/files/17/download'
```

실패 이력에 로그 파일이 연결돼 있다면 같은 경로로 다운로드하고 저장 파일명을 `backup-error.log`처럼 지정합니다.

### 오류 응답

| HTTP | 예시 |
| --- | --- |
| 400 | 날짜 범위가 역전됨, 잘못된 상태·정렬값·커서, 페이지 크기 범위 초과 |
| 404 | 다운로드할 파일을 찾을 수 없음 |
| 409 | 수동 백업 요청 시 다른 백업이 진행 중 |
| 500 | 백업 실행 중 오류 발생. 목록에서 실패 이력과 로그 연결 여부 확인 |

### 수동 확인 순서

1. 테스트 직원 정보를 등록하거나 수정한 뒤 `POST /api/backups`를 호출합니다.
2. HTTP 200, `COMPLETED`, `fileId`를 확인하고 CSV를 내려받아 테스트 직원의 정보가 들어갔는지 확인합니다.
3. 직원·부서 정보를 변경하지 않고 다시 호출해 `SKIPPED`를 확인합니다.
4. `GET /api/backups/latest`에서 마지막 완료 백업이 반환되는지 확인합니다.
5. `GET /api/backups?size=1`에서 다음 페이지가 있으면 커서와 ID를 전달하고, 첫 페이지 이력이 중복되지 않는지 확인합니다.

