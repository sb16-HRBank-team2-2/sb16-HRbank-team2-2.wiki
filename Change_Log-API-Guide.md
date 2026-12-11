<html><head></head><body><h1>직원 정보 수정 이력 관리 코드 정리</h1>
<p>hr-bank의 <strong>직원 정보 수정 이력(Change Log)</strong> 기능이 어떤 구조로 짜여 있는지, 이력이 <strong>쌓이는 흐름</strong>과 <strong>조회되는 흐름</strong>을 순서대로 따라가며 실제 코드로 설명하고 코드 리뷰 의견을 덧붙인 문서다. develop 브랜치(2026-12-11) 기준이며, 코드 블록은 설명에 필요한 부분만 발췌했다.</p>
<h2>목차</h2>
<ol>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#1-%EC%A0%84%EC%B2%B4-%EA%B5%AC%EC%A1%B0%EC%99%80-%EC%9A%94%EC%B2%AD-%ED%9D%90%EB%A6%84">전체 구조와 요청 흐름</a>
<ul>
<li>1-1. 계층 구조</li>
<li>1-2. 엔드포인트 목록</li>
<li>1-3. 이력이 쌓이는 시점</li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#2-%EC%9D%B4%EB%A0%A5-%EA%B8%B0%EB%A1%9D-%EC%A7%81%EC%9B%90-api%EC%99%80-%ED%95%A8%EA%BB%98-%EC%A0%80%EC%9E%A5">이력 기록: 직원 API와 함께 저장</a>
<ul>
<li>2-1. 스냅샷 만들기</li>
<li>2-2. 변경 항목(diff) 계산</li>
<li>2-3. record: 같은 트랜잭션에서 저장</li>
<li>2-4. 등록, 수정, 삭제별 흐름</li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#3-%EC%9A%94%EC%B2%AD%EC%9E%90-ip-%EC%B6%94%EC%B6%9C">요청자 IP 추출</a></li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#4-controller-%EC%A1%B0%ED%9A%8C-api%EC%9D%98-%EC%9E%85%EA%B5%AC">Controller: 조회 API의 입구</a></li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#5-%EA%B2%80%EC%83%89-%EC%A1%B0%EA%B1%B4-dto%EC%99%80-%EA%B2%80%EC%A6%9D">검색 조건 DTO와 검증</a></li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#6-service-%EC%A1%B0%ED%9A%8C-%EB%A1%9C%EC%A7%81">Service: 조회 로직</a>
<ul>
<li>6-1. search</li>
<li>6-2. findDetail</li>
<li>6-3. count</li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#7-repository-jpa--querydsl">Repository: JPA + QueryDSL</a>
<ul>
<li>7-1. 동적 검색 조건</li>
<li>7-2. 정렬과 커서 조건</li>
<li>7-3. 커서 검증</li>
</ul>
</li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#8-entity%EC%99%80-%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%9D%B8%EB%8D%B1%EC%8A%A4">Entity와 테이블, 인덱스</a></li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#9-dto%EC%99%80-mapper">DTO와 Mapper</a></li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#10-%EC%9C%A0%ED%98%95-%ED%95%84%ED%84%B0-%EB%B3%80%ED%99%98%EA%B8%B0-typeall">유형 필터 변환기 (type=ALL)</a></li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#11-%EC%98%88%EC%99%B8">예외</a></li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#12-%ED%95%9C-%EB%B2%88%EC%97%90-%EB%94%B0%EB%9D%BC%EA%B0%80-%EB%B3%B4%EA%B8%B0">한 번에 따라가 보기</a></li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#13-%ED%85%8C%EC%8A%A4%ED%8A%B8">테스트</a></li>
<li><a href="https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#14-%EC%BD%94%EB%93%9C-%EB%A6%AC%EB%B7%B0">코드 리뷰</a></li>
</ol>
<hr>
<h2>1. 전체 구조와 요청 흐름</h2>
<h3>1-1. 계층 구조</h3>
<pre><code>[이력 기록]
EmployeeController (POST / PATCH / DELETE /api/employees)
  → BasicEmployeeService
      → EmployeeDiffCalculator.Snapshot (변경 전/후 상태)
      → ChangeLogService.record(...)  ← 직원 변경과 같은 트랜잭션
          → EmployeeDiffCalculator (변경 항목 계산)
          → ChangeLogRepository.save

[이력 조회]
ChangeLogController (/api/change-logs)
  → ChangeLogService (인터페이스) → BasicChangeLogService (구현체)
      → ChangeLogRepository (JpaRepository + ChangeLogRepositoryCustom)
            └ ChangeLogRepositoryImpl (QueryDSL, 커서 검색과 개수 세기)
      → EmployeeRepository (상세 조회 시 현재 프로필 이미지 id)
      → ChangeLogMapper (MapStruct, 엔티티 → DTO)
  예외: BusinessException(ErrorCode) → GlobalExceptionHandler → ErrorResponse
</code></pre>
<h3>1-2. 엔드포인트 목록</h3>

메서드 | 경로 | 서비스 | 하는 일 | 성공 응답
-- | -- | -- | -- | --
GET | /api/change-logs | search | 사번·메모·IP·유형·기간 검색, 정렬, 커서 페이지네이션 | 200
GET | /api/change-logs/{id} | findDetail | 이력 한 건과 변경 항목(diffs), 직원 이름, 현재 프로필 이미지 id | 200
GET | /api/change-logs/count | count | 기간 내 이력 건수 (기본 최근 7일) | 200


<hr>
<h2>14. 코드 리뷰</h2>
<h3>14-1. 잘된 점</h3>
<ul>
<li><strong>트랜잭션 일관성:</strong> 이력 저장이 직원 변경과 같은 트랜잭션에 참여해 "변경은 됐는데 이력이 없는" 상태가 생기지 않는다.</li>
<li><strong>스냅샷 방식:</strong> 값을 바꾸기 전에 불변 record로 복사해 before/after를 정확히 비교한다. 부서를 이름으로 저장해 당시 상태가 남는다.</li>
<li><strong>이력 보존:</strong> 직원을 외래 키로 참조하지 않아 직원 삭제 후에도 이력이 남는다.</li>
<li><strong>동시성:</strong> 수정·삭제에 비관적 잠금을 써서 before 스냅샷이 다른 요청과 섞이지 않는다.</li>
<li><strong>커서 페이지네이션:</strong> <code>(정렬값, id)</code> 2차 정렬과 커서 조건, <code>idAfter</code>만 온 경우의 정렬값 조회, <code>cursor</code>만 온 경우의 거부로 누락·중복을 막는다. 복합 인덱스가 정렬 순서와 맞는다.</li>
<li><strong>동적 쿼리:</strong> QueryDSL로 조건을 필요할 때만 붙여 PostgreSQL null 파라미터 문제가 없고, 목록과 건수가 같은 조건을 공유한다.</li>
<li><strong>IP 위조 방지:</strong> 배포 환경을 근거로 X-Real-IP를 우선하고 추출 로직을 한 클래스에 모았다.</li>
</ul>
<h3>14-2. 개선 제안</h3>
<ul>
<li><strong>부분 일치 검색과 인덱스:</strong> 사번·메모·IP 검색은 <code>like '%값%'</code>이라 앞에 <code>%</code>가 붙어 B-tree 인덱스를 쓰지 못한다. <code>idx_change_log_employee_number</code>는 현재 검색에서는 거의 쓰이지 않는다. 데이터가 많아지면 PostgreSQL <code>pg_trgm</code> GIN 인덱스를 검토할 만하다.</li>
<li><strong>매 페이지 COUNT:</strong> <code>countByCondition</code>이 매 요청마다 실행된다. 이력은 계속 쌓이는 테이블이라, 데이터가 커지면 첫 페이지에서만 세거나 건수를 따로 보여 주는 방식을 고려할 만하다.</li>
<li><strong>프로필 이미지 변경 이력:</strong> 스냅샷에 프로필 이미지가 없어서, 사진만 바꾸면 이력이 남지 않는다. 요구사항 항목에는 없지만 필요하면 스냅샷 항목을 늘리면 된다.</li>
<li><strong>상세의 프로필 이미지는 "현재" 값:</strong> 상세 모달의 사진은 이력 시점이 아니라 <strong>지금</strong> 사진이다. 의도와 맞는지 팀에서 확인이 필요하다.</li>
<li><strong>대소문자 구분:</strong> 사번(<code>EMP-...</code>) 검색이 <code>contains</code>라서 <code>emp</code>로 검색하면 나오지 않는다. 직원 목록의 사번 검색(#167)과 규칙을 맞추면 좋다.</li>
</ul>
<h3>14-3. 팀에서 확인할 점</h3>
<ul>
<li><strong>IP 추출 순서:</strong> 요구사항 정의서(X-Forwarded-For 우선)와 구현(X-Real-IP 우선)이 다르다. 정의서 비고를 구현에 맞게 고칠지 결정이 필요하다.</li>
<li><strong>인프라 전제:</strong> X-Real-IP 우선은 "Railway 엣지가 X-Real-IP를 덮어쓴다"는 전제에 기대고 있다. 프록시 구성이 바뀌면 <code>ClientIpExtractor</code>에 신뢰 프록시 검사를 추가해야 한다.</li>
</ul>
<h3>14-4. 리뷰 요약</h3>
<p>직원 API의 트랜잭션 안에서 스냅샷 비교로 이력을 남기고, QueryDSL 커서 페이지네이션으로 조회하는 구조다. 트랜잭션 일관성, 동시성, 커서 경계 처리가 특히 잘 되어 있다. 실제 버그로 보이는 것은 없고, 개선 제안은 대용량 검색 성능(부분 일치 인덱스, COUNT)과 이력 항목 범위 수준이다.</p></body></html># 직원 정보 수정 이력 관리 코드 정리

hr-bank의 **직원 정보 수정 이력(Change Log)** 기능이 어떤 구조로 짜여 있는지, 이력이 **쌓이는 흐름**과 **조회되는 흐름**을 순서대로 따라가며 실제 코드로 설명하고 코드 리뷰 의견을 덧붙인 문서다. develop 브랜치(2026-12-11) 기준이며, 코드 블록은 설명에 필요한 부분만 발췌했다.

## 목차

1. [[전체 구조와 요청 흐름](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#1-%EC%A0%84%EC%B2%B4-%EA%B5%AC%EC%A1%B0%EC%99%80-%EC%9A%94%EC%B2%AD-%ED%9D%90%EB%A6%84)](#1-전체-구조와-요청-흐름)
   - 1-1. 계층 구조
   - 1-2. 엔드포인트 목록
   - 1-3. 이력이 쌓이는 시점
2. [[이력 기록: 직원 API와 함께 저장](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#2-%EC%9D%B4%EB%A0%A5-%EA%B8%B0%EB%A1%9D-%EC%A7%81%EC%9B%90-api%EC%99%80-%ED%95%A8%EA%BB%98-%EC%A0%80%EC%9E%A5)](#2-이력-기록-직원-api와-함께-저장)
   - 2-1. 스냅샷 만들기
   - 2-2. 변경 항목(diff) 계산
   - 2-3. record: 같은 트랜잭션에서 저장
   - 2-4. 등록, 수정, 삭제별 흐름
3. [[요청자 IP 추출](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#3-%EC%9A%94%EC%B2%AD%EC%9E%90-ip-%EC%B6%94%EC%B6%9C)](#3-요청자-ip-추출)
4. [[Controller: 조회 API의 입구](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#4-controller-%EC%A1%B0%ED%9A%8C-api%EC%9D%98-%EC%9E%85%EA%B5%AC)](#4-controller-조회-api의-입구)
5. [[검색 조건 DTO와 검증](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#5-%EA%B2%80%EC%83%89-%EC%A1%B0%EA%B1%B4-dto%EC%99%80-%EA%B2%80%EC%A6%9D)](#5-검색-조건-dto와-검증)
6. [[Service: 조회 로직](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#6-service-%EC%A1%B0%ED%9A%8C-%EB%A1%9C%EC%A7%81)](#6-service-조회-로직)
   - 6-1. search
   - 6-2. findDetail
   - 6-3. count
7. [[Repository: JPA + QueryDSL](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#7-repository-jpa--querydsl)](#7-repository-jpa--querydsl)
   - 7-1. 동적 검색 조건
   - 7-2. 정렬과 커서 조건
   - 7-3. 커서 검증
8. [[Entity와 테이블, 인덱스](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#8-entity%EC%99%80-%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%9D%B8%EB%8D%B1%EC%8A%A4)](#8-entity와-테이블-인덱스)
9. [[DTO와 Mapper](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#9-dto%EC%99%80-mapper)](#9-dto와-mapper)
10. [[유형 필터 변환기 (type=ALL)](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#10-%EC%9C%A0%ED%98%95-%ED%95%84%ED%84%B0-%EB%B3%80%ED%99%98%EA%B8%B0-typeall)](#10-유형-필터-변환기-typeall)
11. [[예외](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#11-%EC%98%88%EC%99%B8)](#11-예외)
12. [[한 번에 따라가 보기](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#12-%ED%95%9C-%EB%B2%88%EC%97%90-%EB%94%B0%EB%9D%BC%EA%B0%80-%EB%B3%B4%EA%B8%B0)](#12-한-번에-따라가-보기)
13. [[테스트](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#13-%ED%85%8C%EC%8A%A4%ED%8A%B8)](#13-테스트)
14. [[코드 리뷰](https://claude.ai/chat/3cc3fc4f-a7ff-4f18-902a-3163d46c7e66?artifact=0a3f4cbd-1241-4ab1-a57f-3b79cbe90028#14-%EC%BD%94%EB%93%9C-%EB%A6%AC%EB%B7%B0)](#14-코드-리뷰)

---

## 1. 전체 구조와 요청 흐름

### 1-1. 계층 구조

```
[이력 기록]
EmployeeController (POST / PATCH / DELETE /api/employees)
  → BasicEmployeeService
      → EmployeeDiffCalculator.Snapshot (변경 전/후 상태)
      → ChangeLogService.record(...)  ← 직원 변경과 같은 트랜잭션
          → EmployeeDiffCalculator (변경 항목 계산)
          → ChangeLogRepository.save

[이력 조회]
ChangeLogController (/api/change-logs)
  → ChangeLogService (인터페이스) → BasicChangeLogService (구현체)
      → ChangeLogRepository (JpaRepository + ChangeLogRepositoryCustom)
            └ ChangeLogRepositoryImpl (QueryDSL, 커서 검색과 개수 세기)
      → EmployeeRepository (상세 조회 시 현재 프로필 이미지 id)
      → ChangeLogMapper (MapStruct, 엔티티 → DTO)
  예외: BusinessException(ErrorCode) → GlobalExceptionHandler → ErrorResponse
```

### 1-2. 엔드포인트 목록

| 메서드 | 경로 | 서비스 | 하는 일 | 성공 응답 |
|---|---|---|---|---|
| GET | `/api/change-logs` | `search` | 사번·메모·IP·유형·기간 검색, 정렬, 커서 페이지네이션 | 200 |
| GET | `/api/change-logs/{id}` | `findDetail` | 이력 한 건과 변경 항목(diffs), 직원 이름, 현재 프로필 이미지 id | 200 |
| GET | `/api/change-logs/count` | `count` | 기간 내 이력 건수 (기본 최근 7일) | 200 |

이력을 **만드는 API는 따로 없다.** 요구사항대로 직원 등록·수정·삭제 API가 처리되는 중에 함께 저장된다.

### 1-3. 이력이 쌓이는 시점

| 직원 API | 이력 유형 | 변경 전(before) | 변경 후(after) |
|---|---|---|---|
| `POST /api/employees` | `CREATED` | 없음 | 등록된 직원 |
| `PATCH /api/employees/{id}` | `UPDATED` | 수정 전 직원 | 수정 후 직원 |
| `DELETE /api/employees/{id}` | `DELETED` | 삭제 전 직원 | 없음 |

---

## 2. 이력 기록: 직원 API와 함께 저장

### 2-1. 스냅샷 만들기

[[EmployeeDiffCalculator.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/util/EmployeeDiffCalculator.java)](../blob/develop/src/main/java/com/codeit/hrbank/util/EmployeeDiffCalculator.java)

```java
public record Snapshot(String name, String email, String employeeNumber, String department,
                       String position, String hireDate, String status) {

    public static Snapshot from(Employee employee) { ... }

    Map<String, String> toMap() { ... }   // LinkedHashMap: 항목 순서 고정
}
```

- 직원 엔티티의 **그 순간 값**을 문자열로 복사해 둔 불변 record다. 엔티티를 그대로 들고 있으면 수정 후에 "수정 전" 값을 알 수 없기 때문에, 값을 바꾸기 **전에** 스냅샷을 만든다.
- 부서는 id가 아니라 **부서 이름**으로 담는다. 이력 화면에서 바로 읽을 수 있고, 나중에 부서 이름이 바뀌어도 **당시 이름**이 이력에 남는다.
- `toMap()`은 `LinkedHashMap`이라서 이력 상세의 항목 순서가 항상 같다(이름 → 이메일 → 사번 → 부서 → 직함 → 입사일 → 상태).

### 2-2. 변경 항목(diff) 계산

```java
public record Diff(String propertyName, String before, String after) { }
```

| 유형 | 계산 방법 |
|---|---|
| `CREATED` | 모든 항목을 `before = null`, `after = 값`으로 |
| `UPDATED` | before와 after를 항목별로 비교해 **값이 다른 항목만** |
| `DELETED` | 모든 항목을 `before = 값`, `after = null`로 |

요구사항의 "변경된 속성만 propertyName, before, after로 저장"을 `UPDATED`에서 지킨다. 메모는 비교 대상이 아니다(이력의 메모 칸에 따로 저장).

### 2-3. record: 같은 트랜잭션에서 저장

```java
/**
 * 직원 변경 이력을 저장한다. 호출한 쪽의 트랜잭션에 참여한다.
 */
void record(ChangeLogType type, Snapshot before, Snapshot after, String memo, String ipAddress);
```

- `record`는 **새 트랜잭션을 열지 않고 직원 서비스의 트랜잭션에 참여**한다. 직원 변경이 롤백되면 이력도 같이 롤백되고, 이력 저장이 실패하면 직원 변경도 롤백된다. "직원은 바뀌었는데 이력은 없는" 상태가 생기지 않는다.
- `UPDATED`인데 바뀐 항목이 하나도 없으면(예: 같은 값으로 저장) **이력을 남기지 않는다.**
- 직원 사번과 이름을 **문자열로** 복사해 저장한다. 직원 테이블을 외래 키로 참조하지 않기 때문에, **직원을 삭제해도 이력은 그대로 남는다.**

### 2-4. 등록, 수정, 삭제별 흐름

[[BasicEmployeeService.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/service/basic/BasicEmployeeService.java)](../blob/develop/src/main/java/com/codeit/hrbank/service/basic/BasicEmployeeService.java)

**수정**

```java
Employee employee = employeeRepository.findByIdForUpdate(id)      // 비관적 잠금
        .orElseThrow(() -> new BusinessException(ErrorCode.EMPLOYEE_NOT_FOUND));

Snapshot before = Snapshot.from(employee);                          // 바꾸기 "전"
validateEmailChange(employee, request.email());
Department department = findDepartmentIfPresent(request.departmentId());

employee.update(...);
flushTranslatingEmailConflict();                                    // 이메일 유니크 위반 → DUPLICATE_EMAIL

changeLogService.record(ChangeLogType.UPDATED, before, Snapshot.from(employee),
        request.memo(), ipAddress);
```

- `findByIdForUpdate`는 `@Lock(PESSIMISTIC_WRITE)` 조회다. 같은 직원을 동시에 수정하면 뒤 요청이 앞 요청이 끝날 때까지 기다려서, **before 스냅샷이 다른 요청의 변경과 섞이지 않는다.**
- `flush`로 DB 제약을 먼저 확인한 뒤 이력을 저장한다. 동시에 같은 이메일로 바꿔 사전 검사를 둘 다 통과한 경우에도 DB 유니크 제약 위반을 `DUPLICATE_EMAIL`로 바꿔 응답한다.

**삭제**

```java
Snapshot before = Snapshot.from(employee);
changeLogService.record(ChangeLogType.DELETED, before, null, null, ipAddress);
employeeRepository.delete(employee);
```

삭제하면 직원 정보를 더 읽을 수 없으므로 **삭제 전에** 스냅샷을 만들어 기록한다.

**메모 정규화**

[[EmployeeUpdateRequest.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/dto/request/EmployeeUpdateRequest.java)](../blob/develop/src/main/java/com/codeit/hrbank/dto/request/EmployeeUpdateRequest.java)

```java
public EmployeeUpdateRequest {
    if (memo != null && memo.isBlank() && !containsForbiddenControl(memo)) {
        memo = null;
    }
}
```

화면은 메모를 비워 두면 빈 문자열(`""`)을 보낸다. 메모는 선택 값이므로 비어 있거나 공백만 있으면 **"메모 없음"(null)**으로 바꾼다. 다만 `isBlank()`는 `\u000B`, `\f` 같은 제어 문자도 공백으로 보기 때문에, 탭·줄바꿈 외의 제어 문자가 있으면 바꾸지 않고 검증기(`@NullOrNotBlank(allowLineBreaks = true)`)가 거부하게 둔다.

---

## 3. 요청자 IP 추출

[[ClientIpExtractor.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/util/ClientIpExtractor.java)](../blob/develop/src/main/java/com/codeit/hrbank/util/ClientIpExtractor.java)

```
1순위: X-Real-IP          (유효한 IP일 때)
2순위: X-Forwarded-For    (쉼표로 나뉜 값 중 첫 번째 유효한 IP)
3순위: request.getRemoteAddr()
```

- 배포 환경(Railway)은 프록시 뒤에서 동작하므로 `getRemoteAddr()`는 사용자 IP가 아니라 **프록시 IP**다. 그래서 헤더를 먼저 본다.
- **X-Forwarded-For는 클라이언트가 직접 써서 보낼 수 있어 위조가 쉽다.** Railway 엣지는 모든 요청의 `X-Real-IP`를 실제 접속 IP로 **덮어쓰므로**, 이를 1순위로 둔다.
- IPv4는 정규식, IPv6는 허용 문자 검사 후 `InetAddress`로 형식을 확인한다. 형식이 틀린 값은 건너뛴다.
- 이 IP는 **이력 기록용**이며 권한 판단에는 쓰지 않는다.
- 직원 등록·수정·삭제와 수동 백업이 모두 이 클래스를 쓴다. 프록시 구성이 바뀌면 이 한 곳만 고치면 된다.

> 요구사항 정의서 비고는 "X-Forwarded-For 우선"이지만, 위조 방지를 위해 #32 리뷰에서 X-Real-IP 우선으로 변경했다.

---

## 4. Controller: 조회 API의 입구

[[ChangeLogController.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/controller/ChangeLogController.java)](../blob/develop/src/main/java/com/codeit/hrbank/controller/ChangeLogController.java)

```java
@GetMapping
public ResponseEntity<CursorPageResponse<ChangeLogDto>> search(
        @Valid @ModelAttribute ChangeLogSearchRequest request) { ... }

// 고정 경로 /count는 변수 경로 /{id}보다 먼저 매칭되므로 상세 조회와 충돌하지 않는다.
@GetMapping("/count")
public ResponseEntity<Long> count(
        @RequestParam(required = false) Instant fromDate,
        @RequestParam(required = false) Instant toDate) { ... }

@GetMapping("/{id}")
public ResponseEntity<ChangeLogDetailDto> findDetail(@PathVariable Long id) { ... }
```

- 검색 파라미터가 11개라서 `@RequestParam`을 나열하지 않고 **`@ModelAttribute`로 record 하나에 묶었다.**
- `/count`를 추가하기 전에는 이 요청이 `/{id}`에 매칭되어 `"count"`를 `Long`으로 바꾸지 못해 400이 났다(#164). Spring은 **고정 경로를 변수 경로보다 우선**하므로 메서드만 추가하면 해결된다.

---

## 5. 검색 조건 DTO와 검증

[[ChangeLogSearchRequest.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/dto/request/ChangeLogSearchRequest.java)](../blob/develop/src/main/java/com/codeit/hrbank/dto/request/ChangeLogSearchRequest.java)

| 파라미터 | 타입 | 기본값 | 조건 |
|---|---|---|---|
| `employeeNumber` | String | - | 부분 일치 |
| `type` | ChangeLogType | - | 완전 일치 (`ALL`·빈 값은 조건 없음) |
| `memo` | String | - | 부분 일치 |
| `ipAddress` | String | - | 부분 일치 |
| `atFrom`, `atTo` | Instant | - | 범위 |
| `idAfter`, `cursor` | Long, String | - | 커서 |
| `size` | Integer | 10 | 1 ~ 100 |
| `sortField` | String | `at` | `at`, `ipAddress` |
| `sortDirection` | String | `desc` | `asc`, `desc` |

`validate()`가 서비스 시작 시점에 한 번 더 검사한다.

| 검사 | 실패 시 |
|---|---|
| `size`가 1 ~ 100 밖 | `INVALID_INPUT_VALUE` |
| `cursor`만 있고 `idAfter`가 없음 | `INVALID_INPUT_VALUE` |
| 허용되지 않은 `sortField` | `INVALID_SORT_FIELD` |
| 허용되지 않은 `sortDirection` | `INVALID_INPUT_VALUE` |
| `atFrom`이 `atTo`보다 늦음 | `INVALID_DATE_RANGE` |

정렬 필드는 중첩 enum `SortField { AT("at"), IP_ADDRESS("ipAddress") }`로 API 문자열과 엔티티 필드를 잇는다. 허용 목록 밖의 값은 여기서 막혀 저장소의 switch는 두 경우만 다룬다.

---

## 6. Service: 조회 로직

[[BasicChangeLogService.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/service/basic/BasicChangeLogService.java)](../blob/develop/src/main/java/com/codeit/hrbank/service/basic/BasicChangeLogService.java)

### 6-1. search

```java
request.validate();

List<ChangeLog> rows = changeLogRepository.searchByCursor(request);   // size + 1개
boolean hasNext = rows.size() > request.size();
List<ChangeLog> page = hasNext ? rows.subList(0, request.size()) : rows;
// 마지막 행의 정렬값과 id → nextCursor, nextIdAfter
long totalElements = changeLogRepository.countByCondition(request);
```

1. 검증
2. `size + 1`개 조회 → 한 개가 더 오면 다음 페이지가 있다
3. 마지막 행으로 `nextCursor`(정렬값), `nextIdAfter`(id) 생성
4. 커서 조건 없이 검색 조건만으로 전체 개수 계산

응답은 직원·부서 목록과 같은 공용 `CursorPageResponse(content, nextCursor, nextIdAfter, size, totalElements, hasNext)`다. 목록 응답(`ChangeLogDto`)에는 요구사항대로 **diffs를 포함하지 않는다.**

### 6-2. findDetail

```java
ChangeLog changeLog = changeLogRepository.findById(id)
        .orElseThrow(() -> new BusinessException(ErrorCode.CHANGE_LOG_NOT_FOUND));
Long profileImageId = findCurrentProfileImageId(changeLog.getEmployeeNumber());
return changeLogMapper.toDetailDto(changeLog, profileImageId);
```

```java
// EmployeeRepository
@Query("select f.id from Employee e join e.storedFile f where e.employeeNumber = :employeeNumber")
Optional<Long> findProfileImageIdByEmployeeNumber(@Param("employeeNumber") String employeeNumber);
```

- 상세 모달에 **직원의 현재 프로필 이미지**를 보여 주기 위해, 이력의 사번으로 프로필 이미지 id만 조회한다. 직원 엔티티 전체를 불러오지 않는다.
- 직원이 삭제됐거나 프로필이 없으면 `null`이다(#168).

### 6-3. count

```java
Instant to = toDate != null ? toDate : Instant.now();
Instant from = fromDate != null ? fromDate : to.minus(Duration.ofDays(7));
if (from.isAfter(to)) {
    throw new BusinessException(ErrorCode.INVALID_DATE_RANGE);
}
return changeLogRepository.countByAtBetween(from, to);
```

- 대시보드의 "최근 변경 건수" 카드가 파라미터 없이 호출하므로 기본값은 **최근 7일**이다.
- 기간만 필요하므로 검색용 `countByCondition` 대신 Spring Data 이름 규칙 쿼리 `countByAtBetween`(양 끝 포함)을 쓴다.

---

## 7. Repository: JPA + QueryDSL

[[ChangeLogRepository.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/repository/ChangeLogRepository.java)](../blob/develop/src/main/java/com/codeit/hrbank/repository/ChangeLogRepository.java) ·
[[ChangeLogRepositoryImpl.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/repository/ChangeLogRepositoryImpl.java)](../blob/develop/src/main/java/com/codeit/hrbank/repository/ChangeLogRepositoryImpl.java)

```java
public interface ChangeLogRepository extends JpaRepository<ChangeLog, Long>,
        ChangeLogRepositoryCustom {

    boolean existsByAtGreaterThanEqual(Instant at);      // 백업: 마지막 백업 이후 변경 여부
    long countByAtBetween(Instant from, Instant to);     // 대시보드 최근 변경 건수
}
```

```java
public ChangeLogRepositoryImpl(EntityManager entityManager) {
    this.queryFactory = new JPAQueryFactory(entityManager);
}
```

`JPAQueryFactory`를 빈으로 주입받지 않고 `EntityManager`로 직접 만든다. 그래서 `@DataJpaTest`처럼 일부 빈만 띄우는 테스트에서도 별도 설정(`QuerydslConfig`) 없이 동작한다.

### 7-1. 동적 검색 조건

```java
private BooleanExpression employeeNumberContains(String employeeNumber) {
    return StringUtils.hasText(employeeNumber)
            ? changeLog.employeeNumber.contains(employeeNumber.trim()) : null;
}
```

| 조건 | SQL |
|---|---|
| 사번, 메모, IP | `like '%값%'` (부분 일치) |
| 유형 | `type = ?` (완전 일치) |
| 기간 | `changed_at >= atFrom and changed_at <= atTo` |

각 헬퍼는 조건이 없으면 `null`을 돌려주고, `.where(a, b, c, ...)`는 `null`을 무시한 채 나머지를 **AND로 묶는다.** 요구사항의 "여러 조건은 모두 만족하는 결과"가 이 방식으로 구현된다. 목록 조회와 건수 조회가 **같은 조건 메서드를 공유**하므로 `totalElements`가 목록과 어긋나지 않는다.

> JPQL의 `:param is null or ...` 패턴은 PostgreSQL에서 null 파라미터의 타입을 추론하지 못해 `character varying ~~ bytea` 오류를 낼 수 있다(H2 테스트에서는 드러나지 않음). 이력 검색은 QueryDSL로 조건을 **필요할 때만 붙이기 때문에** 이 문제가 없다.

### 7-2. 정렬과 커서 조건

- 1차 정렬은 선택한 필드(`changed_at` 또는 `ip_address`), 2차 정렬은 항상 **id**다. 같은 시각이나 같은 IP의 이력이 여러 개여도 순서가 하나로 고정된다.
- 커서 조건은 "마지막으로 본 행 다음부터"다. 내림차순(기본값) 시간 정렬이면 다음과 같다.

```sql
changed_at < :cursor
OR (changed_at = :cursor AND id < :idAfter)
```

두 번째 조건이 없으면 같은 시각에 생긴 이력이 페이지 경계에 걸릴 때 일부가 빠진다.

### 7-3. 커서 검증

| 들어온 값 | 처리 |
|---|---|
| `cursor` + `idAfter` | 그대로 사용 |
| `idAfter`만 | 그 id의 행을 조회해 **정렬값을 찾아** 커서로 사용 |
| `cursor`만 | `INVALID_INPUT_VALUE` (동률 행이 빠질 수 있어 거부) |
| 없는 `idAfter`, 형식이 틀린 시간 커서 | `INVALID_CURSOR` |

`idAfter`만 보내는 클라이언트를 위해 정렬값을 조회하는 단계가 있다. 처음에는 `idAfter`만 오면 id만으로 비교해 일부 행을 건너뛰는 문제가 있었고, `cursor`만 오면 동률 행이 빠졌다(#102 리뷰). 테스트는 `size=1`로 동률 행이 페이지 경계에 걸리는 경우를 검증한다.

---

## 8. Entity와 테이블, 인덱스

[[ChangeLog.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/entity/ChangeLog.java)](../blob/develop/src/main/java/com/codeit/hrbank/entity/ChangeLog.java) ·
[[ChangeLogDiff.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/entity/ChangeLogDiff.java)](../blob/develop/src/main/java/com/codeit/hrbank/entity/ChangeLogDiff.java)

```java
@Entity
public class ChangeLog {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    @Enumerated(EnumType.STRING) private ChangeLogType type;
    @Column(length = 30) private String employeeNumber;
    @Column(length = 50, nullable = false) private String employeeName;
    @Column(length = 500) private String memo;
    @Column(length = 45) private String ipAddress;
    @Column(name = "changed_at") private Instant at;

    @OneToMany(mappedBy = "changeLog", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<ChangeLogDiff> diffs;

    public static ChangeLog create(ChangeLogType type, String employeeNumber,
                                   String employeeName, String memo, String ipAddress) { ... }
    public void addDiff(String propertyName, String before, String after) { ... }

    @PrePersist
    void prePersist() { if (at == null) at = Instant.now(); }
}
```

- `type`은 `STRING`으로 저장한다. enum 순서가 바뀌어도 저장된 값이 깨지지 않는다.
- `ipAddress` 길이 45는 IPv6 최대 길이(IPv4-mapped 포함)다.
- 필드 이름은 API 응답과 같은 `at`, 컬럼은 `changed_at`(TIMESTAMPTZ)이다. `Instant`라서 서버 시간대와 상관없이 UTC 기준으로 저장된다.
- 생성은 `create`, 항목 추가는 `addDiff`로만 한다. `cascade = ALL`이라 이력을 저장하면 변경 항목도 함께 저장된다.

**인덱스** ([[hrbank.sql](https://claude.ai/blob/develop/src/main/resources/hrbank.sql)](../blob/develop/src/main/resources/hrbank.sql))

| 인덱스 | 쓰이는 곳 |
|---|---|
| `idx_change_log_changed_at_id (changed_at, id)` | 기본 정렬(시간) + 커서 조건, 건수 API의 기간 조건 |
| `idx_change_log_ip_address_id (ip_address, id)` | IP 정렬 + 커서 조건 |
| `idx_change_log_employee_number (employee_number)` | 사번 조회 |
| `idx_change_log_diff_change_log_id (change_log_id)` | 상세 조회 시 변경 항목 조회 |

정렬 필드와 id를 묶은 **복합 인덱스**라서 `(정렬값, id)` 커서 조건과 `ORDER BY 정렬값, id`를 인덱스 순서대로 읽을 수 있다.

---

## 9. DTO와 Mapper

```java
public record ChangeLogDto(Long id, ChangeLogType type, String employeeNumber,
                           String memo, String ipAddress, Instant at) { }

public record ChangeLogDetailDto(Long id, ChangeLogType type, String employeeNumber,
                                 String memo, String ipAddress, Instant at,
                                 String employeeName, Long profileImageId,
                                 List<DiffDto> diffs) { }

public record DiffDto(String propertyName, String before, String after) { }
```

[[ChangeLogMapper.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/mapper/ChangeLogMapper.java)](../blob/develop/src/main/java/com/codeit/hrbank/mapper/ChangeLogMapper.java)

```java
@Mapper(componentModel = "spring")
public interface ChangeLogMapper {
    ChangeLogDto toDto(ChangeLog changeLog);

    @Mapping(target = "profileImageId", source = "profileImageId")
    ChangeLogDetailDto toDetailDto(ChangeLog changeLog, Long profileImageId);

    DiffDto toDiffDto(ChangeLogDiff diff);
}
```

- 상세 DTO = 목록 필드 + `employeeName`, `profileImageId`, `diffs` (요구사항과 같음).
- `profileImageId`는 이력 엔티티에 없는 값이라 서비스가 조회해서 **두 번째 인자로 넘긴다.**
- `diffs`는 MapStruct가 `toDiffDto`를 찾아 리스트 원소마다 자동으로 호출한다.

---

## 10. 유형 필터 변환기 (type=ALL)

[[ChangeLogTypeConverter.java](https://claude.ai/blob/develop/src/main/java/com/codeit/hrbank/config/ChangeLogTypeConverter.java)](../blob/develop/src/main/java/com/codeit/hrbank/config/ChangeLogTypeConverter.java)

```java
@Component
public class ChangeLogTypeConverter implements Converter<String, ChangeLogType> {
    @Override
    public ChangeLogType convert(String source) {
        String value = source.trim();
        if (value.isEmpty() || "ALL".equals(value)) {
            return null;
        }
        return ChangeLogType.valueOf(value);
    }
}
```

- 제공 프론트는 유형 필터에서 "전체"를 고르면 `type=ALL`을 보낸다. `ChangeLogType`에는 `ALL`이 없어 변환에 실패하고 400이 났다(#166).
- `@Component`로 등록한 `Converter`는 Spring Boot가 요청 파라미터 변환에 **자동으로** 사용한다.
- `ALL`을 enum에 추가하지 않은 이유: DB에 저장되는 이력 유형과 검색용 값이 섞이지 않게 하기 위해서다.

---

## 11. 예외

| ErrorCode | 상태 | 던지는 곳 |
|---|---|---|
| `CHANGE_LOG_NOT_FOUND` | 404 | `findDetail` |
| `INVALID_SORT_FIELD` | 400 | `ChangeLogSearchRequest.validate` |
| `INVALID_CURSOR` | 400 | 커서 해석 (없는 id, 잘못된 시간 형식) |
| `INVALID_DATE_RANGE` | 400 | `validate`(atFrom > atTo), `count`(fromDate > toDate) |
| `INVALID_INPUT_VALUE` | 400 | size 범위, cursor만 있는 요청, 정렬 방향, `@Valid` 실패, 알 수 없는 `type` |

모두 `GlobalExceptionHandler`를 거쳐 `ErrorResponse {timestamp, status, message, details}` 형태로 응답한다.

---

## 12. 한 번에 따라가 보기

### 직원 직함을 바꿀 때

`PATCH /api/employees/3` (`position: "사원" → "대리"`, `memo: "승진"`)

1. `ClientIpExtractor`가 요청자 IP를 뽑는다.
2. `findByIdForUpdate`로 직원 행을 잠그고 조회한다.
3. `Snapshot.from(employee)`로 **수정 전** 상태를 남긴다.
4. 직원을 수정하고 `flush`로 DB 제약을 확인한다.
5. `record(UPDATED, before, after, "승진", ip)`가 항목을 비교한다. `position`만 달라서 diff는 1개다.
6. 직원 변경과 이력이 **한 트랜잭션으로 커밋**된다.

### 이력 목록을 조회할 때

`GET /api/change-logs?employeeNumber=2500&type=UPDATED&size=2`

1. `ChangeLogTypeConverter`가 `"UPDATED"`를 `ChangeLogType.UPDATED`로 바꾼다.
2. `validate()` 통과 (size 2, 정렬 기본값 `at desc`).
3. QueryDSL이 다음과 같은 SQL을 실행한다.

```sql
select ... from change_log
where employee_number like '%2500%' and type = 'UPDATED'
order by changed_at desc, id desc
limit 3
```

4. 3건이 오면 `hasNext = true`, 앞의 2건만 담고 두 번째 행의 시각과 id가 `nextCursor`, `nextIdAfter`가 된다.
5. 다음 요청에 `cursor`, `idAfter`를 그대로 보내면 `changed_at < :cursor or (changed_at = :cursor and id < :idAfter)` 조건이 붙어 이어진다.

---

## 13. 테스트

| 대상 | 테스트 |
|---|---|
| 스냅샷, diff 계산 | `SnapshotFromEmployeeTest`, diff 계산기 테스트 |
| 이력 저장 | `BasicChangeLogServiceTest` (CREATED/UPDATED/DELETED, 변경 없음이면 저장 안 함) |
| 검색, 커서 | 저장소 `@DataJpaTest` (조건 조합, 정렬, `size=1` 동률 경계, 잘못된 커서) |
| 상세 프로필 이미지 | `ChangeLogDetailProfileImageTest` (있음, 없음, 삭제된 직원) |
| 건수 API | `ChangeLogCountServiceTest`, `ChangeLogCountRepositoryTest`, `ChangeLogCountControllerTest` |
| 유형 필터 | `ChangeLogTypeConverterTest`, `ChangeLogTypeFilterControllerTest` |
| IP 추출 | `ClientIpExtractorTest` (X-Real-IP 우선, 위조된 XFF, IPv6 등) |
| 직원 API 연동 | 직원 수정·삭제 서비스/통합 테스트 (잠금, 이메일 충돌, 삭제 이력) |

---

## 14. 코드 리뷰

### 14-1. 잘된 점

- **트랜잭션 일관성:** 이력 저장이 직원 변경과 같은 트랜잭션에 참여해 "변경은 됐는데 이력이 없는" 상태가 생기지 않는다.
- **스냅샷 방식:** 값을 바꾸기 전에 불변 record로 복사해 before/after를 정확히 비교한다. 부서를 이름으로 저장해 당시 상태가 남는다.
- **이력 보존:** 직원을 외래 키로 참조하지 않아 직원 삭제 후에도 이력이 남는다.
- **동시성:** 수정·삭제에 비관적 잠금을 써서 before 스냅샷이 다른 요청과 섞이지 않는다.
- **커서 페이지네이션:** `(정렬값, id)` 2차 정렬과 커서 조건, `idAfter`만 온 경우의 정렬값 조회, `cursor`만 온 경우의 거부로 누락·중복을 막는다. 복합 인덱스가 정렬 순서와 맞는다.
- **동적 쿼리:** QueryDSL로 조건을 필요할 때만 붙여 PostgreSQL null 파라미터 문제가 없고, 목록과 건수가 같은 조건을 공유한다.
- **IP 위조 방지:** 배포 환경을 근거로 X-Real-IP를 우선하고 추출 로직을 한 클래스에 모았다.

### 14-2. 개선 제안

- **부분 일치 검색과 인덱스:** 사번·메모·IP 검색은 `like '%값%'`이라 앞에 `%`가 붙어 B-tree 인덱스를 쓰지 못한다. `idx_change_log_employee_number`는 현재 검색에서는 거의 쓰이지 않는다. 데이터가 많아지면 PostgreSQL `pg_trgm` GIN 인덱스를 검토할 만하다.
- **매 페이지 COUNT:** `countByCondition`이 매 요청마다 실행된다. 이력은 계속 쌓이는 테이블이라, 데이터가 커지면 첫 페이지에서만 세거나 건수를 따로 보여 주는 방식을 고려할 만하다.
- **프로필 이미지 변경 이력:** 스냅샷에 프로필 이미지가 없어서, 사진만 바꾸면 이력이 남지 않는다. 요구사항 항목에는 없지만 필요하면 스냅샷 항목을 늘리면 된다.
- **상세의 프로필 이미지는 "현재" 값:** 상세 모달의 사진은 이력 시점이 아니라 **지금** 사진이다. 의도와 맞는지 팀에서 확인이 필요하다.
- **대소문자 구분:** 사번(`EMP-...`) 검색이 `contains`라서 `emp`로 검색하면 나오지 않는다. 직원 목록의 사번 검색(#167)과 규칙을 맞추면 좋다.

### 14-3. 팀에서 확인할 점

- **IP 추출 순서:** 요구사항 정의서(X-Forwarded-For 우선)와 구현(X-Real-IP 우선)이 다르다. 정의서 비고를 구현에 맞게 고칠지 결정이 필요하다.
- **인프라 전제:** X-Real-IP 우선은 "Railway 엣지가 X-Real-IP를 덮어쓴다"는 전제에 기대고 있다. 프록시 구성이 바뀌면 `ClientIpExtractor`에 신뢰 프록시 검사를 추가해야 한다.

### 14-4. 리뷰 요약

직원 API의 트랜잭션 안에서 스냅샷 비교로 이력을 남기고, QueryDSL 커서 페이지네이션으로 조회하는 구조다. 트랜잭션 일관성, 동시성, 커서 경계 처리가 특히 잘 되어 있다. 실제 버그로 보이는 것은 없고, 개선 제안은 대용량 검색 성능(부분 일치 인덱스, COUNT)과 이력 항목 범위 수준이다.