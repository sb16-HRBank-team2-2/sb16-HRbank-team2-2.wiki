# hr-bank 코딩 컨벤션

hr-bank 팀의 브랜치 전략, 커밋·PR 컨벤션, 코드 스타일을 정리한 문서다. Notion "코딩 컨벤션" 페이지에 적힌 규칙과, 머지된 코드·커밋·PR에서 팀이 실제로 지켜 온 관례를 함께 담았다.

> 출처 표시: **[Notion]** 은 Notion 컨벤션 페이지에 명시된 규칙, **[CodeRabbit]** 은 `.coderabbit.yml` 리뷰 지침, **[관례]** 는 문서에는 없지만 코드와 기록에서 일관되게 보이는 방식이다. 2026-12-11 `develop` 기준.

## 목차

1. [브랜치 전략](#1-브랜치-전략)
   - [1-1. 브랜치 종류](#1-1-브랜치-종류)
   - [1-2. 브랜치 이름](#1-2-브랜치-이름)
   - [1-3. 작업 흐름](#1-3-작업-흐름)
2. [커밋 컨벤션](#2-커밋-컨벤션)
   - [2-1. 형식과 타입](#2-1-형식과-타입)
   - [2-2. 작성 규칙](#2-2-작성-규칙)
3. [PR 컨벤션](#3-pr-컨벤션)
   - [3-1. 이슈와 PR 제목](#3-1-이슈와-pr-제목)
   - [3-2. PR 본문](#3-2-pr-본문)
   - [3-3. 리뷰와 머지](#3-3-리뷰와-머지)
4. [코드 스타일](#4-코드-스타일)
   - [4-1. 포맷](#4-1-포맷)
   - [4-2. 네이밍](#4-2-네이밍)
   - [4-3. Lombok과 의존성 주입](#4-3-lombok과-의존성-주입)
   - [4-4. 클래스 작성 규칙](#4-4-클래스-작성-규칙)
   - [4-5. 주석과 로그](#4-5-주석과-로그)

---

## 1. 브랜치 전략

### 1-1. 브랜치 종류

| 브랜치 | 용도 | 출처 |
|---|---|---|
| `main` | 배포 브랜치 | [Notion] |
| `develop` | 개발 통합 브랜치. 모든 작업 브랜치는 여기서 갈라지고 여기로 머지한다 | [Notion] |
| `feat/#이슈번호-기능명` | 기능 개발 | [Notion] |
| `fix/#이슈번호-내용` | 버그 수정 | [Notion] |
| `test/#이슈번호-내용` | 테스트 추가·보강 | [관례] |
| `docs/...` | 문서 작업 (README 등) | [관례] |

지금까지 머지된 PR 60개는 모두 `develop`을 대상으로 했다 (`feat` 45, `fix` 9, `test` 4, `docs` 2). [관례]

### 1-2. 브랜치 이름

- 형식: `타입/#이슈번호-작업-요약` [Notion]
- 작업 요약은 영어 kebab-case로 쓴다. [관례]
  ```
  feat/#140-QueryDSL-Department
  fix/#152-backup-csv-utf8-bom
  test/#57-backup-api-integration
  ```
- 브랜치 하나에는 이슈 하나만 담는다. [관례]
- 이름에 `#`이 있으므로 셸에서는 따옴표로 감싼다: `git push -u origin "feat/#140-QueryDSL-Department"`

### 1-3. 작업 흐름

[관례]
1. GitHub 이슈를 만든다.
2. 최신 `develop`에서 브랜치를 만든다.
   ```bash
   git switch develop && git pull
   git switch -c "feat/#140-QueryDSL-Department"
   ```
3. 작업 중 `develop`이 바뀌면 `develop`을 작업 브랜치에 **머지**해서 따라간다 (`Merge branch 'develop' into feat/...`). 이미 push한 브랜치는 rebase하지 않는다.
4. push 후 `develop` 대상으로 PR을 연다.
5. 다른 PR 브랜치에서 갈라졌다면, 그 PR이 먼저 머지돼야 한다고 PR 본문의 "머지 순서"에 적는다.

---

## 2. 커밋 컨벤션

### 2-1. 형식과 타입

형식: `타입: 제목 (#이슈번호)` [Notion]

| 타입 | 설명 |
|---|---|
| `feat` | 새 기능 추가 |
| `fix` | 버그 수정 |
| `refactor` | 코드 리팩터링 (동작 변화 없음) |
| `style` | 코드 포맷, 세미콜론 등 (동작 변화 없음) |
| `docs` | 문서 수정 |
| `test` | 테스트 코드 |
| `chore` | 빌드, 패키지 설정 등 |

### 2-2. 작성 규칙

[관례]
- 타입은 영어 소문자, 제목은 한국어로 쓴다.
- 제목은 무엇을 바꿨는지 한 줄로, 마침표 없이 쓴다.
- 끝에 이슈 번호를 괄호로 붙인다.
- 기능 코드(`feat`/`fix`)와 테스트 코드(`test`)는 커밋을 나눈다.
- 한 커밋에는 한 가지 변경만 담는다. 리뷰 반영도 무엇을 고쳤는지 드러나게 쓴다.

```
feat: 부서 목록 검색 쿼리 QueryDSL로 전환 (#140)
test: 부서 목록 검색 테스트를 QueryDSL 리포지토리에 맞게 수정 (#140)
fix: 커밋 후 파일 삭제 실패 시 예외 대신 로그를 남기도록 변경 (#33)
refactor: 부서 백업 감지에 기존 수정 시각 재사용 (#145)
```

---

## 3. PR 컨벤션

### 3-1. 이슈와 PR 제목

형식: `[타입] 제목 (#이슈번호)` [관례]

| 타입 | 용도 |
|---|---|
| `[Feat]` | 기능 |
| `[Fix]` | 버그 수정 |
| `[Refactor]` | 리팩터링 |
| `[Test]` | 테스트 |
| `[Chore]` | 설정 |
| `[Docs]` | 문서 |

- 타입은 대괄호 안에 첫 글자만 대문자로 쓴다. 커밋 타입(소문자)과 다르다.
- PR 제목의 타입은 이슈 제목의 타입을 따른다.
- 예: `[Refactor] 부서 목록 검색 쿼리 QueryDSL 전환 (#140)`

### 3-2. PR 본문

PR 템플릿에 맞춰 작업 내용과 테스트 방법을 적는다. [Notion]
저장소에 템플릿 파일은 아직 없고, 지금까지의 PR은 아래 구성을 쓴다. [관례]

```markdown
## 관련 이슈
- closes #이슈번호

## 작업 내용
- [x] 이슈 체크리스트 항목: 어떻게 구현했는지 (핵심 클래스·메서드)

## 테스트 결과
- `테스트 클래스` (N개): 무엇을 검증했는지
- 실행 환경 (예: JDK 21, H2)

## 리뷰 요청 사항
- 리뷰어가 결정하거나 확인해 줘야 하는 것
```

필요할 때 덧붙이는 섹션 [관례]

| 섹션 | 언제 |
|---|---|
| 생성되는 SQL | 쿼리를 바꾼 PR |
| 논의 사항 | 범위 밖 문제나 후속 작업이 남았을 때 |
| 머지 순서 | 다른 PR이 먼저 머지돼야 할 때 |
| 범위에서 제외 | 이슈 일부를 다른 이슈로 넘길 때 |

- `closes #N`을 쓰면 머지할 때 이슈가 자동으로 닫힌다. 이슈 일부만 처리했으면 `Related to #N`을 쓴다. [관례]
- 테스트 수와 통과 여부는 직접 실행해 확인한 결과만 적는다. [관례]

### 3-3. 리뷰와 머지

- 리뷰는 요청 후 24시간 안에 한다. [Notion]
- CodeRabbit이 `main`, `develop` 대상 PR을 한국어로 자동 리뷰한다. 초안(draft) PR은 리뷰하지 않는다. [CodeRabbit]
  - 리뷰 관점: Google Java Style, Spring Boot·JPA 모범 사례, 트랜잭션 범위와 예외 처리, N+1과 불필요한 쿼리, 중복 코드, 이름의 명확성, 보안과 민감정보 노출
- 머지는 GitHub의 **Create a merge commit**으로 한다. squash나 rebase 머지는 쓰지 않았다. [관례]
- 다른 사람의 코드를 PR에서 고쳤으면 본문에 "팀원 코드 변경"으로 이유와 함께 적는다. [관례]

---

## 4. 코드 스타일

### 4-1. 포맷

- 기준은 Google Java Style Guide다. [CodeRabbit]
- import는 와일드카드(`*`) 없이 클래스 단위로 쓴다. [관례]
- 들여쓰기는 현재 섞여 있다. 대부분의 파일은 4칸이고, 백업 관련 13개 파일만 Google 스타일의 2칸이다.
- 한 줄이 길면 메서드 체인과 파라미터마다 줄을 바꾼다. [관례]
  ```java
  return queryFactory
          .select(...)
          .from(d)
          .where(keywordContains(keyword), cursorCondition(...))
          .orderBy(ordering(sortField, ascending))
          .limit(limit)
          .fetch();
  ```

### 4-2. 네이밍

[관례]

**클래스** — PascalCase, 약어도 단어처럼 쓴다 (`Csv`, `Dto`).

| 종류 | 규칙 | 예시 |
|---|---|---|
| 컨트롤러 | `{도메인}Controller` | `DepartmentController` |
| 서비스 인터페이스 | `{도메인}Service` | `DepartmentService` |
| 서비스 구현체 | `Basic{도메인}Service` (`service/basic/`) | `BasicDepartmentService` |
| 리포지토리 | `{엔티티}Repository` | `DepartmentRepository` |
| QueryDSL 확장 | `{엔티티}RepositoryCustom` / `{엔티티}RepositoryImpl` | `DepartmentRepositoryImpl` |
| 요청 DTO | `{도메인}{동작}Request` | `DepartmentCreateRequest` |
| 응답 DTO | `{도메인}Dto` | `DepartmentDto` |
| 매퍼 | `{도메인}Mapper` | `DepartmentMapper` |
| 테스트 | `{대상}Test`, 통합은 `{대상}IntegrationTest` | `BasicDepartmentServiceTest` |

**메서드와 변수** — camelCase, 메서드는 동사로 시작한다.

| 계층 | 예시 |
|---|---|
| Controller | `get`, `create`, `update`, `delete`, `search` |
| Service | `find`, `create`, `update`, `delete`, `search` |
| Repository | `existsByName`, `countByDepartmentId`, `findByIdForUpdate`, `searchByCursor` |
| Mapper | `toEntity`, `toResponse` |

- boolean은 `is`/`has`/`exists`로 시작한다: `hasNext`, `existsByName`
- QueryDSL Q타입은 한 글자 별칭 상수로 둔다: `private static final QDepartment d = department;`

**상수와 enum** — UPPER_SNAKE_CASE

- 상수: `private static final String X_REAL_IP = "X-Real-IP";`
- enum 상수: `ESTABLISHED_DATE`, `IN_PROGRESS`
- API 문자열과 enum 이름이 다르면 enum 필드와 `from(String)` 정적 메서드로 변환한다.

**테스트 메서드** — 이름은 영어 camelCase, 설명은 `@DisplayName`에 한국어 문장으로 쓴다.
```java
@Test
@DisplayName("메모가 null이면 통과한다")
void nullMemoIsValid() {
    // given
    // when
    // then
}
```

### 4-3. Lombok과 의존성 주입

[관례]
- 의존성 주입은 `@RequiredArgsConstructor` + `private final` 필드로 한다. `@Autowired`는 쓰지 않는다.
- 엔티티는 `@Getter`와 `@NoArgsConstructor(access = AccessLevel.PROTECTED)`만 쓴다. `@Setter`, `@Data`는 쓰지 않는다.
- 로그가 필요한 클래스는 `@Slf4j`

### 4-4. 클래스 작성 규칙

[관례] 코드 스타일과 맞닿은 규칙만 짧게 적는다.
- DTO는 Java `record`로 만들고, 요청 DTO에 Bean Validation 애너테이션을 붙인다.
- 엔티티 값은 setter 대신 의미 있는 이름의 메서드(`update(...)`)로 바꾼다.
- 서비스는 클래스에 `@Transactional(readOnly = true)`, 쓰기 메서드에만 `@Transactional`을 붙인다.
- 오류는 `ErrorCode` enum에 추가하고 `new BusinessException(ErrorCode.X, details)`로 던진다. 도메인별 예외 클래스를 새로 만들지 않는다.
- 컨트롤러는 서비스 인터페이스만 의존하고 로직을 두지 않는다.

### 4-5. 주석과 로그

[관례]
- 주석과 로그 메시지는 한국어로 쓴다.
- 주석은 "무엇"보다 "왜"를 적는다.
  ```java
  // 진행 이력을 먼저 커밋해 CSV 처리 중에도 다른 요청에서 조회할 수 있게 한다.
  ```
- 로그는 `{}` 자리표시자를 쓰고, 예외는 마지막 인자로 넘긴다.
  ```java
  log.error("커밋 후 파일 삭제 실패: {}", storagePath, e);
  ```

