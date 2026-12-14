# 직원 관리 API 코드 정리

직원을 등록할 때 사번이 어떻게 발급되는지, 검색 결과를 다음 페이지까지 어떻게 이어서 조회하는지 살펴봅니다. 대시보드에서 직원 수와 분포를 집계하는 과정도 함께 다룹니다.

## 목차

1. [전체 구조와 요청 흐름](#1-전체-구조와-요청-흐름)
2. [Controller에서 요청 받기](#2-controller에서-요청-받기)
3. [Service에서 직원 등록하기](#3-service에서-직원-등록하기)
4. [Repository와 동적 검색](#4-repository와-동적-검색)
5. [정렬과 커서 페이지네이션](#5-정렬과-커서-페이지네이션)
6. [Entity와 DTO 및 Mapper](#6-entity와-dto-및-mapper)
7. [직원 수와 분포 조회](#7-직원-수와-분포-조회)
8. [예외 처리](#8-예외-처리)
9. [한 번에 따라가 보기](#9-한-번에-따라가-보기)
10. [테스트와 연동 과정](#10-테스트와-연동-과정)
11. [코드 리뷰](#11-코드-리뷰)

---

## 1. 전체 구조와 요청 흐름

### 1-1. 계층 구조

| 계층 | 주요 클래스 | 역할 |
| --- | --- | --- |
| Controller | [EmployeeController](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/main/src/main/java/com/codeit/hrbank/controller/EmployeeController.java), EmployeeCountController | 등록, 목록, 집계 요청을 받아 서비스 호출 |
| Service | [BasicEmployeeService](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/main/src/main/java/com/codeit/hrbank/service/basic/BasicEmployeeService.java), EmployeeCountService | 등록 규칙 적용, 페이지 응답 구성, 집계 결과 가공 |
| Repository | [EmployeeRepository](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/main/src/main/java/com/codeit/hrbank/repository/EmployeeRepository.java), [EmployeeRepositoryImpl](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/main/src/main/java/com/codeit/hrbank/repository/EmployeeRepositoryImpl.java) | 이메일 확인, 순번 발급, 검색과 집계 |
| Entity / Mapper | Employee, EmployeeMapper | 직원 정보와 연관 관계를 관리하고 응답 DTO로 변환 |

### 1-2. 엔드포인트 목록

| 기능 | Method | URL | 응답 |
| --- | --- | --- | --- |
| 직원 등록 | POST | `/api/employees` | EmployeeDto |
| 직원 목록 조회 및 검색 | GET | `/api/employees` | CursorPageResponse&lt;EmployeeDto&gt; |
| 직원 수 조회 | GET | `/api/employees/count` | 인원 수 |
| 직원 분포 조회 | GET | `/api/employees/stats/distribution` | 그룹별 인원 수와 비율 목록 |

## 2. Controller에서 요청 받기

### 2-1. createEmployee

직원 정보와 프로필 이미지를 한 번에 받기 위해 `multipart/form-data`를 사용합니다. `employee` 파트에는 JSON을 담고, `profile` 파트는 사진이 있을 때만 보냅니다.

~~~java
@Valid @RequestPart("employee") EmployeeCreateRequest request,
@RequestPart(value = "profile", required = false) MultipartFile profile
~~~

이름처럼 필수 입력값이 빠지면 요청 검증 단계에서 400을 반환합니다. 유효한 요청은 등록 메모와 요청자 IP를 이력에 남길 수 있도록 서비스로 전달합니다.

### 2-2. searchEmployee

검색 조건은 `EmployeeSearchRequest`로, 정렬 기준과 페이지 크기, 커서 정보는 `EmployeePageRequest`로 받습니다. 첫 페이지에서는 커서 두 값을 모두 생략합니다.

## 3. Service에서 직원 등록하기

### 3-1. 이메일과 부서 검증

1. `validateDuplicateEmail()`에서 `existsByEmail()`로 이메일 사용 여부를 확인합니다.
2. `departmentId`로 소속 부서를 조회합니다. 부서가 없으면 등록을 중단합니다.
3. 검증이 끝나면 입사일을 기준으로 사번을 만들고 선택한 프로필을 저장합니다.
4. 직원을 저장한 뒤 `recordCreatedEmployee()`로 `CREATED` 이력을 남기고 응답 DTO를 반환합니다.

### 3-2. generateEmployeeNumber

~~~java
int year = hireDate.getYear() % 100;
long sequence = employeeRepository.nextEmployeeNumber();
return String.format(Locale.ROOT, "EMP-%02d%04d", year, sequence);
~~~

Repository는 PostgreSQL의 `SELECT nextval('employee_number_seq')`로 순번을 발급합니다. 동시에 등록 요청이 들어와도 각 요청은 서로 다른 순번을 받습니다. 입사 연도가 달라져도 같은 시퀀스를 계속 사용합니다.

| 입사 연도 | 발급 순번 | 사번 |
| --- | ---: | --- |
| 2026 | 1 | EMP-260001 |
| 2026 | 9999 | EMP-269999 |
| 2026 | 10000 | EMP-2610000 |

`%04d`는 최소 네 자리를 의미합니다. 순번이 10000이 되면 다섯 자리를 그대로 사용합니다.

### 3-3. 프로필 파일과 등록 이력

DB에서 직원 등록이 롤백돼도 디스크에 저장한 파일은 그대로 남을 수 있습니다. 그래서 등록 트랜잭션이 롤백되면 해당 요청에서 저장한 프로필 파일을 정리하도록 보완했습니다. 등록 이력을 저장하는 과정은 [직원 정보 수정 이력 관리 가이드](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/wiki/Change_Log-API-Guide)에서 확인할 수 있습니다.

## 4. Repository와 동적 검색

### 4-1. JPA와 QueryDSL

이메일 존재 여부는 JPA 쿼리 메서드로 확인합니다. 여러 조건을 조합하는 목록 조회는 `EmployeeRepositoryCustom`의 구현체인 `EmployeeRepositoryImpl`에서 처리합니다.

### 4-2. conditions

`BooleanBuilder`에 값이 있는 조건만 추가합니다. 이름과 이메일을 먼저 OR로 묶고 나머지 조건을 AND로 연결합니다.

| 파라미터 | 검색 방식 |
| --- | --- |
| `nameOrEmail` | 이름 또는 이메일에 검색어 포함, 대소문자 무시 |
| `employeeNumber` | 앞뒤 공백을 제거한 사번 검색어로 부분 일치 |
| `departmentName`, `position` | 부서명과 직함 각각 부분 일치, 대소문자 무시 |
| `hireDateFrom`, `hireDateTo` | 시작일과 종료일 포함, 한쪽만 지정 가능 |
| `status` | 상태 완전 일치 |

예를 들어 `nameOrEmail=kim&status=ACTIVE`는 이름이나 이메일에 kim이 들어간 재직 직원만 조회합니다. 목록에서는 부서를 fetch join으로 함께 읽어 직원마다 부서를 다시 조회하는 문제를 줄입니다.

### 4-3. countBySearchConditions

목록 쿼리와 전체 건수 쿼리가 같은 `conditions()`를 사용합니다. 커서 조건은 목록에만 적용하므로 두 번째 페이지에서도 `totalElements`는 검색 결과 전체 건수입니다.

## 5. 정렬과 커서 페이지네이션

### 5-1. 정렬 기준

`sortField`는 이름(`name`), 사번(`employeeNumber`), 입사일(`hireDate`) 중 하나를 받습니다. 기본값은 이름 오름차순, 페이지당 10명입니다. 정렬값이 같으면 직원 ID를 같은 방향으로 비교합니다.

### 5-2. afterCursor

`cursor`는 이전 페이지 마지막 직원의 정렬값이고 `idAfter`는 그 직원의 ID입니다. 오름차순이라면 다음 두 조건 중 하나를 만족하는 직원을 가져옵니다.

- 정렬값이 커서보다 큰 직원
- 정렬값은 같고 ID가 `idAfter`보다 큰 직원

~~~java
return afterValue.or(field.eq(cursorValue).and(idAfterCondition));
~~~

내림차순에서는 정렬값이 더 작거나, 정렬값이 같고 ID가 더 작은 직원을 조회합니다. 입사일 커서는 `LocalDate`로 변환한 뒤 날짜끼리 비교합니다.

### 5-3. 다음 페이지 판단

~~~java
.orderBy(sort, idSort)
.limit(pageRequest.size() + 1L)
.fetch();
~~~

요청한 크기보다 한 건 더 조회되면 `hasNext=true`입니다. 추가로 읽은 한 건은 응답에서 제외하고, 실제 반환한 마지막 직원으로 `nextCursor`와 `nextIdAfter`를 만듭니다. 마지막 페이지에서는 두 값이 모두 `null`입니다.

## 6. Entity와 DTO 및 Mapper

| 구성 요소 | 역할 |
| --- | --- |
| Employee | 직원 ID와 업무용 사번을 구분하고 소속 부서와 프로필을 연결 |
| EmployeeCreateRequest | 이름, 이메일, 부서 ID, 직함, 입사일, 메모 전달 |
| EmployeeSearchRequest | 직원 검색 조건 7개 전달 |
| EmployeePageRequest | 정렬, 페이지 크기, 커서 전달 |
| EmployeeMapper | `toDto()`로 직원 엔티티를 EmployeeDto로 변환 |
| CursorPageResponse | 현재 목록, 전체 건수, 다음 페이지 여부와 커서 반환 |

## 7. 직원 수와 분포 조회

### 7-1. countEmployees

`GET /api/employees/count?status=ACTIVE&fromDate=2026-01-01`

상태와 입사일 범위에 맞는 인원 수를 숫자로 반환합니다. `fromDate`만 지정하면 서버 기준 오늘까지 집계합니다. 시작일을 생략하면 입사일 제한 없이 집계합니다. 목록 조회에서 사용한 검색 건수 쿼리를 재사용합니다.

### 7-2. getDistribution

`GET /api/employees/stats/distribution?groupBy=position&status=ACTIVE`

`groupBy`를 생략하면 부서별로, `position`을 지정하면 직함별로 집계합니다. Repository에서 `GROUP BY`로 인원을 구하고 서비스에서 각 그룹의 비율을 계산합니다.

| groupKey | count | percentage |
| --- | ---: | ---: |
| 사원 | 3 | 75.0 |
| 대리 | 1 | 25.0 |

위 예시에서 분모는 상태 조건에 맞는 직원 4명입니다.

## 8. 예외 처리

| 상황 | 처리 |
| --- | --- |
| 필수 이름 누락 또는 페이지 크기가 1~100 범위를 벗어남 | 요청 검증 실패, 400 응답 |
| 이미 사용 중인 이메일 | `DUPLICATE_EMAIL` |
| 등록할 부서가 존재하지 않음 | `DEPARTMENT_NOT_FOUND` |
| 커서 한쪽만 전달하거나 입사일 커서가 잘못된 형식 | `INVALID_CURSOR` |

## 9. 한 번에 따라가 보기

이름이 같은 두 직원이 서로 다른 페이지에 걸리는 상황을 따라가 봅니다.

| 이름 | ID | 첫 요청에서의 처리 |
| --- | ---: | --- |
| 김민수 | 11 | 응답에 포함 |
| 이지우 | 15 | 응답의 마지막 직원 |
| 이지우 | 21 | 다음 페이지 확인용으로만 조회 |

1. `GET /api/employees?sortField=name&sortDirection=asc&size=2`로 요청합니다.
2. DB에서는 3명을 읽고 응답에는 2명을 담습니다. `nextCursor=이지우`, `nextIdAfter=15`, `hasNext=true`입니다.
3. 같은 검색·정렬 조건에 `cursor=이지우&idAfter=15`를 붙여 다시 요청합니다.
4. 이름이 같아도 ID가 15보다 큰 21번 직원부터 이어집니다. 세 명이 전부라면 마지막 응답은 `hasNext=false`이고 `totalElements=3`입니다.

## 10. 테스트와 연동 과정

### 10-1. 계층별 검증 항목

| 구분 | 확인한 동작 | 관련 PR |
| --- | --- | --- |
| 등록 | 이메일 중복, 사번 형식, 프로필 유무, 등록 이력 호출 | [#79](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/79), [#87](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/87), [#122](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/122) |
| 롤백 | 이력 저장 실패 시 프로필 파일 삭제 요청 | [#132](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/132) |
| 검색 | 검색 조건이 없는 경우, 복합 조건, 입사일 양쪽 경계 | [#134](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/134) |
| 페이지네이션 | 동명이인 경계, 잘못된 커서, 마지막 페이지 응답 | [#151](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/151), [#154](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/154) |
| 통계 | 상태와 기간 필터, 부서별·직함별 집계 | [#170](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/170) |

### 10-2. 화면 연동 시 발견한 문제

- **정렬 기준이 반영되지 않음** — 화면이 보내는 `sortField`와 서버의 `sortBy`가 달랐습니다. 요청 필드명을 `sortField`로 통일하고 정렬, 커서 비교, 다음 커서 생성에 같은 기준을 적용했습니다. [#179](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/179)
- **스크롤 시 400 응답** — 다음 요청에 `idAfter`가 빠졌습니다. 이전 응답의 `nextIdAfter`를 전달하도록 수정된 프론트엔드 빌드를 반영한 뒤 다음 목록이 이어지는 것을 확인했습니다. [#185](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/pull/185)

---

## 11. 코드 리뷰

### 11-1. 잘된 점

- 목록과 전체 건수가 검색 조건을 공유해 필터를 추가할 때 두 쿼리의 기준이 달라질 가능성을 줄였습니다.
- 정렬값과 ID를 함께 비교해 이름이나 입사일이 같은 직원도 페이지 경계에서 구분합니다.
- DB 롤백과 파일 정리를 연결해 등록 실패 후 남는 프로필 파일을 줄였습니다.

### 11-2. 개선 제안

- 정렬 필드 선택 로직이 정렬, 커서 비교, 응답 생성에 나뉘어 있습니다. 새 기준을 추가할 때 세 위치가 일치하는지 필드별로 검증하는 테스트를 두면 좋습니다.
- 사번 순번 9999와 10000, 입사 연도가 바뀌는 경우를 테스트에 함께 넣으면 자릿수와 연도 규칙을 명확히 유지할 수 있습니다.

### 11-3. 팀에서 확인할 점

- 검색어나 정렬 조건을 바꿀 때 화면에서 `cursor`와 `idAfter`를 모두 비우고 첫 페이지부터 요청하는지 확인합니다.
- 사번 검색의 부분 일치 동작이 API 명세와 화면 안내에도 동일하게 반영돼 있는지 확인합니다.

### 11-4. 리뷰 요약

직원 등록에서는 사번 발급과 프로필 저장, 등록 이력이 한 요청에서 어떻게 연결되는지가 핵심입니다. 목록에서는 검색 조건을 유지하면서 마지막 직원의 정렬값과 ID를 함께 넘겨야 같은 이름의 직원도 빠짐없이 이어서 볼 수 있습니다.