# hr-bank API Reference

hr-bank REST API의 엔드포인트, 요청 파라미터, 요청·응답 스키마, 오류 코드를 정리한 문서다. 기준은 팀이 받은 참고 서버의 Swagger 명세(`HR Bank API v1.0`)이며, 각 API의 "구현 참고"에는 우리 코드에서 확인한 검증 규칙과 동작을 덧붙였다. 2026-12-11 `develop` 기준, 명세의 엔드포인트 21개를 모두 구현했다.

## 목차

1. [공통 사항](#1-공통-사항)
   - [1-1. 기본 정보](#1-1-기본-정보)
   - [1-2. 커서 페이지네이션](#1-2-커서-페이지네이션)
   - [1-3. 오류 응답](#1-3-오류-응답)
2. [엔드포인트 요약](#2-엔드포인트-요약)
3. [부서 API](#3-부서-api)
   - [GET `/api/departments` 부서 목록 조회](#get-apidepartments)
   - [POST `/api/departments` 부서 등록](#post-apidepartments)
   - [GET `/api/departments/{id}` 부서 상세 조회](#get-apidepartmentsid)
   - [PATCH `/api/departments/{id}` 부서 수정](#patch-apidepartmentsid)
   - [DELETE `/api/departments/{id}` 부서 삭제](#delete-apidepartmentsid)
4. [직원 API](#4-직원-api)
   - [GET `/api/employees` 직원 목록 조회](#get-apiemployees)
   - [POST `/api/employees` 직원 등록](#post-apiemployees)
   - [GET `/api/employees/count` 직원 수 조회](#get-apiemployeescount)
   - [GET `/api/employees/{id}` 직원 상세 조회](#get-apiemployeesid)
   - [PATCH `/api/employees/{id}` 직원 수정](#patch-apiemployeesid)
   - [DELETE `/api/employees/{id}` 직원 삭제](#delete-apiemployeesid)
   - [GET `/api/employees/stats/distribution` 직원 분포 조회](#get-apiemployeesstatsdistribution)
   - [GET `/api/employees/stats/trend` 직원 수 추이 조회](#get-apiemployeesstatstrend)
5. [직원 정보 수정 이력 API](#5-직원-정보-수정-이력-api)
   - [GET `/api/change-logs` 직원 정보 수정 이력 목록 조회](#get-apichange-logs)
   - [GET `/api/change-logs/count` 수정 이력 건수 조회](#get-apichange-logscount)
   - [GET `/api/change-logs/{id}` 직원 정보 수정 이력 상세 조회](#get-apichange-logsid)
6. [데이터 백업 API](#6-데이터-백업-api)
   - [GET `/api/backups` 데이터 백업 목록 조회](#get-apibackups)
   - [POST `/api/backups` 데이터 백업 생성](#post-apibackups)
   - [GET `/api/backups/latest` 최근 백업 정보 조회](#get-apibackupslatest)
7. [파일 API](#7-파일-api)
   - [GET `/api/files/{id}/download` 파일 다운로드](#get-apifilesiddownload)
8. [스키마](#8-스키마)
9. [오류 코드](#9-오류-코드)

---

## 1. 공통 사항

### 1-1. 기본 정보

| 항목 | 내용 |
|---|---|
| 기본 경로 | `/api` |
| 요청·응답 형식 | `application/json` (직원 등록·수정은 `multipart/form-data`, 파일 다운로드는 바이너리) |
| 날짜 | `yyyy-MM-dd` (예: `2023-01-01`) |
| 일시 | ISO-8601 UTC (예: `2026-12-08T00:00:00Z`) |
| ID | 정수(`int64`) |
| 인증 | 없음 |
| 파일 업로드 | 파일 하나 최대 5MB, 요청 전체 최대 10MB |

### 1-2. 커서 페이지네이션

목록 API(부서, 직원, 수정 이력, 백업)는 커서 방식으로 페이지를 넘긴다.

| 요청 파라미터 | 설명 |
|---|---|
| `size` | 페이지 크기. 기본 10, 최대 100 |
| `sortField`, `sortDirection` | 정렬 기준과 방향 |
| `cursor` | 이전 응답의 `nextCursor` (마지막 행의 정렬 값) |
| `idAfter` | 이전 응답의 `nextIdAfter` (마지막 행의 ID) |

응답은 공통 형식 `CursorPageResponse<T>`다.

```json
{
  "content": [ ... ],
  "nextCursor": "개발팀",
  "nextIdAfter": 20,
  "size": 10,
  "totalElements": 100,
  "hasNext": true
}
```

- 첫 페이지는 `cursor`, `idAfter` 없이 요청한다.
- 다음 페이지는 응답의 `nextCursor`, `nextIdAfter`를 **함께** 그대로 보낸다. 정렬 값이 같은 행은 ID로 순서를 정하므로, 둘 중 하나만 보내면 행이 빠지거나 400이 된다.
- `size`는 이번 응답에 실제로 담긴 개수, `totalElements`는 커서와 무관한 검색 조건 전체 개수다.
- `hasNext`가 `false`면 `nextCursor`, `nextIdAfter`는 `null`이다.

### 1-3. 오류 응답

모든 오류는 같은 형식으로 응답한다. 오류 코드 전체는 [오류 코드](#9-오류-코드)에 있다.

```json
{
  "timestamp": "2025-03-06T05:39:06.152068Z",
  "status": 400,
  "message": "잘못된 입력값입니다.",
  "details": "name: 공백일 수 없습니다"
}
```

- `message`는 오류 코드별 고정 문구, `details`는 무엇이 틀렸는지 설명한다(없으면 `null`).
- DB 제약 위반과 서버 오류는 내부 정보가 드러나지 않도록 `details`를 비운다.


---

## 2. 엔드포인트 요약

| 도메인 | 메서드 | 경로 | 설명 | 성공 |
|---|---|---|---|---|
| 부서 | `GET` | [`/api/departments`](#get-apidepartments) | 부서 목록 조회 | 200 |
| 부서 | `POST` | [`/api/departments`](#post-apidepartments) | 부서 등록 | 200 |
| 부서 | `GET` | [`/api/departments/{id}`](#get-apidepartmentsid) | 부서 상세 조회 | 200 |
| 부서 | `PATCH` | [`/api/departments/{id}`](#patch-apidepartmentsid) | 부서 수정 | 200 |
| 부서 | `DELETE` | [`/api/departments/{id}`](#delete-apidepartmentsid) | 부서 삭제 | 204 |
| 직원 | `GET` | [`/api/employees`](#get-apiemployees) | 직원 목록 조회 | 200 |
| 직원 | `POST` | [`/api/employees`](#post-apiemployees) | 직원 등록 | 200 |
| 직원 | `GET` | [`/api/employees/count`](#get-apiemployeescount) | 직원 수 조회 | 200 |
| 직원 | `GET` | [`/api/employees/{id}`](#get-apiemployeesid) | 직원 상세 조회 | 200 |
| 직원 | `PATCH` | [`/api/employees/{id}`](#patch-apiemployeesid) | 직원 수정 | 200 |
| 직원 | `DELETE` | [`/api/employees/{id}`](#delete-apiemployeesid) | 직원 삭제 | 204 |
| 직원 | `GET` | [`/api/employees/stats/distribution`](#get-apiemployeesstatsdistribution) | 직원 분포 조회 | 200 |
| 직원 | `GET` | [`/api/employees/stats/trend`](#get-apiemployeesstatstrend) | 직원 수 추이 조회 | 200 |
| 직원 정보 수정 이력 | `GET` | [`/api/change-logs`](#get-apichange-logs) | 직원 정보 수정 이력 목록 조회 | 200 |
| 직원 정보 수정 이력 | `GET` | [`/api/change-logs/count`](#get-apichange-logscount) | 수정 이력 건수 조회 | 200 |
| 직원 정보 수정 이력 | `GET` | [`/api/change-logs/{id}`](#get-apichange-logsid) | 직원 정보 수정 이력 상세 조회 | 200 |
| 데이터 백업 | `GET` | [`/api/backups`](#get-apibackups) | 데이터 백업 목록 조회 | 200 |
| 데이터 백업 | `POST` | [`/api/backups`](#post-apibackups) | 데이터 백업 생성 | 200 |
| 데이터 백업 | `GET` | [`/api/backups/latest`](#get-apibackupslatest) | 최근 백업 정보 조회 | 200 |
| 파일 | `GET` | [`/api/files/{id}/download`](#get-apifilesiddownload) | 파일 다운로드 | 200 |

---

## 3. 부서 API

### GET /api/departments

**부서 목록 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `nameOrDescription` | query | string |  |  | 부서 이름 또는 설명 |
| `idAfter` | query | integer |  |  | 이전 페이지 마지막 요소 ID |
| `cursor` | query | string |  |  | 커서 (다음 페이지 시작점) |
| `size` | query | integer |  | `10` | 페이지 크기 (기본값: 10) |
| `sortField` | query | string |  | `establishedDate` | 정렬 필드 (name 또는 establishedDate) |
| `sortDirection` | query | string |  | `asc` | 정렬 방향 (asc 또는 desc, 기본값: asc) |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [CursorPageResponse](#1-2-커서-페이지네이션)<[DepartmentDto](#departmentdto)> |
| 400 | 잘못된 요청 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- `size`는 1~100. `cursor`와 `idAfter`는 함께 보내야 하며, 하나만 오면 `INVALID_CURSOR`(400).
- `sortField`는 `name`, `establishedDate`만 허용(`INVALID_SORT_FIELD`). `sortDirection`은 대소문자를 구분하지 않는다.
- `nameOrDescription`은 부서 이름 또는 설명의 부분 일치. 앞뒤 공백은 제거한다.

### POST /api/departments

**부서 등록**

**요청 본문** (`application/json`)

- [DepartmentCreateRequest](#departmentcreaterequest)

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 등록 성공 | [DepartmentDto](#departmentdto) |
| 400 | 잘못된 요청 또는 중복된 이름 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- `name` 필수, 최대 100자. `description` 최대 500자. `establishedDate` 필수.
- 같은 이름의 부서가 있으면 `DUPLICATE_DEPARTMENT_NAME`(400).

### GET /api/departments/{id}

**부서 상세 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `id` | path | integer | O |  | 부서 ID |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [DepartmentDto](#departmentdto) |
| 404 | 부서를 찾을 수 없음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

### PATCH /api/departments/{id}

**부서 수정**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `id` | path | integer | O |  | 부서 ID |

**요청 본문** (`application/json`)

- [DepartmentUpdateRequest](#departmentupdaterequest)

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 수정 성공 | [DepartmentDto](#departmentdto) |
| 400 | 잘못된 요청 또는 중복된 이름 | [ErrorResponse](#errorresponse) |
| 404 | 부서를 찾을 수 없음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- 필드와 제약은 등록과 같다(세 필드 모두 보낸다). 자기 자신을 뺀 다른 부서와 이름이 겹치면 `DUPLICATE_DEPARTMENT_NAME`.

### DELETE /api/departments/{id}

**부서 삭제**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `id` | path | integer | O |  | 부서 ID |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 204 | 삭제 성공 | 없음 |
| 400 | 소속 직원이 있는 부서는 삭제할 수 없음 | [ErrorResponse](#errorresponse) |
| 404 | 부서를 찾을 수 없음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- 소속 직원이 있으면 `DEPARTMENT_HAS_EMPLOYEES`(400).

---

## 4. 직원 API

### GET /api/employees

**직원 목록 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `nameOrEmail` | query | string |  |  | 직원 이름 또는 이메일 |
| `employeeNumber` | query | string |  |  | 사원 번호 |
| `departmentName` | query | string |  |  | 부서 이름 |
| `position` | query | string |  |  | 직함 |
| `hireDateFrom` | query | string |  |  | 입사일 시작 |
| `hireDateTo` | query | string |  |  | 입사일 종료 |
| `status` | query | string (ACTIVE, ON_LEAVE, RESIGNED) |  |  | 상태 (재직중, 휴직중, 퇴사) |
| `idAfter` | query | integer |  |  | 이전 페이지 마지막 요소 ID |
| `cursor` | query | string |  |  | 커서 (다음 페이지 시작점) |
| `size` | query | integer |  | `10` | 페이지 크기 (기본값: 10) |
| `sortField` | query | string |  | `name` | 정렬 필드 (name, employeeNumber, hireDate) |
| `sortDirection` | query | string |  | `asc` | 정렬 방향 (asc 또는 desc, 기본값: asc) |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [CursorPageResponse](#1-2-커서-페이지네이션)<[EmployeeDto](#employeedto)> |
| 400 | 잘못된 요청 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- `size`는 최대 100. `sortField`는 `name`, `employeeNumber`, `hireDate`, `sortDirection`은 `asc`, `desc`.
- `employeeNumber`는 부분 일치로 검색한다.

### POST /api/employees

**직원 등록**

**요청 본문** (`multipart/form-data`)

| 파트 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `employee` | [EmployeeCreateRequest](#employeecreaterequest) | O | JSON |
| `profile` | file |  | 프로필 이미지 |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 등록 성공 | [EmployeeDto](#employeedto) |
| 400 | 잘못된 요청 또는 중복된 이메일 | [ErrorResponse](#errorresponse) |
| 404 | 부서를 찾을 수 없음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- `multipart/form-data`. `employee` 파트는 JSON, `profile` 파트는 이미지 파일(선택, 최대 5MB).
- `name`, `position` 필수·최대 50자, `email` 필수·이메일 형식·최대 255자, `departmentId`, `hireDate` 필수, `memo` 최대 500자.
- 사원번호는 서버가 `EMP-YYNNNN` 형식으로 발급한다. 등록 시 `CREATED` 변경 이력이 남는다.

### GET /api/employees/count

**직원 수 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `status` | query | string (ACTIVE, ON_LEAVE, RESIGNED) |  |  | 직원 상태 (재직중, 휴직중, 퇴사) |
| `fromDate` | query | string |  |  | 입사일 시작 (지정 시 해당 기간 내 입사한 직원 수 조회, 미지정 시 전체 직원 수 조회) |
| `toDate` | query | string |  |  | 입사일 종료 (fromDate와 함께 사용, 기본값: 현재 일시) |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | integer (int64) |
| 400 | 잘못된 요청 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

### GET /api/employees/{id}

**직원 상세 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `id` | path | integer | O |  | 직원 ID |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [EmployeeDto](#employeedto) |
| 404 | 직원을 찾을 수 없음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

### PATCH /api/employees/{id}

**직원 수정**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `id` | path | integer | O |  | 직원 ID |

**요청 본문** (`multipart/form-data`)

| 파트 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `employee` | [EmployeeUpdateRequest](#employeeupdaterequest) | O | JSON |
| `profile` | file |  | 프로필 이미지 |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 수정 성공 | [EmployeeDto](#employeedto) |
| 400 | 잘못된 요청 또는 중복된 이메일 | [ErrorResponse](#errorresponse) |
| 404 | 직원 또는 부서를 찾을 수 없음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- 보낸 필드만 바꾸고 `null`이면 기존 값을 유지한다. 값을 보낼 때 공백만 있는 문자열은 400.
- `memo`는 여러 줄 입력을 허용하며, 공백만 있으면 메모 없음으로 처리한다.
- 퇴사(`RESIGNED`)한 직원은 다른 상태로 바꿀 수 없다(`INVALID_EMPLOYEE_STATUS`). 바뀐 값이 있으면 `UPDATED` 이력이 남는다.

### DELETE /api/employees/{id}

**직원 삭제**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `id` | path | integer | O |  | 직원 ID |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 204 | 삭제 성공 | 없음 |
| 404 | 직원을 찾을 수 없음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- 삭제 전 상태로 `DELETED` 이력이 남고, 프로필 이미지 파일도 함께 삭제된다.

### GET /api/employees/stats/distribution

**직원 분포 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `groupBy` | query | string |  | `department` | 그룹화 기준 (department: 부서별, position: 직무별, 기본값: department) |
| `status` | query | string (ACTIVE, ON_LEAVE, RESIGNED) |  | `ACTIVE` | 직원 상태 (재직중, 휴직중, 퇴사, 기본값: 재직중) |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [EmployeeDistributionDto](#employeedistributiondto)[] |
| 400 | 잘못된 요청 또는 지원하지 않는 그룹화 기준 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

### GET /api/employees/stats/trend

**직원 수 추이 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `from` | query | string |  |  | 시작 일시 (기본값: 현재로부터 unit 기준 12개 이전) |
| `to` | query | string |  |  | 종료 일시 (기본값: 현재) |
| `unit` | query | string |  | `month` | 시간 단위 (day, week, month, quarter, year, 기본값: month) |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [EmployeeTrendDto](#employeetrenddto)[] |
| 400 | 잘못된 요청 또는 지원하지 않는 시간 단위 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

---

## 5. 직원 정보 수정 이력 API

### GET /api/change-logs

**직원 정보 수정 이력 목록 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `employeeNumber` | query | string |  |  | 대상 직원 사번 |
| `type` | query | string |  |  | 이력 유형 (CREATED, UPDATED, DELETED) |
| `memo` | query | string |  |  | 내용 |
| `ipAddress` | query | string |  |  | IP 주소 |
| `atFrom` | query | string |  |  | 수정 일시(부터) |
| `atTo` | query | string |  |  | 수정 일시(까지) |
| `idAfter` | query | integer |  |  | 이전 페이지 마지막 요소 ID |
| `cursor` | query | string |  |  | 커서 (이전 페이지의 마지막 ID) |
| `size` | query | integer |  | `10` | 페이지 크기 |
| `sortField` | query | string |  | `at` | 정렬 필드 (ipAddress, at) |
| `sortDirection` | query | string |  | `desc` | 정렬 방향 (asc, desc) |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [CursorPageResponse](#1-2-커서-페이지네이션)<[ChangeLogDto](#changelogdto)> |
| 400 | 잘못된 요청 또는 지원하지 않는 정렬 필드 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- `size`는 1~100. `sortField`는 `at`, `ipAddress`.
- `type=ALL`이면 전체 유형을 조회한다. `atFrom`이 `atTo`보다 늦으면 400.
- 목록에는 변경 상세(`diffs`)가 포함되지 않는다. 상세는 `GET /api/change-logs/{id}`로 조회한다.

### GET /api/change-logs/count

**수정 이력 건수 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `fromDate` | query | string |  |  | 시작 일시 (기본값: 7일 전) |
| `toDate` | query | string |  |  | 종료 일시 (기본값: 현재) |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | integer (int64) |
| 400 | 잘못된 요청 또는 유효하지 않은 날짜 범위 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

### GET /api/change-logs/{id}

**직원 정보 수정 이력 상세 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `id` | path | integer | O |  | 이력 ID |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [ChangeLogDetailDto](#changelogdetaildto) |
| 404 | 이력을 찾을 수 없음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- `profileImageId`는 해당 사번 직원의 **현재** 프로필 이미지 ID다. 직원이 삭제됐거나 프로필이 없으면 `null`.

---

## 6. 데이터 백업 API

### GET /api/backups

**데이터 백업 목록 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `worker` | query | string |  |  | 작업자 |
| `status` | query | string |  |  | 상태 (IN_PROGRESS, COMPLETED, FAILED) |
| `startedAtFrom` | query | string |  |  | 시작 시간(부터) |
| `startedAtTo` | query | string |  |  | 시작 시간(까지) |
| `idAfter` | query | integer |  |  | 이전 페이지 마지막 요소 ID |
| `cursor` | query | string |  |  | 커서 (이전 페이지의 마지막 ID) |
| `size` | query | integer |  | `10` | 페이지 크기 |
| `sortField` | query | string |  | `startedAt` | 정렬 필드 (startedAt, endedAt, status) |
| `sortDirection` | query | string |  | `DESC` | 정렬 방향 (ASC, DESC) |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [CursorPageResponse](#1-2-커서-페이지네이션)<[BackupDto](#backupdto)> |
| 400 | 잘못된 요청 또는 지원하지 않는 정렬 필드 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- `status`에는 `SKIPPED`도 쓸 수 있다. `sortDirection`은 대문자 `ASC`, `DESC`만 허용한다.
- `endedAt` 정렬에서 종료 시각이 없는 행은 방향과 관계없이 마지막에 온다.

### POST /api/backups

**데이터 백업 생성**

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 백업 생성 성공 | [BackupDto](#backupdto) |
| 400 | 잘못된 요청 | [ErrorResponse](#errorresponse) |
| 409 | 이미 진행 중인 백업이 있음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- 요청 본문 없음. 작업자는 요청자 IP로 기록된다(자동 백업은 `system`).
- 마지막 성공 백업 이후 변경이 없으면 `SKIPPED` 이력을 반환한다. 이미 실행 중이면 `BACKUP_ALREADY_IN_PROGRESS`(409).

### GET /api/backups/latest

**최근 백업 정보 조회**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `status` | query | string |  | `COMPLETED` | 백업 상태 (COMPLETED, FAILED, IN_PROGRESS, 기본값: COMPLETED) |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 조회 성공 | [BackupDto](#backupdto) |
| 400 | 잘못된 요청 또는 유효하지 않은 상태값 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- 해당 상태의 이력이 없으면 200과 본문 `null`을 반환한다. 잘못된 `status`는 `INVALID_BACKUP_STATUS`(400).

---

## 7. 파일 API

### GET /api/files/{id}/download

**파일 다운로드**

**파라미터**

| 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|---|
| `id` | path | integer | O |  | 파일 ID |

**응답**

| 상태 | 설명 | 본문 |
|---|---|---|
| 200 | 다운로드 성공 | string (binary) |
| 404 | 파일을 찾을 수 없음 | [ErrorResponse](#errorresponse) |
| 500 | 서버 오류 | [ErrorResponse](#errorresponse) |

**구현 참고**

- 응답은 파일 바이너리다. `Content-Type`은 저장된 MIME 타입, `Content-Disposition`은 `attachment; filename*=UTF-8''원래이름`이다.

---

## 8. 스키마

목록 응답의 `CursorPageResponse{T}`는 [커서 페이지네이션](#1-2-커서-페이지네이션) 형식에서 `content`의 타입만 다르다.

### EmployeeCreateRequest

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `name` | string | 직원 이름 | `홍길동` |
| `email` | string | 직원 이메일 | `hong@example.com` |
| `departmentId` | integer (int64) | 부서 ID | `1` |
| `position` | string | 직함 | `선임 개발자` |
| `hireDate` | string (date) | 입사일 | `2023-01-01` |
| `memo` | string | 수정 내용 (이력 기록용) | `신규 입사자 등록` |

### ErrorResponse

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `timestamp` | string (date-time) | 에러 발생 시간 | `2025-03-06T05:39:06.152068Z` |
| `status` | integer (int32) | HTTP 상태 코드 | `400` |
| `message` | string | 에러 메시지 | `잘못된 요청입니다.` |
| `details` | string | 에러 상세 내용 | `부서 코드는 필수입니다.` |

### EmployeeDto

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `id` | integer (int64) | 직원 ID | `1` |
| `name` | string | 직원 이름 | `홍길동` |
| `email` | string | 직원 이메일 | `hong@example.com` |
| `employeeNumber` | string | 사원 번호 | `EMP-2023-001` |
| `departmentId` | integer (int64) | 부서 ID | `1` |
| `departmentName` | string | 부서 이름 | `개발팀` |
| `position` | string | 직함 | `선임 개발자` |
| `hireDate` | string (date) | 입사일 | `2023-01-01` |
| `status` | string (ACTIVE, ON_LEAVE, RESIGNED) | 상태 (재직중, 휴직중, 퇴사) | `재직중` |
| `profileImageId` | integer (int64) | 프로필 이미지 ID | `1` |

### DepartmentCreateRequest

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `name` | string | 부서 이름 | `개발팀` |
| `description` | string | 부서 설명 | `소프트웨어 개발을 담당하는 부서입니다.` |
| `establishedDate` | string (date) | 부서 설립일 | `2023-01-01` |

### DepartmentDto

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `id` | integer (int64) | 부서 ID | `1` |
| `name` | string | 부서 이름 | `개발팀` |
| `description` | string | 부서 설명 | `소프트웨어 개발을 담당하는 부서입니다.` |
| `establishedDate` | string (date) | 부서 설립일 | `2023-01-01` |
| `employeeCount` | integer (int64) | 소속 직원 수 | `10` |

### BackupDto

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `id` | integer (int64) | 백업 ID | `1` |
| `worker` | string | 작업자 | `192.168.0.1` |
| `startedAt` | string (date-time) | 시작 시간 | `2023-01-01T12:00:00Z` |
| `endedAt` | string (date-time) | 종료 시간 | `2023-01-01T12:05:00Z` |
| `status` | string (IN_PROGRESS, COMPLETED, SKIPPED, FAILED) | 상태 (진행중, 완료, 실패) | `완료` |
| `fileId` | integer (int64) | 백업 파일 ID | `1` |

### EmployeeUpdateRequest

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `name` | string | 직원 이름 | `홍길동` |
| `email` | string | 직원 이메일 | `hong@example.com` |
| `departmentId` | integer (int64) | 부서 ID | `1` |
| `position` | string | 직함 | `선임 개발자` |
| `hireDate` | string (date) | 입사일 | `2023-01-01` |
| `status` | string (ACTIVE, ON_LEAVE, RESIGNED) | 상태 (재직중, 휴직중, 퇴사) | `재직중` |
| `memo` | string | 수정 내용 (이력 기록용) | `직함 변경` |

### DepartmentUpdateRequest

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `name` | string | 부서 이름 | `개발팀` |
| `description` | string | 부서 설명 | `소프트웨어 개발을 담당하는 부서입니다.` |
| `establishedDate` | string (date) | 부서 설립일 | `2023-01-01` |

### EmployeeTrendDto

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `date` | string (date) | 시점 (날짜) | `2023-01-01` |
| `count` | integer (int64) | 직원 수 | `150` |
| `change` | integer (int64) | 증감 (이전 시점 대비) | `5` |
| `changeRate` | number (double) | 증감률 (이전 시점 대비, %) | `3.5` |

### EmployeeDistributionDto

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `groupKey` | string | 분류명 (부서명 또는 직무명) | `개발팀` |
| `count` | integer (int64) | 직원 수 | `25` |
| `percentage` | number (double) | 비율 (%) | `16.7` |

### ChangeLogDto

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `id` | integer (int64) | 이력 ID | `1` |
| `type` | string (CREATED, UPDATED, DELETED) | 유형 (직원 추가, 정보 수정, 직원 삭제) | `UPDATED` |
| `employeeNumber` | string | 직원 사번 | `EMP-2023-001` |
| `memo` | string | 내용 | `직함 변경에 따른 수정` |
| `ipAddress` | string | IP 주소 | `192.168.0.1` |
| `at` | string (date-time) | 수정 일시 | `2023-01-01T12:00:00` |

### ChangeLogDetailDto

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `id` | integer (int64) | 이력 ID | `1` |
| `type` | string (CREATED, UPDATED, DELETED) | 유형 (직원 추가, 정보 수정, 직원 삭제) | `UPDATED` |
| `employeeNumber` | string | 직원 사번 | `EMP-2023-001` |
| `memo` | string | 내용 | `직함 변경에 따른 수정` |
| `ipAddress` | string | IP 주소 | `192.168.0.1` |
| `at` | string (date-time) | 수정 일시 | `2023-01-01T12:00:00` |
| `employeeName` | string | 직원 이름 | `홍길동` |
| `profileImageId` | integer (int64) | 프로필 이미지 ID | `1` |
| `diffs` | [DiffDto](#diffdto)[] | 변경 상세 내용 |  |

### DiffDto

| 필드 | 타입 | 설명 | 예시 |
|---|---|---|---|
| `propertyName` | string | 속성 이름 | `직함` |
| `before` | string | 수정 전 값 | `사원` |
| `after` | string | 수정 후 값 | `대리` |

---

## 9. 오류 코드

`ErrorCode` enum 기준. `message`에는 아래 문구가 그대로 담긴다.

| 코드 | 상태 | 메시지 |
|---|---|---|
| `INVALID_INPUT_VALUE` | 400 | 잘못된 입력값입니다. |
| `INVALID_TYPE_VALUE` | 400 | 요청 값의 타입이 올바르지 않습니다. |
| `MISSING_REQUEST_PARAMETER` | 400 | 필수 요청값이 누락되었습니다. |
| `INVALID_REQUEST_BODY` | 400 | 요청 본문을 읽을 수 없습니다. |
| `METHOD_NOT_ALLOWED` | 405 | 지원하지 않는 HTTP 메서드입니다. |
| `RESOURCE_NOT_FOUND` | 404 | 요청한 경로를 찾을 수 없습니다. |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | 지원하지 않는 Content-Type입니다. |
| `DATA_INTEGRITY_VIOLATION` | 400 | 데이터 무결성 제약 조건을 위반했습니다. |
| `INTERNAL_SERVER_ERROR` | 500 | 서버 내부 오류가 발생했습니다. |
| `DEPARTMENT_NOT_FOUND` | 404 | 부서를 찾을 수 없습니다. |
| `DUPLICATE_DEPARTMENT_NAME` | 400 | 이미 존재하는 부서 이름입니다. |
| `DEPARTMENT_HAS_EMPLOYEES` | 400 | 소속 직원이 있는 부서는 삭제할 수 없습니다. |
| `EMPLOYEE_NOT_FOUND` | 404 | 직원을 찾을 수 없습니다. |
| `DUPLICATE_EMAIL` | 400 | 이미 사용중인 이메일입니다. |
| `INVALID_EMPLOYEE_STATUS` | 400 | 유효하지 않은 직원 상태입니다. |
| `CHANGE_LOG_NOT_FOUND` | 404 | 수정 이력을 찾을 수 없습니다. |
| `FILE_NOT_FOUND` | 404 | 파일을 찾을 수 없습니다. |
| `FILE_UPLOAD_FAILED` | 500 | 파일 저장에 실패했습니다. |
| `FILE_DOWNLOAD_FAILED` | 500 | 파일 다운로드에 실패했습니다. |
| `INVALID_FILE_TYPE` | 400 | 지원하지 않는 파일 형식입니다. |
| `FILE_SIZE_EXCEEDED` | 400 | 파일 크기가 허용 범위를 초과했습니다. |
| `BACKUP_NOT_FOUND` | 404 | 백업 이력을 찾을 수 없습니다. |
| `BACKUP_ALREADY_IN_PROGRESS` | 409 | 이미 진행중인 백업이 있습니다. |
| `BACKUP_FAILED` | 500 | 백업 처리 중 오류가 발생했습니다. |
| `INVALID_BACKUP_STATUS` | 400 | 유효하지 않은 백업 상태입니다. |
| `INVALID_TIME_UNIT` | 400 | 지원하지 않는 시간 단위입니다. |
| `INVALID_GROUP_BY` | 400 | 지원하지 않는 그룹화 기준입니다. |
| `INVALID_SORT_FIELD` | 400 | 지원하지 않는 정렬 기준입니다. |
| `INVALID_CURSOR` | 400 | 유효하지 않은 커서값입니다. |
| `INVALID_DATE_RANGE` | 400 | 유효하지 않은 날짜 범위입니다. |
