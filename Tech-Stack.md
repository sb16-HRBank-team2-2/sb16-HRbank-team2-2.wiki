# hr-bank 기술 스택과 선정 이유

hr-bank에서 사용한 기술과, 각 기술을 고른 이유를 정리한 문서다. 버전은 `build.gradle`과 `application.yml` 기준이며(2026-12-11 `develop`), 설계 결정의 자세한 배경은 [ADR 문서](ADR)에 있다.

## 목차

1. [한눈에 보기](#1-한눈에-보기)
2. [언어와 프레임워크](#2-언어와-프레임워크)
   - [2-1. Java 21](#2-1-java-21)
   - [2-2. Spring Boot 4.2.0 / Spring MVC](#2-2-spring-boot-420--spring-mvc)
   - [2-3. Spring Validation](#2-3-spring-validation)
   - [2-4. Spring Scheduler](#2-4-spring-scheduler)
3. [데이터 접근](#3-데이터-접근)
   - [3-1. PostgreSQL](#3-1-postgresql)
   - [3-2. Spring Data JPA / Hibernate](#3-2-spring-data-jpa--hibernate)
   - [3-3. QueryDSL 7.7 (OpenFeign)](#3-3-querydsl-77-openfeign)
4. [생산성 도구](#4-생산성-도구)
   - [4-1. MapStruct 1.6.3](#4-1-mapstruct-163)
   - [4-2. Lombok](#4-2-lombok)
   - [4-3. Gradle Wrapper](#4-3-gradle-wrapper)
5. [테스트](#5-테스트)
6. [배포: Railway](#6-배포-railway)
   - [6-1. 선정 이유](#6-1-선정-이유)
   - [6-2. 애플리케이션에 반영한 점](#6-2-애플리케이션에-반영한-점)
7. [협업 도구](#7-협업-도구)

---

## 1. 한눈에 보기

![HR Bank 기술 스택](tech-stack.png)


| 분류 | 기술 | 버전 |
|---|---|---|
| 언어 | Java | 21 |
| 프레임워크 | Spring Boot (Spring MVC, Validation, Scheduler) | 4.2.0 |
| 데이터베이스 | PostgreSQL (운영), H2 (테스트) | |
| ORM · 쿼리 | Spring Data JPA, Hibernate, QueryDSL (OpenFeign) | QueryDSL 7.7 |
| 객체 변환 | MapStruct | 1.6.3 |
| 코드 생성 | Lombok | |
| 빌드 | Gradle Wrapper | |
| 테스트 | JUnit 5, AssertJ, Mockito, MockMvc | |
| 배포 | Railway | |
| 프론트엔드 | 코드잇 제공 정적 프론트 (`src/main/resources/static`) | |
| 협업 | Git, GitHub, CodeRabbit, Notion, Discord | |

---

## 2. 언어와 프레임워크

### 2-1. Java 21

- 현재 LTS 버전이라 오래 지원받을 수 있다.
- DTO를 `record`로 간결하게 만들고, 정렬 기준·커서 타입 분기를 `switch` 표현식으로 처리한다.
  ```java
  return switch (field) {
      case NAME -> cursor;
      case ESTABLISHED_DATE -> LocalDate.parse(cursor);
  };
  ```
- Gradle toolchain으로 버전을 고정해 팀원마다 JDK가 달라도 같은 버전으로 빌드한다.

### 2-2. Spring Boot 4.2.0 / Spring MVC

- REST API, 트랜잭션, 의존성 주입, 설정 관리를 한 번에 갖춘 표준 백엔드 프레임워크다.
- 자동 설정 덕분에 DB 연결, 멀티파트 업로드(최대 5MB), 정적 프론트 서빙을 설정 몇 줄로 해결한다.
- 제공된 정적 프론트를 같은 서버에서 서빙해 프론트와 API를 한 번에 배포한다.
- `application.yml`의 값을 `${DB_URL:...}`처럼 환경변수로 덮어쓸 수 있어, 로컬과 배포 환경을 코드 수정 없이 바꾼다.

### 2-3. Spring Validation

- 요청 DTO에 `@NotBlank`, `@Size`, `@Min/@Max`를 붙여 검증을 선언적으로 처리한다.
- 공백만 있는 값 같은 프로젝트 고유 규칙은 커스텀 애너테이션 `@NullOrNotBlank`로 확장한다.
- 검증 실패는 전역 예외 핸들러에서 공통 `ErrorResponse`(400)로 바뀐다.

### 2-4. Spring Scheduler

- 1시간마다 자동 백업을 실행하는 데 쓴다 (`@EnableScheduling`, `@Scheduled(cron = ...)`).
- 작업이 하나뿐이라 Spring Batch나 외부 스케줄러 없이 Spring 기본 기능으로 충분하다.
- 주기를 `HRBANK_BACKUP_CRON` 환경변수로 바꿀 수 있다. → [ADR-009](ADR#adr-009-자동-백업-스케줄링-방식-48-49)

---

## 3. 데이터 접근

### 3-1. PostgreSQL

- 운영 DB다. 스키마는 `src/main/resources/hrbank.sql`로 관리하고, 애플리케이션은 시작할 때 엔티티와 스키마가 맞는지만 검증한다 (`ddl-auto: validate`).
- 오픈소스 관계형 DB로, 트랜잭션·외래 키·유니크 제약을 믿고 쓸 수 있다. 부서 이름, 이메일 중복은 DB 유니크 제약으로 한 번 더 막는다.
- 행 잠금(`SELECT ... FOR UPDATE`)을 지원해 직원 동시 수정과 백업 상태 전환을 비관적 잠금으로 보호한다.
- 시퀀스를 지원해 사원번호 순번을 겹치지 않게 발급한다 (`nextval('employee_number_seq')`).

### 3-2. Spring Data JPA / Hibernate

- 엔티티 중심으로 CRUD를 작성하고, 단순 조회는 메서드 이름만으로 쿼리를 만든다 (`existsByNameAndIdNot`).
- `@CreatedDate`, `@LastModifiedDate`로 생성·수정 시각을 자동 기록한다.
- 변경 감지 덕분에 엔티티 메서드(`update(...)`)만 호출하면 수정이 반영된다.
- `open-in-view: false`로 트랜잭션 밖에서 지연 로딩이 일어나지 않게 막았다.

### 3-3. QueryDSL 7.7 (OpenFeign)

- 검색어·기간·상태 같은 선택 조건과 실행 시점에 정해지는 정렬을 하나의 쿼리로 조합한다.
- 부서 검색에서 정렬 조합마다 복제돼 있던 JPQL 쿼리 5개를 하나로 합쳤다 (PR #150).
- Q타입으로 필드를 참조해 오타가 컴파일 시점에 드러난다.
- 원래 QueryDSL 프로젝트는 업데이트가 멈춰 있어, Jakarta Persistence와 최신 Hibernate를 지원하며 계속 관리되는 **OpenFeign 포크**를 사용한다.
- → [ADR-001](ADR#adr-001-목록-조회-동적-쿼리-구현-방식-66-140), [ADR-002](ADR#adr-002-querydsl-custom-repository-패턴-66-140)

---

## 4. 생산성 도구

### 4-1. MapStruct 1.6.3

- 엔티티와 DTO 사이 변환 코드를 컴파일 시점에 생성한다. 리플렉션을 쓰지 않아 실행 속도에 부담이 없다.
- 필드가 바뀌어 매핑이 빠지면 빌드 경고로 드러난다.
- Lombok과 함께 쓰기 위해 `lombok-mapstruct-binding`을 추가했다.
- → [ADR-006](ADR#adr-006-엔티티와-dto-변환-방식)

### 4-2. Lombok

- 생성자, getter, 로거 같은 반복 코드를 줄인다.
- `@RequiredArgsConstructor`로 생성자 주입을, `@NoArgsConstructor(access = PROTECTED)`로 JPA용 기본 생성자를 만든다. `@Setter`, `@Data`는 쓰지 않는다.

### 4-3. Gradle Wrapper

- `./gradlew`만 있으면 Gradle을 따로 설치하지 않아도 모든 팀원과 배포 환경이 같은 버전으로 빌드한다.
- QueryDSL Q타입, MapStruct 구현체, Lombok 코드가 모두 Gradle 애너테이션 프로세서로 생성된다.

---

## 5. 테스트

| 기술 | 용도 | 선정 이유 |
|---|---|---|
| JUnit 5 | 테스트 실행 | Spring Boot 기본 테스트 플랫폼. `@DisplayName`으로 한국어 테스트 설명을 붙인다 |
| AssertJ | 검증 | 읽기 쉬운 체이닝 검증 (`assertThat(...).isEqualTo(...)`) |
| Mockito | 서비스 단위 테스트 | 리포지토리를 목 객체로 바꿔 업무 규칙만 빠르게 검증한다 |
| H2 | 리포지토리·통합 테스트 | 별도 DB 설치 없이 `@DataJpaTest`로 QueryDSL 쿼리를 실제로 실행한다 |
| MockMvc (standalone) | 컨트롤러 테스트 | 전체 Spring 컨텍스트 없이 요청·응답과 상태 코드를 검증한다 |

H2와 PostgreSQL은 문법과 정렬 규칙이 조금 다르므로, 네이티브 쿼리(시퀀스)는 테스트에서 따로 준비하고 중요한 동작은 PostgreSQL에서 한 번 더 확인한다.

---

## 6. 배포: Railway

[Railway](https://railway.com)는 GitHub 저장소를 연결하면 코드를 빌드해 배포해 주는 클라우드 플랫폼이다.

### 6-1. 선정 이유

- **GitHub 연동 배포**: 저장소를 연결하면 push할 때마다 빌드와 배포가 자동으로 이어진다. 별도의 CI/CD 파이프라인을 만들지 않아도 된다.
- **설정 없는 빌드**: Railway의 빌더(Railpack/Nixpacks)가 Gradle 프로젝트를 감지해 별도 Dockerfile 없이 빌드한다.
- **관리형 PostgreSQL**: 같은 프로젝트 안에 PostgreSQL 서비스를 추가하고, 접속 정보를 참조 변수로 애플리케이션에 연결할 수 있다.
- **환경변수 관리**: `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `HRBANK_STORAGE_ROOT`, `HRBANK_BACKUP_CRON`을 대시보드에서 설정한다. 코드와 저장소에 비밀번호를 남기지 않는다.
- **볼륨**: 서비스에 볼륨을 붙이면 재배포해도 데이터가 남는다. 프로필 이미지와 백업 CSV를 로컬 디스크에 저장하는 이 프로젝트에 필요하다.
- **낮은 진입 장벽**: 서버 설정 없이 웹 대시보드에서 배포 상태와 로그를 바로 확인할 수 있어, 짧은 프로젝트 기간에 배포 부담을 줄인다.

### 6-2. 애플리케이션에 반영한 점

- **요청자 IP 추출**: Railway의 엣지 프록시는 클라이언트가 보낸 `X-Real-IP`를 실제 값으로 덮어쓴다. 그래서 `ClientIpExtractor`는 `X-Real-IP` → `X-Forwarded-For` → `remoteAddr` 순서로 IP를 읽고, 이 값을 직원 변경 이력에 기록한다 (PR #131).
- **환경변수 기본값**: 모든 배포 설정에 `${환경변수:기본값}` 형태를 써서, 로컬에서는 기본값으로, Railway에서는 환경변수로 실행된다.
- **파일 저장 경로**: 파일은 `HRBANK_STORAGE_ROOT` 아래에 저장된다. Railway에서는 이 경로를 볼륨 마운트 경로로 맞춰야 재배포 후에도 파일이 남는다.

---

## 7. 협업 도구

| 도구 | 용도 | 선정 이유 |
|---|---|---|
| Git / GitHub | 버전 관리, 이슈, PR | 이슈 번호로 브랜치·커밋·PR을 연결해 작업을 추적한다 |
| CodeRabbit | PR 자동 리뷰 | 사람 리뷰 전에 N+1, 트랜잭션, 예외 처리, 보안 문제를 한국어로 먼저 짚어 준다 |
| Notion | 회의록, 컨벤션, 일정 | 스크럼 회의록 템플릿과 팀 규칙을 한곳에 모은다 |
| Discord | 실시간 소통 | 스크럼과 빠른 질의응답 |
