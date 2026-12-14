# 대시보드 API 코드 정리

총 직원 수가 12명인데 부서별 차트를 합치면 10명일 수 있습니다. 재직자가 10명이고 휴직자가 2명이면 총원에는 두 상태가 모두 포함되고, 부서별 차트에는 재직자만 포함됩니다.

제공된 화면이 어떤 조건으로 API를 호출하는지 살펴보고, 직원 수 추이 그래프의 점 하나가 만들어지는 과정을 따라갑니다. 기준 코드는 `develop` [b86611f](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/commit/b86611f74f8ce58a343f5e1e55f886a62b7a087f)입니다.

## 목차

1. [화면별 요청과 집계 기준](#1-화면별-요청과-집계-기준)
2. [직원 수와 분포 조회](#2-직원-수와-분포-조회)
3. [추이 조회 요청과 기간 검증](#3-추이-조회-요청과-기간-검증)
4. [기준일별 직원 수와 증감 계산](#4-기준일별-직원-수와-증감-계산)
5. [월별 추이 예시](#5-월별-추이-예시)
6. [테스트와 코드 리뷰](#6-테스트와-코드-리뷰)

## 1. 화면별 요청과 집계 기준

제공된 정적 리소스는 직원·변경 이력·백업 API를 각각 호출해 대시보드를 구성합니다. 아래는 화면이 사용하는 GET 요청입니다.

| 화면 | 경로 | 화면에서 지정하는 조건과 응답 |
| --- | --- | --- |
| 총 직원 수 | `/api/employees/count` | `status=ACTIVE`와 `status=ON_LEAVE`를 각각 호출해 숫자 두 개를 합산 |
| 이번 달 신규 입사자 | `/api/employees/count` | `status=ACTIVE`, `fromDate=이번 달 1일`로 조회한 인원 |
| 최근 변경 건수 | `/api/change-logs/count` | 기간 생략 시 요청 시점까지 최근 7일의 변경 이력 건수 |
| 마지막 백업 | `/api/backups/latest` | 기본 상태는 `COMPLETED`. 화면은 응답의 `endedAt`으로 경과 시간을 계산 |
| 부서별·직함별 분포 | `/api/employees/stats/distribution` | `status=ACTIVE`에 `groupBy=department` 또는 `position`을 조합 |
| 직원 수 추이 | `/api/employees/stats/trend` | 기본 화면은 `unit=month`로 조회. 기준일, 인원, 증감, 증감률을 배열로 반환 |

최근 변경 건수는 한 직원이 여러 번 수정되면 여러 건으로 집계됩니다. 마지막 백업은 시작 시각 내림차순, ID 내림차순으로 첫 건을 찾고, 일치하는 이력이 없으면 HTTP 200과 JSON `null`을 반환합니다.

관련 구현은 [변경 이력 가이드](Change_Log-API-Guide)와 [백업 가이드](Backup-API-Guide)에서 이어집니다.

## 2. 직원 수와 분포 조회

| 계층 | 코드 | 역할 |
| --- | --- | --- |
| Controller | [EmployeeCountController](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/controller/EmployeeCountController.java) | 요청 파라미터 변환, 추이 조회 기간 검증 |
| Service | [BasicEmployeeCountService](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/service/basic/BasicEmployeeCountService.java) | 조회 조건 구성, 비율 계산, 추이 구간 순회 |
| Repository | [EmployeeRepositoryImpl](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/repository/EmployeeRepositoryImpl.java) | 직원 검색과 같은 QueryDSL 조건으로 인원 집계 |
| Repository | [EmployeeRepository](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/repository/EmployeeRepository.java) | 부서·직함별 그룹 집계와 기준일 인원 조회 |

### 입사일로 인원 조회하기

```http
GET /api/employees/count?status=ACTIVE&fromDate=2026-03-01&toDate=2026-03-10
```

위 요청은 3월 1일부터 10일까지 입사한 직원 중 **현재 재직 상태인 사람**을 셉니다. 응답 본문은 `5`와 같은 숫자입니다. 양쪽 날짜를 포함하며 `fromDate`만 전달하면 오늘까지 조회합니다. 현재 구현은 `fromDate`가 있어야 종료일을 설정하므로 `toDate`만 보내면 입사일 필터가 적용되지 않습니다.

### 분포의 분모 확인하기

```http
GET /api/employees/stats/distribution?groupBy=department&status=ACTIVE
```

```json
[
  { "groupKey": "개발팀", "count": 6, "percentage": 60.0 },
  { "groupKey": "운영팀", "count": 4, "percentage": 40.0 }
]
```

저장소는 인원 내림차순, 동률이면 그룹명 오름차순으로 결과를 반환합니다. 서비스는 **같은 조건으로 조회한 그룹의 인원 합계**를 분모로 사용합니다. 예시의 개발팀 비율은 6 ÷ 10 × 100입니다.

`groupBy`의 기본값은 `department`이고 `position`을 지정하면 직함별로 묶습니다. `status`를 생략하면 상태 필터가 빠지므로 퇴사자도 포함될 수 있습니다. 직원 검색 조건은 [직원 관리 가이드](Employee-API-Guide)에서 확인할 수 있습니다.

## 3. 추이 조회 요청과 기간 검증

```http
GET /api/employees/stats/trend?from=2026-01-15&to=2026-03-10&unit=month
```

추이 API의 날짜 이름은 `from`과 `to`입니다. `to`를 생략하면 서버의 오늘 날짜를 사용합니다. `from`을 생략하면 종료일이 속한 구간까지 총 12개 구간을 만듭니다.

| `unit` | 시작일 생략 시 | 각 구간의 기준일 |
| --- | --- | --- |
| `day` | 종료일 11일 전 | 해당 날짜 |
| `week` | 11주 전 | 일요일. 한 주는 월요일부터 시작 |
| `month` (기본) | 11개월 전 | 월말 |
| `quarter` | 33개월 전 | 3·6·9·12월 말일 |
| `year` | 11년 전 | 12월 31일 |

마지막 구간의 끝이 `to`보다 늦으면 `to`를 기준일로 사용합니다. 예시에서는 3월 10일이 마지막 점입니다.

| 요청 조건 | HTTP | 오류 코드 |
| --- | --- | --- |
| `unit=hour` 등 지원하지 않는 단위 | 400 | `INVALID_TIME_UNIT` |
| 시작일이 종료일보다 늦거나 추이 구간이 366개를 초과 | 400 | `INVALID_DATE_RANGE` |
| 분포 조회에서 지원하지 않는 `groupBy` 지정 | 400 | `INVALID_GROUP_BY` |

366개 제한은 선택한 단위로 계산합니다. 예를 들어 2025년과 2026년 전체를 월별로 조회하면 24개 구간이므로 허용됩니다.

## 4. 기준일별 직원 수와 증감 계산

`BasicEmployeeCountService.getTrend`는 각 구간의 마지막 날짜를 구한 뒤 `countEmployeesOn`을 호출합니다. 이때 저장소는 다음 JPQL 조건을 적용합니다.

```sql
SELECT COUNT(employee)
FROM Employee employee
WHERE employee.hireDate <= :date
  AND (employee.resignedAt IS NULL OR employee.resignedAt > :date)
```

입사 당일부터 포함하고 퇴사 당일부터 제외합니다. 현재 휴직 중인 직원도 이 기간 조건을 충족하면 집계됩니다. 현재 퇴사 상태여도 퇴사 전 기준일에는 인원에 포함됩니다.

```java
long count = employeeRepository.countEmployeesOn(periodEnd);
long change = result.isEmpty() ? 0 : count - previousCount;
double changeRate = previousCount == 0 ? 0.0 : change * 100.0 / previousCount;
result.add(new EmployeeCountDto(periodEnd, count, change, changeRate));
```

첫 점의 증감과 증감률은 모두 0입니다. 직전 인원이 0명에서 3명으로 늘면 `change`는 3이고, 0으로 나누는 상황을 피하기 위해 `changeRate`는 0.0으로 응답합니다.

## 5. 월별 추이 예시

3절의 요청에 다음 직원 세 명을 적용해 봅니다.

| 직원 | 입사일 | 퇴사일 | 1월 31일 | 2월 28일 | 3월 10일 |
| --- | --- | --- | --- | --- | --- |
| A (휴직) | 2025-01-01 | 없음 | 포함 | 포함 | 포함 |
| B | 2026-01-31 | 2026-03-10 | 포함 | 포함 | 제외 |
| C | 2026-02-15 | 없음 | 제외 | 포함 | 포함 |
| **합계** | | | **2명** | **3명** | **2명** |

```json
[
  { "date": "2026-01-31", "count": 2, "change": 0, "changeRate": 0.0 },
  { "date": "2026-02-28", "count": 3, "change": 1, "changeRate": 50.0 },
  { "date": "2026-03-10", "count": 2, "change": -1, "changeRate": -33.333333333333336 }
]
```

A는 조회 시작일보다 일찍 입사했어도 1월 말 인원에 포함됩니다. 2월과 3월은 증감 인원의 절댓값이 같지만 직전 인원이 각각 2명과 3명이어서 증감률이 달라집니다.

## 6. 테스트와 코드 리뷰

| 저장소의 테스트 | 확인하는 동작 |
| --- | --- |
| [EmployeeStatsControllerTest](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/test/java/com/codeit/hrbank/controller/employee/EmployeeStatsControllerTest.java) | 입사일 필터, 종료일 기본값, 부서·직함 분포 응답 |
| [EmployeeStatsRepositoryTest](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/test/java/com/codeit/hrbank/repository/EmployeeStatsRepositoryTest.java) | 입사일 양쪽 경계와 상태별 그룹 집계 |
| [ChangeLogCountServiceTest](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/test/java/com/codeit/hrbank/service/ChangeLogCountServiceTest.java) | 변경 건수의 기본 조회 기간과 날짜 검증 |

**과거 수치가 달라질 수 있는 경우**

추이는 조회 시점에 남아 있는 직원 행으로 계산합니다. 직원을 물리 삭제하면 그 직원이 과거에 근무한 기간의 인원도 바뀔 수 있습니다. 과거 보고 수치를 고정해야 한다면 별도 집계 기록을 보관하는 방안을 검토할 수 있습니다.

**조회 비용 측정 제안**

현재는 구간마다 한 번씩 인원 집계 쿼리를 호출합니다. 월별 12개 구간이면 12회, 일별 365개 구간이면 365회입니다. 개선을 검토할 때는 동일한 데이터로 기준일 목록을 한 번에 집계하는 방식과 비교합니다. 5절의 날짜별 결과와 빈 구간의 0명이 보존되는지 먼저 확인하고, SQL 실행 횟수와 응답 시간을 측정합니다.

[API 명세](API) · [파일 관리 가이드](File-API-Guide) · [Wiki 홈](Home)
