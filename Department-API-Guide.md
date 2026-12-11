# 부서 API 코드 정리

hr-bank의 부서(Department) API가 어떤 구조로 짜여 있는지, 요청이 지나가는 순서대로 실제 코드를 보며 설명하고 코드 리뷰 의견을 덧붙인 문서다. `develop` 브랜치(`5176bbf`) 기준이며, 파일 링크는 저장소 루트 기준 상대 경로다.

## 목차

1. [전체 구조와 요청 흐름](#1-전체-구조와-요청-흐름)
   - [1-1. 계층 구조](#1-1-계층-구조)
   - [1-2. 엔드포인트 목록](#1-2-엔드포인트-목록)
2. [Controller: 요청을 받는 입구](#2-controller-요청을-받는-입구)
   - [2-1. 의존성 주입](#2-1-의존성-주입)
   - [2-2. 생성과 삭제 요청](#2-2-생성과-삭제-요청)
   - [2-3. 목록 조회 파라미터](#2-3-목록-조회-파라미터)
3. [Service: 규칙을 지키는 곳](#3-service-규칙을-지키는-곳)
   - [3-1. 클래스 구성과 트랜잭션](#3-1-클래스-구성과-트랜잭션)
   - [3-2. create](#3-2-create)
   - [3-3. delete](#3-3-delete)
   - [3-4. update](#3-4-update)
   - [3-5. find](#3-5-find)
   - [3-6. search](#3-6-search)
4. [Repository: 두 겹으로 된 저장소](#4-repository-두-겹으로-된-저장소)
   - [4-1. JPA 저장소와 쿼리 메서드](#4-1-jpa-저장소와-쿼리-메서드)
   - [4-2. Custom 저장소가 연결되는 방식](#4-2-custom-저장소가-연결되는-방식)
   - [4-3. searchByCursor](#4-3-searchbycursor)
   - [4-4. 검색어 조건](#4-4-검색어-조건)
   - [4-5. 정렬](#4-5-정렬)
   - [4-6. 커서 조건](#4-6-커서-조건)
   - [4-7. countByKeyword](#4-7-countbykeyword)
5. [Entity: 테이블 모양과 수정 규칙](#5-entity-테이블-모양과-수정-규칙)
6. [DTO: 요청과 응답의 형태](#6-dto-요청과-응답의-형태)
7. [Mapper: MapStruct로 자동 변환](#7-mapper-mapstruct로-자동-변환)
8. [정렬 기준 enum](#8-정렬-기준-enum)
9. [예외: 어디서 던지든 같은 모양으로 응답](#9-예외-어디서-던지든-같은-모양으로-응답)
10. [한 번에 따라가 보기](#10-한-번에-따라가-보기)
11. [코드 리뷰](#11-코드-리뷰)
    - [11-1. 잘된 점](#11-1-잘된-점)
    - [11-2. 개선 제안](#11-2-개선-제안)
    - [11-3. 팀에서 확인할 점](#11-3-팀에서-확인할-점)
    - [11-4. 리뷰 요약](#11-4-리뷰-요약)

---

## 1. 전체 구조와 요청 흐름

### 1-1. 계층 구조

```
DepartmentController  (/api/departments)
  → DepartmentService (인터페이스) → BasicDepartmentService (구현체)
      → DepartmentRepository (JpaRepository + DepartmentRepositoryCustom)
            └ DepartmentRepositoryImpl (QueryDSL, 커서 검색과 개수 세기)
      → EmployeeRepository (소속 직원 수, 삭제 가능 여부)
      → DepartmentMapper (MapStruct, 엔티티↔DTO)
  예외: BusinessException(ErrorCode) → GlobalExceptionHandler → ErrorResponse
```

### 1-2. 엔드포인트 목록

| 메서드 | 경로 | 서비스 | 하는 일 | 성공 응답 |
|---|---|---|---|---|
| GET | `/api/departments/{id}` | `find` | 부서 조회 후 직원 수를 채움 | 200 |
| POST | `/api/departments` | `create` | 이름 중복 검사 후 저장, 직원 수는 0 | 200 |
| PATCH | `/api/departments/{id}` | `update` | 자기 자신을 뺀 이름 중복 검사 후 수정 | 200 |
| DELETE | `/api/departments/{id}` | `delete` | 존재 확인, 소속 직원이 있으면 거부, 삭제 | 204 |
| GET | `/api/departments` | `search` | 검색어, 정렬, 커서 페이지네이션 | 200 |

엔드포인트 5개와 상태 코드는 참고 서버 Swagger 명세와 모두 일치한다.

---

## 2. Controller: 요청을 받는 입구

[DepartmentController.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/controller/DepartmentController.java)

### 2-1. 의존성 주입

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/departments")
public class DepartmentController {
    private final DepartmentService departmentService;
```

- `@RequiredArgsConstructor`(Lombok)가 `final` 필드를 받는 생성자를 만들고, Spring이 그 생성자로 `DepartmentService` 구현체를 주입한다. 컨트롤러는 구현체(`BasicDepartmentService`)가 아니라 **인터페이스**에만 의존한다.
- 메서드마다 하는 일은 "파라미터 받기 → 서비스 호출 → `ResponseEntity`로 감싸기" 세 단계뿐이다. 비즈니스 로직은 없다.

### 2-2. 생성과 삭제 요청

```java
@PostMapping
public ResponseEntity<DepartmentDto> create(@RequestBody @Valid DepartmentCreateRequest req)
```

- `@RequestBody`가 JSON을 `DepartmentCreateRequest` record로 바꾸고, `@Valid`가 그 안의 `@NotBlank`, `@Size` 같은 제약을 검사한다. 실패하면 메서드에 들어오기 전에 `MethodArgumentNotValidException`이 난다.
- 삭제는 본문이 없으므로 `ResponseEntity.noContent()`로 **204**를, 나머지는 **200**을 돌려준다.

### 2-3. 목록 조회 파라미터

```java
@GetMapping
public ResponseEntity<CursorPageResponse<DepartmentDto>> search(
        @RequestParam(required = false) String nameOrDescription,
        @RequestParam(required = false) Long idAfter,
        @RequestParam(required = false) String cursor,
        @RequestParam(defaultValue = "10") @Min(1) @Max(100) int size,
        @RequestParam(defaultValue = "establishedDate") String sortField,
        @RequestParam(defaultValue = "asc") String sortDirection)
```

- 쿼리 파라미터 6개를 받는다. 검색어와 커서는 선택이고, `size`, `sortField`, `sortDirection`은 기본값이 있다.
- `size`의 `@Min/@Max`는 Spring 6.1 이상의 메서드 검증이 처리한다. 클래스에 `@Validated`가 없어도 동작하며, 어기면 `HandlerMethodValidationException`이 나고 전역 핸들러가 400으로 바꾼다.
- `sortField`를 문자열로 받고 enum 변환은 서비스에서 한다. 잘못된 값일 때 우리가 정한 에러 코드(`INVALID_SORT_FIELD`)로 응답하기 위해서다.

---

## 3. Service: 규칙을 지키는 곳

인터페이스 [DepartmentService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/service/DepartmentService.java)에 메서드 5개(`create`, `delete`, `find`, `update`, `search`)가 선언되어 있고, 구현은 [BasicDepartmentService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/service/basic/BasicDepartmentService.java)에 있다.

### 3-1. 클래스 구성과 트랜잭션

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class BasicDepartmentService implements DepartmentService {
    private final DepartmentRepository departmentRepository;
    private final EmployeeRepository employeeRepository;
    private final DepartmentMapper departmentMapper;
```

- 클래스 전체를 `readOnly = true`로 두고, 쓰기 메서드(`create`, `delete`, `update`)에만 `@Transactional`을 다시 붙였다. 메서드 쪽 설정이 클래스 설정을 덮어쓴다. 읽기 전용이면 Hibernate가 변경 감지용 스냅샷을 만들지 않아 조회가 조금 가볍다.
- 부서 서비스지만 `EmployeeRepository`도 받는다. 직원 수를 세고 삭제 가능 여부를 판단하려면 직원 테이블이 필요하기 때문이다.

### 3-2. create

```java
Department department = departmentMapper.toEntity(req);
if (departmentRepository.existsByName(department.getName())) {
    throw new BusinessException(ErrorCode.DUPLICATE_DEPARTMENT_NAME);
}
departmentRepository.save(department);
return departmentMapper.toResponse(department);
```

요청을 엔티티로 바꾸고, 같은 이름이 있으면 예외를 던지고, 저장한 뒤 DTO로 돌려준다. 새 부서는 직원이 없으므로 직원 수 인자가 없는 `toResponse(department)`를 쓰고, 매퍼가 `employeeCount`를 0으로 채운다.

### 3-3. delete

```java
if (!departmentRepository.existsById(id)) throw ... DEPARTMENT_NOT_FOUND;
if (employeeRepository.existsByDepartmentId(id)) throw ... DEPARTMENT_HAS_EMPLOYEES;
departmentRepository.deleteById(id);
```

없는 부서면 404, 소속 직원이 있으면 400으로 거부한다. `Employee.department`가 `nullable = false`인 외래 키라서 직원이 남은 부서를 지우면 DB 오류가 나는데, 그 전에 의미 있는 메시지로 막는 것이다.

### 3-4. update

```java
Department department = departmentRepository.findById(id).orElseThrow(...);
if (departmentRepository.existsByNameAndIdNot(req.name(), id)) throw ... DUPLICATE_DEPARTMENT_NAME;
department.update(req.name(), req.description(), req.establishedDate());
departmentRepository.save(department);
long employeeCount = employeeRepository.countByDepartmentId(id);
return departmentMapper.toResponse(department, employeeCount);
```

- 중복 검사에 `existsByNameAndIdNot`을 쓴 것이 핵심이다. 그냥 `existsByName`이면 이름은 그대로 두고 설명만 고칠 때도 **자기 자신**과 이름이 겹쳐 실패한다. "id가 나와 다른 부서 중 같은 이름"만 찾아서 이를 피한다.
- 수정은 setter가 아니라 엔티티의 `update()` 메서드로 한다.

### 3-5. find

`findById`로 찾고, 없으면 404, 있으면 `countByDepartmentId`로 직원 수를 세서 함께 돌려준다.

### 3-6. search

가장 복잡한 메서드라 단계별로 본다.

**1단계: 검증과 변환**

```java
DepartmentSortField field = DepartmentSortField.from(sortField);   // "name" → NAME
boolean ascending = parseDirection(sortDirection);                 // "asc"/"desc" → true/false
Object cursorValue = parseCursor(field, cursor, idAfter);          // 문자열 커서 → 실제 타입
String keyword = (nameOrDescription == null || nameOrDescription.isBlank())
        ? null : nameOrDescription.strip();
```

문자열 파라미터를 쓸 수 있는 타입으로 바꾼다. 공백뿐인 검색어는 `null`로 바꿔 "검색 조건 없음"으로 처리한다.

커서 처리의 중심은 `parseCursor`다.

```java
boolean hasCursor = cursor != null && !cursor.isBlank();
if (hasCursor != (idAfter != null)) throw ... INVALID_CURSOR;  // 둘 중 하나만 오면 오류
if (!hasCursor) return null;                                   // 첫 페이지
return switch (field) {
    case NAME -> cursor;                               // 이름 정렬이면 문자열 그대로
    case ESTABLISHED_DATE -> LocalDate.parse(cursor);  // 날짜 정렬이면 "2024-01-01" → LocalDate
};
```

커서는 "마지막으로 본 행의 정렬값"이라서 정렬 기준에 따라 타입이 달라진다. 그래서 `Object`로 돌려주고, 저장소에서 다시 캐스팅한다.

**2단계: `size + 1`개 조회**

```java
List<DepartmentDto> rows = departmentRepository.searchByCursor(
        keyword, field, ascending, cursorValue, idAfter, size + 1);
boolean hasNext = rows.size() > size;
List<DepartmentDto> content = hasNext ? rows.subList(0, size) : rows;
```

10개를 원하면 11개를 가져와 본다. 11개가 오면 다음 페이지가 있다는 뜻이고, 응답에는 앞의 10개만 담는다.

**3단계: 다음 커서 만들기**

```java
if (hasNext) {
    DepartmentDto last = content.get(content.size() - 1);
    nextCursor = cursorOf(field, last);   // 이름 또는 설립일 문자열
    nextIdAfter = last.id();
}
```

클라이언트는 응답의 `nextCursor`, `nextIdAfter`를 다음 요청의 `cursor`, `idAfter`로 그대로 보내면 된다.

**4단계: 전체 개수**

```java
long totalElements = departmentRepository.countByKeyword(keyword);
```

커서 조건 없이 검색어 조건만으로 센다. 결과는 [CursorPageResponse](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/dto/response/CursorPageResponse.java) record(`content`, `nextCursor`, `nextIdAfter`, `size`, `totalElements`, `hasNext`)로 감싼다. 이 record는 직원, 변경 이력 목록에서도 같이 쓰는 공용 형식이다.

---

## 4. Repository: 두 겹으로 된 저장소

### 4-1. JPA 저장소와 쿼리 메서드

[DepartmentRepository.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/repository/DepartmentRepository.java)

```java
public interface DepartmentRepository
        extends JpaRepository<Department, Long>, DepartmentRepositoryCustom {
    boolean existsByName(String name);
    boolean existsByNameAndIdNot(String name, Long id);
}
```

- `JpaRepository`에서 `findById`, `save`, `existsById`, `deleteById`를 물려받는다.
- `existsByName`, `existsByNameAndIdNot`은 메서드 이름만 쓰면 Spring Data가 쿼리를 만들어 주는 **쿼리 메서드**다. `existsByNameAndIdNot`은 `where name = ? and id <> ?`가 된다.
- 이름 규칙으로 표현하기 어려운 동적 검색은 `DepartmentRepositoryCustom`으로 따로 뺐다.

### 4-2. Custom 저장소가 연결되는 방식

인터페이스 [DepartmentRepositoryCustom](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/repository/DepartmentRepositoryCustom.java)을 선언하고, 이름이 `저장소이름 + Impl`인 클래스 [DepartmentRepositoryImpl](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/repository/DepartmentRepositoryImpl.java)을 만들면 Spring Data가 이름으로 찾아 자동으로 붙인다. 그래서 서비스는 `departmentRepository` 하나로 JPA 메서드와 QueryDSL 메서드를 모두 부를 수 있다.

```java
public DepartmentRepositoryImpl(EntityManager entityManager) {
    this.queryFactory = new JPAQueryFactory(entityManager);
}
private static final QDepartment d = department;
private static final QEmployee e = employee;
```

`QDepartment`, `QEmployee`는 빌드할 때 QueryDSL이 엔티티를 보고 만들어 주는 클래스다. `d.name`, `d.establishedDate`처럼 필드를 자바 코드로 참조하므로 오타가 있으면 컴파일 단계에서 잡힌다.

### 4-3. searchByCursor

```java
return queryFactory
        .select(Projections.constructor(DepartmentDto.class,
                d.id, d.name, d.description, d.establishedDate,
                JPAExpressions.select(e.count()).from(e).where(e.department.eq(d))))
        .from(d)
        .where(keywordContains(keyword), cursorCondition(sortField, ascending, cursor, idAfter))
        .orderBy(ordering(sortField, ascending))
        .limit(limit)
        .fetch();
```

- 엔티티를 가져온 뒤 변환하지 않고 `Projections.constructor`로 **바로 `DepartmentDto`를 만든다**. 다섯 번째 값인 직원 수는 상관 서브쿼리 `(select count(*) from employee where department_id = d.id)`로 같은 쿼리 안에서 구한다. 부서 10개를 조회해도 SQL은 한 번이다.
- `.where(a, b)`에 여러 조건을 쉼표로 넘기면 AND로 묶이고, **`null`인 조건은 무시된다**. 그래서 아래 헬퍼들이 "조건 없음"일 때 `null`을 돌려주는 방식으로 동적 쿼리를 만든다.

### 4-4. 검색어 조건

```java
private BooleanExpression keywordContains(String keyword) {
    if (StringUtils.isNullOrEmpty(keyword)) return null;
    return d.name.contains(keyword).or(d.description.contains(keyword));
}
```

검색어가 이름 **또는** 설명에 포함되면 걸린다. SQL로는 `name like '%검색어%' or description like '%검색어%'`다.

### 4-5. 정렬

```java
private OrderSpecifier<?>[] ordering(DepartmentSortField sortField, boolean ascending) {
    OrderSpecifier<?> primary = switch (sortField) {
        case NAME -> ascending ? d.name.asc() : d.name.desc();
        case ESTABLISHED_DATE -> ascending ? d.establishedDate.asc() : d.establishedDate.desc();
    };
    OrderSpecifier<?> secondary = ascending ? d.id.asc() : d.id.desc();
    return new OrderSpecifier<?>[]{primary, secondary};
}
```

1차는 선택한 필드, 2차는 항상 `id`로 정렬한다. 설립일이 같은 부서가 여럿이면 순서가 정해지지 않는데, `id`를 붙여 순서를 하나로 고정한다. 커서 방식은 순서가 고정되어야 동작한다.

### 4-6. 커서 조건

```java
private <T extends Comparable<?>> BooleanExpression afterCursor(
        ComparableExpression<T> path, T cursor, Long idAfter, boolean ascending) {
    BooleanExpression beyond = ascending ? path.gt(cursor) : path.lt(cursor);
    BooleanExpression sameValueNextId =
            path.eq(cursor).and(ascending ? d.id.gt(idAfter) : d.id.lt(idAfter));
    return beyond.or(sameValueNextId);
}
```

"마지막으로 본 행 다음부터"를 뜻하는 조건이다. 오름차순이면 SQL은 다음과 같다.

```sql
established_date > '2024-01-01'
OR (established_date = '2024-01-01' AND id > 7)
```

정렬값이 커서보다 뒤인 행, 또는 정렬값은 같지만 id가 더 뒤인 행을 가져온다. 두 번째 조건이 없으면 같은 날 세워진 부서가 페이지 경계에 걸릴 때 일부가 빠진다. 제네릭 `ComparableExpression<T>`로 만들어 이름(String)과 설립일(LocalDate) 두 경우를 메서드 하나로 처리한다.

### 4-7. countByKeyword

같은 `keywordContains` 조건을 재사용하고 커서 조건 없이 `count`만 센다. 그래서 `totalElements`는 어느 페이지에서든 "검색 결과 전체 개수"다.

---

## 5. Entity: 테이블 모양과 수정 규칙

[Department.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/entity/Department.java)

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@EntityListeners(AuditingEntityListener.class)
public class Department {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    @Column(nullable = false, unique = true, length = 100) private String name;
    @Column(length = 500) private String description;
    @Column(nullable = false) private LocalDate establishedDate;
    @Column(nullable = false, updatable = false) @CreatedDate private Instant createdAt;
    @Column(nullable = false) @LastModifiedDate private Instant updatedAt;
```

- `IDENTITY`라서 id는 DB의 자동 증가 값을 쓴다.
- `name`의 `unique = true`는 DB에도 유일 제약을 만든다. 서비스의 `existsByName` 검사를 통과한 두 요청이 동시에 저장하더라도 DB가 하나를 막고, 이때 나는 `DataIntegrityViolationException`은 전역 핸들러가 400으로 바꾼다.
- `@CreatedDate`, `@LastModifiedDate`는 `AuditingEntityListener`가 저장·수정 시각을 자동으로 채운다. `updatable = false`라서 생성 시각은 한 번 정해지면 바뀌지 않는다.
- JPA는 기본 생성자가 필요하지만 `PROTECTED`로 막아 우리 코드에서 빈 객체를 만들지 못하게 했다. 생성은 `new Department(name, description, establishedDate)`로만, 수정은 `update(...)`로만 할 수 있고 setter는 없다.

직원 쪽에서는 [Employee.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/entity/Employee.java)가 `@ManyToOne(fetch = LAZY) @JoinColumn(name = "department_id", nullable = false)`로 부서를 참조한다. 부서 엔티티는 직원 목록을 갖지 않는 **단방향** 관계라서, 직원 수는 매번 `EmployeeRepository`나 서브쿼리로 센다.

---

## 6. DTO: 요청과 응답의 형태

모두 Java `record`라서 불변이고, 생성자·접근자·`equals`가 자동으로 생긴다.

```java
public record DepartmentCreateRequest(
        @NotBlank @Size(max = 100) String name,
        @Size(max = 500) String description,
        @NotNull LocalDate establishedDate) {}
```

제약 길이(100, 500)가 엔티티 컬럼 길이와 같아서 DB에 들어가기 전에 400으로 걸러진다. [DepartmentUpdateRequest](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/dto/request/DepartmentUpdateRequest.java)도 필드와 제약이 똑같다.

```java
public record DepartmentDto(Long id, String name, String description,
                            LocalDate establishedDate, long employeeCount) {}
```

응답에는 `createdAt`, `updatedAt`이 빠지고 엔티티에 없는 `employeeCount`가 더해진다. 엔티티를 그대로 내보내지 않고 화면에 필요한 모양으로 따로 만든 것이다. 이 record의 필드 순서는 저장소의 `Projections.constructor(...)`에 넘기는 값 순서와 정확히 맞아야 한다.

---

## 7. Mapper: MapStruct로 자동 변환

[DepartmentMapper.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/mapper/DepartmentMapper.java)

```java
@Mapper(componentModel = "spring")
public interface DepartmentMapper {
    @Mapping(target = "employeeCount", constant = "0L")
    DepartmentDto toResponse(Department department);
    DepartmentDto toResponse(Department department, long employeeCount);
    Department toEntity(DepartmentCreateRequest req);
}
```

- 인터페이스만 쓰면 빌드할 때 MapStruct가 `DepartmentMapperImpl`을 생성하고, `componentModel = "spring"` 덕분에 Spring 빈으로 등록되어 서비스에 주입된다.
- 이름이 같은 필드끼리 자동으로 복사한다. 첫 번째 `toResponse`는 엔티티에 `employeeCount`가 없으므로 상수 0을 넣고, 두 번째는 **메서드 파라미터 이름 `employeeCount`가 DTO 필드 이름과 같아서** 그 값을 그대로 쓴다.
- `toEntity`는 `Department`의 public 생성자(`name`, `description`, `establishedDate`)를 찾아 호출한다.

---

## 8. 정렬 기준 enum

[DepartmentSortField.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/entity/type/DepartmentSortField.java)

```java
NAME("name"),
ESTABLISHED_DATE("establishedDate");

public static DepartmentSortField from(String value) {
    return Arrays.stream(values())
            .filter(field -> field.getFieldName().equals(value))
            .findFirst()
            .orElseThrow(() -> new BusinessException(ErrorCode.INVALID_SORT_FIELD, "sortField: " + value));
}
```

API에서 쓰는 문자열(`"establishedDate"`)과 자바 상수(`ESTABLISHED_DATE`)를 이어 준다. 허용 목록 밖의 값은 여기서 바로 400이 되므로 저장소의 `switch`는 두 경우만 다루면 된다. 아무 문자열이나 정렬 컬럼으로 쓰지 못하게 막는 역할도 한다.

---

## 9. 예외: 어디서 던지든 같은 모양으로 응답

서비스는 [BusinessException](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/exception/BusinessException.java)에 [ErrorCode](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/exception/ErrorCode.java)를 담아 던진다. 부서와 관련된 코드는 다음과 같다.

| ErrorCode | 상태 | 던지는 곳 |
|---|---|---|
| `DEPARTMENT_NOT_FOUND` | 404 | find, update, delete |
| `DUPLICATE_DEPARTMENT_NAME` | 400 | create, update |
| `DEPARTMENT_HAS_EMPLOYEES` | 400 | delete |
| `INVALID_SORT_FIELD` | 400 | `DepartmentSortField.from` |
| `INVALID_CURSOR` | 400 | `parseCursor` |
| `INVALID_INPUT_VALUE` | 400 | `parseDirection`, `@Valid`/`@Min` 실패 |

[GlobalExceptionHandler](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/exception/GlobalExceptionHandler.java)(`@RestControllerAdvice`)가 예외 종류별로 받아 모두 `toResponse(errorCode, details)`로 보낸다. 응답은 항상 [ErrorResponse](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/develop/src/main/java/com/codeit/hrbank/dto/response/ErrorResponse.java) `{timestamp, status, message, details}` 형태다. `message`는 ErrorCode의 고정 문구이고, `details`는 `"sortField: abc"`처럼 무엇이 틀렸는지를 담는다. DB 제약 위반은 SQL이 노출되지 않도록 `details`를 비우고, 예상하지 못한 예외는 500으로 처리한다.

---

## 10. 한 번에 따라가 보기

`GET /api/departments?sortField=name&size=2` 요청을 따라가 본다.

1. 컨트롤러가 파라미터를 받는다(`size=2`, `sortDirection`은 기본값 `asc`, 커서 없음).
2. 서비스가 `NAME`, 오름차순, 커서 `null`로 바꾸고 저장소에 3개(`size + 1`)를 요청한다.
3. QueryDSL이 다음 SQL을 실행한다.
   ```sql
   select id, name, description, established_date, (직원 수 서브쿼리)
   from department
   order by name asc, id asc
   limit 3
   ```
4. 3개가 오면 `hasNext = true`, 앞의 2개만 담고, 두 번째 행의 이름과 id가 `nextCursor`, `nextIdAfter`가 된다.
5. 다음 요청 `?sortField=name&size=2&cursor=개발팀&idAfter=4`에서는 `where name > '개발팀' or (name = '개발팀' and id > 4)` 조건이 붙어 그다음 행부터 이어진다.

---

## 11. 코드 리뷰

### 11-1. 잘된 점

- **얇은 컨트롤러**: 검증은 `@Valid`와 `@Min/@Max`에 맡기고 로직은 서비스로 넘긴다.
- **트랜잭션 구성**: 클래스는 `readOnly = true`, 쓰기 메서드만 `@Transactional`로 구분했다.
- **읽기 쉬운 `search`**: 검증·변환 → `size + 1` 조회 → 다음 커서 → 전체 개수 순서가 주석과 함께 정리되어 있다.
- **커서 짝 검증**: `cursor`와 `idAfter` 중 하나만 오면 `INVALID_CURSOR`로 막아 커서 상태가 어긋나는 것을 방지한다.
- **N+1 회피**: DTO 프로젝션과 직원 수 서브쿼리로 부서마다 따로 세지 않는다.
- **동률 처리**: `id` 2차 정렬과 `(값, id)` 커서 조건으로 같은 이름·설립일이 여러 개여도 누락·중복이 없다. 2차 정렬 방향을 1차와 같게 둔 것도 커서 조건과 일관된다.
- **엔티티 캡슐화**: 기본 생성자 `PROTECTED`, setter 없음, `name`의 DB 유일 제약으로 동시 생성까지 막는다.
- **테스트**: 컨트롤러, 서비스(단위·통합), 저장소(검색 포함), 엔티티, 매퍼, 정렬 enum까지 8개 파일로 고르게 있다.

### 11-2. 개선 제안

- **불필요한 `save`**: `update`의 `departmentRepository.save(department)`는 영속 상태 엔티티라 변경 감지로 반영되므로 없어도 된다.
- **삭제 쿼리 수**: `existsById` → `existsByDepartmentId` → `deleteById` 순인데, Spring Data의 `deleteById`는 내부에서 다시 조회한다. `findById` 한 번으로 받아 `delete(entity)`를 쓰면 쿼리가 하나 줄어든다.
- **매 페이지 COUNT**: `countByKeyword`가 매 요청마다 실행된다. 지금은 부서 수가 적어 문제없지만, 데이터가 커지면 첫 페이지에서만 세는 방식을 고려할 만하다.
- **커서 타입 안정성**: 저장소의 `(String) cursor`, `(LocalDate) cursor` 캐스팅은 서비스의 `parseCursor`와 짝이 맞아야만 안전하다. 정렬 필드별 파싱을 `DepartmentSortField`로 옮기면 `Object` 전달이 사라진다.
- **중복된 요청 DTO**: `DepartmentCreateRequest`와 `DepartmentUpdateRequest`가 완전히 같다. PATCH인데 모든 필드가 필수라 사실상 PUT처럼 동작한다.
- **파라미터 규칙 차이**: `DepartmentSortField.from`은 대소문자를 구분해 `EstablishedDate`가 400이 되지만, `sortDirection`은 대소문자를 무시한다.
- **사소한 정리**: `ResponseEntity.ok().body(x)`는 `ResponseEntity.ok(x)`로 줄일 수 있다.

### 11-3. 팀에서 확인할 점

- **대소문자 구분 검색**: `keywordContains`가 `contains`라서 `dev`로 검색하면 `Dev`가 나오지 않는다. 의도라면 그대로 두고, 아니라면 `containsIgnoreCase`로 바꿔야 한다.

### 11-4. 리뷰 요약

Controller → Service 인터페이스 → 구현체 → JPA + QueryDSL 커스텀 저장소로 이어지는 표준 계층형 구조이며, 커서 페이지네이션의 동률 처리와 N+1 회피가 특히 잘 되어 있다. 실제 버그로 보이는 것은 없고, 개선 제안은 쿼리 수 절약과 타입 안정성 수준이다.
