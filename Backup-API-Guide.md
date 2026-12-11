# 백업 API 코드 정리

HR Bank 백업 API를 요청이 지나가는 순서대로 실제 코드를 보며 설명하고, 코드 리뷰 의견을 덧붙인 문서다. `develop` 브랜치(`20ffbc1`) 기준이며, 링크도 해당 커밋을 가리킨다. 코드는 필요한 선언과 메서드를 발췌했다.

## 목차

1. [전체 구조와 요청 흐름](#1-전체-구조와-요청-흐름)
   - [1-1. 계층 구조](#1-1-계층-구조)
   - [1-2. 엔드포인트 목록](#1-2-엔드포인트-목록)
2. [Controller: 요청을 받는 입구](#2-controller-요청을-받는-입구)
   - [2-1. 의존성 주입](#2-1-의존성-주입)
   - [2-2. createBackup](#2-2-createbackup)
   - [2-3. searchBackups](#2-3-searchbackups)
   - [2-4. getLatestBackup](#2-4-getlatestbackup)
3. [Service: 규칙을 지키는 곳](#3-service-규칙을-지키는-곳)
   - [3-1. runBackup](#3-1-runbackup)
   - [3-2. isBackupRequired와 skipIfNotRequired](#3-2-isbackuprequired와-skipifnotrequired)
   - [3-3. executeBackup과 createInProgress](#3-3-executebackup과-createinprogress)
   - [3-4. writeEmployeeCsv와 saveEmployeeCsv](#3-4-writeemployeecsv와-saveemployeecsv)
   - [3-5. findPendingChanges와 completeBackup](#3-5-findpendingchanges와-completebackup)
   - [3-6. recordFailure와 failBackup](#3-6-recordfailure와-failbackup)
   - [3-7. search와 findLatest](#3-7-search와-findlatest)
   - [3-8. runScheduledBackUp](#3-8-runscheduledbackup)
4. [Repository: 두 겹으로 된 저장소](#4-repository-두-겹으로-된-저장소)
   - [4-1. JPA 저장소와 쿼리 메서드](#4-1-jpa-저장소와-쿼리-메서드)
   - [4-2. Custom 저장소가 연결되는 방식](#4-2-custom-저장소가-연결되는-방식)
   - [4-3. searchByCursor](#4-3-searchbycursor)
   - [4-4. 검색 조건](#4-4-검색-조건)
   - [4-5. 정렬](#4-5-정렬)
   - [4-6. 커서 조건](#4-6-커서-조건)
   - [4-7. 전체 건수](#4-7-전체-건수)
5. [Entity: 테이블 모양과 수정 규칙](#5-entity-테이블-모양과-수정-규칙)
6. [DTO: 요청과 응답의 형태](#6-dto-요청과-응답의-형태)
7. [DTO 변환: Backup에서 BackupDto로](#7-dto-변환-backup에서-backupdto로)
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

### 1-2. 엔드포인트 목록

| 메서드 | 경로 | 서비스 | 하는 일 | 성공 응답 |
| --- | --- | --- | --- | --- |
| POST | `/api/backups` | `runBackup` | 수동 백업 또는 생략 이력 저장 | 200 |
| GET | `/api/backups` | `search` | 검색, 정렬, 커서 페이지네이션 | 200 |
| GET | `/api/backups/latest` | `findLatest` | 상태별 최신 이력 한 건 조회 | 200 |
| GET | `/api/files/{id}/download` | 공통 파일 서비스 | CSV 또는 실패 로그 다운로드 | 200 |

## 2. Controller: 요청을 받는 입구

[BackupController.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/controller/BackupController.java)

### 2-1. 의존성 주입

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/backups")
public class BackupController {

  private final BackupService backupService;
  private final BackupQueryService backupQueryService;
```

Lombok이 두 final 필드의 생성자를 만들고 Spring이 실행·조회 구현체를 주입한다.

### 2-2. createBackup

```java
@PostMapping
public ResponseEntity<BackupDto> createBackup(HttpServletRequest request) {
  BackupDto result = backupService.runBackup(ClientIpExtractor.extract(request));

  // 서비스에서 실패 이력을 기록한 뒤 반환하므로 HTTP 오류 변환은 여기서 한다.
  if (result.status() == BackupStatus.FAILED) {
    throw new BusinessException(ErrorCode.BACKUP_FAILED);
  }
  return ResponseEntity.ok(result);
}
```

수동 백업에는 요청 본문이 없다. 공통 IP 추출기로 작업자를 정하고, 서비스에서 실패 이력을 남긴 뒤 반환한 상태를 HTTP 500으로 변환한다. 완료와 생략은 200이다.

### 2-3. searchBackups

```java
@GetMapping
public ResponseEntity<CursorPageResponse<BackupDto>> searchBackups(
    @ModelAttribute BackupSearchRequest request) {
  return ResponseEntity.ok(backupQueryService.search(request));
}
```

`@ModelAttribute`로 쿼리 파라미터를 하나의 요청 record에 묶는다.

### 2-4. getLatestBackup

```java
@GetMapping(value = "/latest", produces = "application/json")
public ResponseEntity<Object> getLatestBackup(@RequestParam(required = false) String status) {
  // 이력이 없으면 프론트가 마지막 백업 시간을 비워 둘 수 있도록 JSON null을 반환한다.
  return ResponseEntity.ok(
      backupQueryService.findLatest(status).<Object>map(backup -> backup).orElse(NullNode.getInstance()));
}
```

조건에 맞는 이력이 없으면 `NullNode`로 JSON `null`을 반환한다. 프론트가 마지막 백업 시간을 비워 둘 수 있다.

## 3. Service: 규칙을 지키는 곳

[BasicBackupService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupService.java)

### 3-1. runBackup

```java
@Override
@Transactional(propagation = Propagation.NOT_SUPPORTED)
public BackupDto runBackup(String worker) {
  if (!backupPermit.tryAcquire()) {
    throw new BusinessException(ErrorCode.BACKUP_ALREADY_IN_PROGRESS);
  }
  try {
    return executeBackup(worker);
  } finally {
    // 최종 이력 처리까지 실행권을 유지하고, 예외가 발생해도 반환한다.
    backupPermit.release();
  }
}
```

수동과 자동은 실행권 하나를 공유한다. `tryAcquire`가 실패하면 대기시키지 않고 즉시 중복 실행으로 처리한다. 전체 실행의 트랜잭션을 중단하고 각 단계에서 커밋하도록 `NOT_SUPPORTED`를 사용한다.

### 3-2. isBackupRequired와 skipIfNotRequired

```java
@Override
public boolean isBackupRequired() {
  // 직원과 소속 부서 모두 아직 백업에 반영하지 않은 변경이 있는지 확인한다.
  if (changeLogRepository.existsByBackupProcessedFalse()
      || employeeRepository.existsByDepartment_BackupRevisionIsNotNull()) {
    return true;
  }
  return backupRepository
      .findFirstByStatusOrderByStartedAtDescIdDesc(BackupStatus.COMPLETED)
      .map(backup -> !isReadable(backup.getStoredFile()))
      .orElse(true);
}
```

```java
private boolean isReadable(StoredFile file) {
  if (file == null) {
    return false;
  }
  // 메타데이터가 남아도 실제 CSV를 열 수 있는지는 저장소에서 확인한다.
  try {
    return fileStorage.isReadable(file.getStoragePath(), file.getSize());
  } catch (IOException | IllegalArgumentException exception) {
    return false;
  }
}
```

```java
@Override
public Optional<Long> skipIfNotRequired(String worker, Instant startedAt) {
  // 변경이 있으면 호출부가 진행 이력 등록과 CSV 생성을 계속한다.
  if (backupRequirementService.isBackupRequired()) {
    return Optional.empty();
  }

  // 변경이 없으면 판단을 마친 시각을 기록하고 생략 이력의 ID를 반환한다.
  Long backupId = backupHistoryService.createSkipped(worker, startedAt, Instant.now());
  return Optional.of(backupId);
}
```

직원 변경 이력이나 소속 직원이 있는 부서의 대기 변경을 우선 확인한다. 대기 변경이 없으면 최신 완료 CSV를 실제로 열 수 있는지 확인한다. 첫 백업이거나 CSV가 유실·절단된 경우에는 백업한다. 생략할 때도 종료 시각을 기록한다.

[BasicBackupRequirementService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupRequirementService.java) · [BasicBackupSkipService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupSkipService.java)

### 3-3. executeBackup과 createInProgress

```java
private BackupDto executeBackup(String worker) {
  Instant startedAt = Instant.now();
  var skippedId = backupSkipService.skipIfNotRequired(worker, startedAt);
  if (skippedId.isPresent()) {
    return readSkippedHistory(skippedId.get());
  }

  // 진행 이력을 먼저 커밋해 CSV 처리 중에도 다른 요청에서 조회할 수 있게 한다.
  Long backupId = backupHistoryService.createInProgress(worker, startedAt);
  Long csvFileId = null;
  try {
    var pendingChanges = backupHistoryService.findPendingChanges();
    csvFileId = backupCsvStorageService.saveEmployeeCsv("backup-" + backupId + ".csv");
    return backupHistoryService.completeBackup(
        backupId, csvFileId, Instant.now(), pendingChanges);
  } catch (IOException | RuntimeException failure) {
    Instant endedAt = Instant.now();
    if (csvFileId != null) {
      deleteUnlinkedCsv(csvFileId, failure);
    }
    return backupFailureService.recordFailure(backupId, endedAt, failure);
  }
}
```

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public Long createInProgress(String worker, Instant startedAt) {
    Backup backup = Backup.createInProgress(worker, startedAt);
    return backupRepository.save(backup).getId();
}
```

진행 이력을 별도 트랜잭션으로 먼저 커밋한다. 파일이 아직 준비되지 않아도 다른 조회 요청에서 진행 상태를 볼 수 있다. 이 ID는 성공·실패 처리에 재사용한다.

### 3-4. writeEmployeeCsv와 saveEmployeeCsv

```java
@Override
public void writeEmployeeCsv(OutputStream output) throws IOException {
  // 시스템 기본 인코딩과 상관없이 한글을 UTF-8 바이트로 기록한다.
  BufferedWriter writer =
      new BufferedWriter(new OutputStreamWriter(output, StandardCharsets.UTF_8));

  // 직원이 없어도 CSV 헤더는 한 번 기록한다.
  csvWriter.writeRow(writer, HEADERS);

  PageRequest batch = PageRequest.of(0, BATCH_SIZE);
  long lastId = 0L;
  List<EmployeeCsvRow> rows = employeeRepository.findCsvRowsAfter(lastId, batch);

  // 직원을 최대 500명씩 읽고, 출력한 마지막 ID를 다음 조회의 기준으로 삼는다.
  while (!rows.isEmpty()) {
    for (EmployeeCsvRow row : rows) {
      csvWriter.writeRow(
          writer,
          Arrays.asList(
              row.getEmployeeNumber(),
              row.getName(),
              row.getEmail(),
              row.getDepartmentName(),
              row.getPosition(),
              Objects.toString(row.getHireDate(), ""),
              row.getStatus() == null ? "" : row.getStatus().name()));
    }
    lastId = rows.getLast().getId();
    rows = employeeRepository.findCsvRowsAfter(lastId, batch);
  }

  // 버퍼에 남은 내용을 내보낸다. 출력 닫기는 호출부에 맡긴다.
  writer.flush();
}
```

```java
@Override
public Long saveEmployeeCsv(String fileName) throws IOException {
  // 전체 CSV를 메모리에 담지 않고, 출력이 끝난 파일에서 실제 바이트 크기를 구한다.
  Path temporaryCsv = Files.createTempFile("hrbank-backup-", ".csv");
  try {
    try (OutputStream output = Files.newOutputStream(temporaryCsv)) {
      // Excel이 백업 CSV를 바로 열 때 UTF-8로 인식하도록 파일 시작에 표시를 기록한다.
      output.write(UTF_8_BOM);
      employeeCsvExportService.writeEmployeeCsv(output);
    }

    long size = Files.size(temporaryCsv);
    try (InputStream input = Files.newInputStream(temporaryCsv)) {
      return storedFileService.save(
          fileName, "text/csv", size, StoredFile.Purpose.BACKUP_CSV, input);
    }
  } finally {
    // 정리 실패는 로그에 남겨 저장 결과나 원래 발생한 예외를 가리지 않도록 한다.
    try {
      Files.deleteIfExists(temporaryCsv);
    } catch (IOException exception) {
      log.warn("백업용 임시 CSV를 삭제하지 못했습니다: {}", temporaryCsv, exception);
    }
  }
}
```

직원을 ID 기준으로 500건씩 읽고 출력 스트림에 순서대로 쓴다. 동시에 메모리에 올리는 직원 수를 제한한다. 공통 파일 서비스에 전달하기 전 임시 파일을 만들어 크기를 계산하고 `finally`에서 임시 파일을 정리한다.

[BasicEmployeeCsvExportService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicEmployeeCsvExportService.java) · [BasicBackupCsvStorageService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupCsvStorageService.java)

### 3-5. findPendingChanges와 completeBackup

```java
@Override
@Transactional(readOnly = true)
public PendingBackupChanges findPendingChanges() {
    return new PendingBackupChanges(
        changeLogRepository.findPendingBackupIds(),
        departmentRepository.findPendingBackupRevisions());
}
```

```java
@Override
@Transactional
public BackupDto completeBackup(
        Long backupId, Long fileId, Instant endedAt, PendingBackupChanges changes) {
    Backup backup =
            backupRepository
                    .findByIdForUpdate(backupId)
                    .orElseThrow(() -> new BusinessException(ErrorCode.BACKUP_NOT_FOUND));

    StoredFile csvFile =
            storedFileRepository
                    .findById(fileId)
                    .orElseThrow(() -> new BusinessException(ErrorCode.FILE_NOT_FOUND));

    backup.complete(csvFile, endedAt);

    // CSV를 읽기 전에 확인한 직원 이력과 부서 버전만 함께 완료 처리한다.
    var employeeChangeIds = changes.employeeChangeIds();
    for (int start = 0; start < employeeChangeIds.size(); start += CHANGE_UPDATE_BATCH_SIZE) {
        int end = Math.min(start + CHANGE_UPDATE_BATCH_SIZE, employeeChangeIds.size());
        changeLogRepository.markBackupProcessed(employeeChangeIds.subList(start, end));
    }
    var departmentRevisions = changes.departmentRevisions();
    for (int start = 0; start < departmentRevisions.size(); start += CHANGE_UPDATE_BATCH_SIZE) {
        int end = Math.min(start + CHANGE_UPDATE_BATCH_SIZE, departmentRevisions.size());
        departmentRepository.markBackupProcessed(departmentRevisions.subList(start, end));
    }

    // 트랜잭션이 끝날 때 JPA가 조회한 백업의 변경을 저장한다.
    return new BackupDto(
            backup.getId(),
            backup.getWorker(),
            backup.getStartedAt(),
            backup.getEndedAt(),
            backup.getStatus(),
            csvFile.getId());
}
```

CSV 작성 전에 대기 변경 ID와 부서 리비전을 읽는다. 완료할 때 이력 행을 잠그고, 파일 연결과 미리 읽은 변경의 완료 처리를 같은 트랜잭션으로 저장한다. 부서 리비전은 현재 값이 읽어 둔 값과 같을 때만 비운다. 따라서 그사이 늦게 커밋된 새 리비전은 다음 백업에서 다시 읽힌다.

[BasicBackupHistoryService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupHistoryService.java)

### 3-6. recordFailure와 failBackup

```java
@Override
@Transactional(propagation = Propagation.NOT_SUPPORTED)
public BackupDto recordFailure(Long backupId, Instant endedAt, Exception cause) {
    log.error("직원 백업 실패. backupId={}", backupId, cause);

    Long logFileId = saveFailureLog(backupId, endedAt, cause);
    try {
        return backupHistoryService.failBackup(backupId, logFileId, endedAt);
    } catch (BackupFailureTransitionException rejection) {
        // 상태 전이가 거부된 경우에만 이번에 생성한 로그를 삭제한다.
        if (logFileId != null) {
            deleteUnlinkedLog(logFileId, rejection);
        }
        throw rejection;
    }
}
```

```java
@Override
@Transactional(propagation = Propagation.REQUIRES_NEW)
public BackupDto failBackup(Long backupId, Long fileId, Instant endedAt) {
    Backup backup =
            backupRepository
                    .findByIdForUpdate(backupId)
                    .orElseThrow(() -> new BusinessException(ErrorCode.BACKUP_NOT_FOUND));

    // 로그 저장에 성공한 경우에만 파일 메타데이터를 조회해 연결한다.
    StoredFile logFile = null;
    if (fileId != null) {
        logFile =
                storedFileRepository
                        .findById(fileId)
                        .orElseThrow(() -> new BusinessException(ErrorCode.FILE_NOT_FOUND));
    }

    backup.fail(logFile, endedAt);

    return new BackupDto(
            backup.getId(),
            backup.getWorker(),
            backup.getStartedAt(),
            backup.getEndedAt(),
            backup.getStatus(),
            fileId);
}
```

실행 서비스가 미연결 CSV 삭제를 시도한 뒤 실패 처리를 맡긴다. 로그 파일이 없어도 별도 트랜잭션에 `FAILED`와 종료 시각을 남길 수 있다. 이미 종료된 이력에 대한 전이가 거부되면 새로 저장한 미연결 로그의 삭제를 시도한다.

[BasicBackupFailureService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupFailureService.java)

### 3-7. search와 findLatest

```java
@Override
@Transactional(readOnly = true)
public CursorPageResponse<BackupDto> search(BackupSearchRequest request) {
    validateSearchOptions(request);
    CursorPageResponse<Backup> page =
            backupRepository.searchByCursor(
                    request.worker(),
                    request.startedAtFrom(),
                    request.startedAtTo(),
                    parseStatus(request.status()),
                    parseSortField(request.sortField()),
                    parseSortDirection(request.sortDirection()),
                    request.cursor(),
                    request.idAfter(),
                    request.size());

    return new CursorPageResponse<>(
            page.content().stream().map(this::toDto).toList(),
            page.nextCursor(),
            page.nextIdAfter(),
            page.size(),
            page.totalElements(),
            page.hasNext());
}
```

```java
@Override
@Transactional(readOnly = true)
public Optional<BackupDto> findLatest(String status) {
    BackupStatus requestedStatus = status == null ? BackupStatus.COMPLETED : parseStatus(status);
    return backupRepository.findFirstByStatusOrderByStartedAtDescIdDesc(requestedStatus)
            .map(this::toDto);
}
```

목록은 날짜와 크기를 검증하고 정렬과 상태를 변환한 뒤 저장소에 넘긴다. 최신 조회는 상태 생략 시 `COMPLETED`를 선택하고 시작 시각과 ID 내림차순으로 첫 행을 가져온다.

[BasicBackupQueryService.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/service/basic/BasicBackupQueryService.java)

### 3-8. runScheduledBackUp

```java
@Scheduled(cron = "${hrbank.backup.cron:0 0 * * * *}")
public void runScheduledBackUp() {
    try {
        backupService.runBackup(SYSTEM_WORKER);
    } catch (BusinessException exception) {
        // 중복 실행일 때만 이번 회차를 끝낸다.
        if (exception.getErrorCode() != ErrorCode.BACKUP_ALREADY_IN_PROGRESS) {
            throw exception;
        }
        log.info("이미 실행 중인 백업이 있어 이번 자동 백업 회차를 건너뜁니다.");
    }
}
```

기본값은 매시 정각이고 작업자는 `system`이다. 스케줄러는 중복 실행 예외를 만나면 해당 회차를 끝낸다. 주기는 `HRBANK_BACKUP_CRON`으로 바꿀 수 있다.

## 4. Repository: 두 겹으로 된 저장소

[BackupRepository.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/repository/BackupRepository.java) · [BackupRepositoryImpl.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/repository/BackupRepositoryImpl.java)

### 4-1. JPA 저장소와 쿼리 메서드

```java
public interface BackupRepository extends JpaRepository<Backup, Long>, BackupRepositoryCustom {

  // 같은 상태의 이력 중 시작 시각이 가장 최근인 한 건을 조회한다.
  // 시작 시각이 같으면 더 큰 ID를 우선해 조회 결과를 일정하게 유지한다.
  Optional<Backup> findFirstByStatusOrderByStartedAtDescIdDesc(BackupStatus status);

  // 상태 확인부터 결과 저장까지 같은 백업 행을 잠가 완료 요청이 서로 덮어쓰지 않게 한다.
  @Lock(LockModeType.PESSIMISTIC_WRITE)
  @Query("select backup from Backup backup where backup.id = :id")
  Optional<Backup> findByIdForUpdate(@Param("id") Long id);

}
```

Spring Data는 이름을 해석해 최신 백업 조회 쿼리를 만든다. 완료와 실패는 같은 행을 잠금 조회해 상태 검사와 갱신을 순서대로 처리한다.

### 4-2. Custom 저장소가 연결되는 방식

```java
public BackupRepositoryImpl(EntityManager entityManager) {
  this.queryFactory = new JPAQueryFactory(entityManager);
}
```

`BackupRepository`가 `BackupRepositoryCustom`을 상속하고 Spring Data가 `BackupRepositoryImpl`을 연결한다. QueryDSL의 `QBackup`은 빌드 시 엔티티에서 생성된다.

### 4-3. searchByCursor

```java
@Override
public CursorPageResponse<Backup> searchByCursor(
    String worker,
    Instant startedAtFrom,
    Instant startedAtTo,
    BackupStatus status,
    SortField sortField,
    SortDirection sortDirection,
    String cursor,
    Long idAfter,
    int size) {
  if (size < 1) {
    throw new BusinessException(ErrorCode.INVALID_INPUT_VALUE, "size는 1 이상이어야 합니다.");
  }

  Predicate[] filters = searchConditions(worker, startedAtFrom, startedAtTo, status);
  BooleanExpression after = cursorCondition(sortField, sortDirection, cursor, idAfter);

  // 한 건을 더 조회하면 다음 페이지가 있는지 확인할 수 있다.
  List<Backup> rows =
      queryFactory
          .selectFrom(backup)
          .where(filters)
          .where(after)
          .orderBy(orderSpecifiers(sortField, sortDirection))
          .limit(size + 1L)
          .fetch();

  boolean hasNext = rows.size() > size;
  List<Backup> content = hasNext ? List.copyOf(rows.subList(0, size)) : rows;
  Backup last = hasNext ? content.getLast() : null;

  // 전체 건수는 검색 조건으로만 계산해 페이지를 넘겨도 같은 기준을 유지한다.
  Long count = queryFactory.select(backup.count()).from(backup).where(filters).fetchOne();

  return new CursorPageResponse<>(
      content,
      last == null ? null : cursorValue(sortField, last),
      last == null ? null : last.getId(),
      content.size(),
      count == null ? 0L : count,
      hasNext);
}
```

요청보다 한 건 더 가져와 다음 페이지 존재 여부를 확인한다. 10건 요청에 11건이 조회되면 앞의 10건을 반환하고 마지막 행의 정렬값과 ID를 다음 요청에 전달한다. 응답의 `size`는 실제 반환 건수다.

### 4-4. 검색 조건

```java
private Predicate[] searchConditions(
    String worker, Instant startedAtFrom, Instant startedAtTo, BackupStatus status) {
  return new Predicate[] {
    StringUtils.hasText(worker) ? backup.worker.contains(worker.trim()) : null,
    startedAtFrom != null ? backup.startedAt.goe(startedAtFrom) : null,
    startedAtTo != null ? backup.startedAt.loe(startedAtTo) : null,
    status != null ? backup.status.eq(status) : null
  };
}
```

작업자는 부분 일치, 상태는 완전 일치, 날짜는 양쪽 경계를 포함한다. QueryDSL은 선택 조건을 AND로 묶는다. 종료일을 자정으로 보내면 자정 이후 이력은 범위에서 빠진다.

### 4-5. 정렬

```java
private OrderSpecifier<?>[] orderSpecifiers(SortField sortField, SortDirection sortDirection) {
  boolean ascending = sortDirection == SortDirection.ASC;

  OrderSpecifier<?> primary =
      switch (sortField) {
        case STARTED_AT -> ascending ? backup.startedAt.asc() : backup.startedAt.desc();
        case ENDED_AT -> (ascending ? backup.endedAt.asc() : backup.endedAt.desc()).nullsLast();
        case STATUS -> ascending ? backup.status.stringValue().asc() : backup.status.stringValue().desc();
      };

  return new OrderSpecifier<?>[] {primary, ascending ? backup.id.asc() : backup.id.desc()};
}
```

기본 정렬값이 같을 때 ID로 순서를 고정한다. 종료 시각이 NULL인 행은 오름차순과 내림차순 모두 끝에 둔다.

### 4-6. 커서 조건

```java
private BooleanExpression cursorCondition(
    SortField sortField, SortDirection sortDirection, String cursor, Long idAfter) {
  if (idAfter == null) {
    if (cursor != null) {
      throw new BusinessException(ErrorCode.INVALID_CURSOR, "cursor에는 idAfter가 필요합니다.");
    }
    return null;
  }
  if (idAfter <= 0) {
    throw new BusinessException(ErrorCode.INVALID_CURSOR, "idAfter는 1 이상이어야 합니다.");
  }

  if (cursor == null) {
    Backup previous = queryFactory.selectFrom(backup).where(backup.id.eq(idAfter)).fetchOne();
    if (previous == null) {
      throw new BusinessException(ErrorCode.INVALID_CURSOR, "idAfter에 해당하는 이력이 없습니다.");
    }
    cursor = cursorValue(sortField, previous);
  }

  boolean ascending = sortDirection == SortDirection.ASC;
  BooleanExpression nextId = ascending ? backup.id.gt(idAfter) : backup.id.lt(idAfter);

  return switch (sortField) {
    case STARTED_AT -> afterValue(backup.startedAt, parseInstant(cursor), nextId, ascending);
    case ENDED_AT -> {
      // null이 마지막이므로 일반 시각 구간 뒤에 null 구간을 포함한다.
      // 이미 null 구간에 들어왔다면 같은 구간에서 ID로만 다음 행을 찾는다.
      if (NULL_ENDED_AT_CURSOR.equals(cursor)) {
        yield backup.endedAt.isNull().and(nextId);
      }
      yield afterValue(backup.endedAt, parseInstant(cursor), nextId, ascending)
          .or(backup.endedAt.isNull());
    }
    case STATUS -> afterValue(backup.status.stringValue(), parseStatus(cursor), nextId, ascending);
  };
}
```

```java
private <T extends Comparable<?>> BooleanExpression afterValue(
    ComparableExpression<T> path, T value, BooleanExpression nextId, boolean ascending) {
  BooleanExpression nextValue = ascending ? path.gt(value) : path.lt(value);
  return nextValue.or(path.eq(value).and(nextId));
}
```

시작 시각 내림차순에서는 `started_at < cursor OR (started_at = cursor AND id < idAfter)`에 해당한다. 종료 시각이 없는 구간은 문자열 `"null"`로 표현하고, 그 구간 안에서는 ID만 비교한다. `idAfter`만 오면 이력에서 정렬값을 복원한다. `cursor`만 오면 400이다.

### 4-7. 전체 건수

```java
Long count = queryFactory.select(backup.count()).from(backup).where(filters).fetchOne();
```

커서 조건 없이 필터로만 센다. 어느 페이지에서도 같은 검색 범위의 전체 건수를 제공한다.

## 5. Entity: 테이블 모양과 수정 규칙

[Backup.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/entity/Backup.java)

```java
public static Backup createInProgress(String worker, Instant startedAt) {
  return new Backup(worker, startedAt, null, BackupStatus.IN_PROGRESS);
}
```

```java
public static Backup createSkipped(String worker, Instant startedAt, Instant endedAt) {
  return new Backup(
      worker, startedAt, Objects.requireNonNull(endedAt, "endedAt"), BackupStatus.SKIPPED);
}
```

```java
public void complete(StoredFile csvFile, Instant endedAt) {
  if (status != BackupStatus.IN_PROGRESS) {
    throw new IllegalStateException("진행 중인 백업만 완료할 수 있습니다.");
  }

  Objects.requireNonNull(csvFile, "csvFile");
  Objects.requireNonNull(endedAt, "endedAt");
  if (csvFile.getPurpose() != StoredFile.Purpose.BACKUP_CSV) {
    throw new IllegalArgumentException("백업 결과 파일은 CSV여야 합니다.");
  }

  this.storedFile = csvFile;
  this.endedAt = endedAt;
  this.status = BackupStatus.COMPLETED;
}
```

```java
public void fail(StoredFile logFile, Instant endedAt) {
  if (status != BackupStatus.IN_PROGRESS) {
    throw new BackupFailureTransitionException();
  }

  Objects.requireNonNull(endedAt, "endedAt");
  if (logFile != null && logFile.getPurpose() != StoredFile.Purpose.BACKUP_LOG) {
    throw new IllegalArgumentException("백업 실패 결과 파일은 로그여야 합니다.");
  }

  this.storedFile = logFile;
  this.endedAt = endedAt;
  this.status = BackupStatus.FAILED;
}
```

상태 enum은 문자열로 저장하고, 시각은 `Instant`로 표현한다. `file_id`는 선택적인 일대일 참조다. 완료에는 `BACKUP_CSV`를 요구하고 실패에는 `BACKUP_LOG` 또는 빈 참조를 허용한다. 진행 중인 이력만 완료 또는 실패로 전환할 수 있다.

## 6. DTO: 요청과 응답의 형태

```java
public record BackupSearchRequest(
        String worker,
        String status,
        @DateTimeFormat(iso = ISO.DATE_TIME) Instant startedAtFrom,
        @DateTimeFormat(iso = ISO.DATE_TIME) Instant startedAtTo,
        Long idAfter,
        String cursor,
        Integer size,
        String sortField,
        String sortDirection) {

    // 파라미터를 생략하면 명세의 기본 페이지 크기와 정렬을 적용한다.
    public BackupSearchRequest {
        size = size == null ? 10 : size;
        sortField = sortField == null ? "startedAt" : sortField;
        sortDirection = sortDirection == null ? "DESC" : sortDirection;
    }
}
```

```java
public record BackupDto(
        Long id,
        String worker,
        Instant startedAt,
        Instant endedAt,
        BackupStatus status,
        Long fileId) {}
```

요청 record 기본값은 `size=10`, `sortField=startedAt`, `sortDirection=DESC`다. 서비스에서 크기 1~100과 날짜 범위를 검증한다. 목록 응답은 `CursorPageResponse`에 `content`, `nextCursor`, `nextIdAfter`, `size`, `totalElements`, `hasNext`를 담는다.

## 7. DTO 변환: Backup에서 BackupDto로

```java
private BackupDto toDto(Backup backup) {
    StoredFile file = backup.getStoredFile();
    return new BackupDto(
            backup.getId(),
            backup.getWorker(),
            backup.getStartedAt(),
            backup.getEndedAt(),
            backup.getStatus(),
            file == null ? null : file.getId());
}
```

목록과 최신 조회가 같은 변환 메서드를 쓴다. 조회 트랜잭션 안에서 파일 ID를 읽으며, 파일 연결이 비어 있으면 `fileId`도 `null`이다. 백업은 별도 MapStruct 매퍼 대신 생성자로 DTO를 만들고, 이력 서비스의 완료·실패 응답도 같은 DTO를 직접 생성한다. 다운로드 주소에는 백업의 `id`가 아니라 응답의 `fileId`를 넣는다.

## 8. 정렬 기준 enum

```java
private SortField parseSortField(String value) {
    return switch (value) {
        case "startedAt" -> SortField.STARTED_AT;
        case "endedAt" -> SortField.ENDED_AT;
        case "status" -> SortField.STATUS;
        default -> throw new BusinessException(ErrorCode.INVALID_SORT_FIELD);
    };
}
```

```java
private SortDirection parseSortDirection(String value) {
    try {
        return SortDirection.valueOf(value);
    } catch (IllegalArgumentException exception) {
        throw new BusinessException(ErrorCode.INVALID_INPUT_VALUE, "sortDirection은 ASC 또는 DESC여야 합니다.");
    }
}
```

서비스가 공개 파라미터를 허용된 enum 값으로 바꿔 저장소에 넘긴다. 방향은 `ASC`, `DESC`처럼 대문자로 요청한다.

## 9. 예외: 어디서 던지든 같은 모양으로 응답

| ErrorCode | 상태 | 발생 조건 |
| --- | --- | --- |
| `INVALID_DATE_RANGE` | 400 | 시작이 종료보다 늦음 |
| `INVALID_INPUT_VALUE` | 400 | 페이지 크기 또는 방향 오류 |
| `INVALID_CURSOR` | 400 | 잘못된 커서 또는 ID |
| `INVALID_SORT_FIELD` / `INVALID_BACKUP_STATUS` | 400 | 허용 목록에 없는 값 |
| `BACKUP_NOT_FOUND` / `FILE_NOT_FOUND` | 404 | 대상 백업 이력 또는 파일을 찾지 못함 |
| `BACKUP_ALREADY_IN_PROGRESS` | 409 | 수동 요청이 진행 중 백업과 겹침 |
| `BACKUP_FAILED` | 500 | 실패 이력 기록 후 컨트롤러에서 오류 반환 |

`GlobalExceptionHandler`가 오류 코드에 맞춰 HTTP 상태와 공통 오류 응답을 구성한다. 최신 백업 대상이 없으면 HTTP 200과 JSON `null`을 반환한다. [GlobalExceptionHandler.java](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/20ffbc10ad8c5fa79941bd6f5533ae8f4c3fc074/src/main/java/com/codeit/hrbank/exception/GlobalExceptionHandler.java)

## 10. 한 번에 따라가 보기

1. 테스트 직원 직함을 변경하고 `POST /api/backups`를 보낸다.
2. 서비스가 미처리 변경을 확인하고 진행 이력을 먼저 커밋한다.
3. CSV를 저장하고 같은 이력에 파일을 연결한다. 미리 읽은 변경을 처리 완료로 표시한다.
4. 응답의 `fileId`가 17이면 `GET /api/files/17/download`로 새 직함을 확인한다.
5. 변경 없이 재실행하면 최신 CSV가 정상일 때 `SKIPPED`를 받는다. `GET /api/backups/latest`는 기본적으로 직전 완료 이력을 찾는다.

`GET /api/backups?size=2&sortField=startedAt&sortDirection=DESC`는 세 건까지 읽는다. 세 건이면 두 번째 행의 시각과 ID를 다음 커서로 보낸다. 다음 요청에는 `nextCursor`, `nextIdAfter`를 `cursor`, `idAfter`로 옮긴다.

## 11. 코드 리뷰

### 11-1. 잘된 점

- 진행 이력 커밋, 행 잠금, 세마포어가 각각 조회 가시성, 같은 행의 상태 전이, 실행 중복을 담당한다.
- 직원 CSV는 500건 단위로 쓰고, 정렬값이 같은 백업 이력은 ID로 페이지를 이어 간다.
- 부서 리비전과 직원 변경 상태로 늦은 커밋을 추적한다.
- `BackupControllerValidationTest`, `BackupRepositoryCursorTest`, `BackupConcurrencyTest`, `BackupEmployeeFileIntegrationTest`에서 입력, 페이지 경계, 실행 중복, 파일 연동을 나누어 확인한다.

### 11-2. 개선 제안

- 앱이 중간에 종료되면 예외 처리 블록이 실행되지 않을 수 있다. 오래된 진행 이력과 미연결 파일의 점검·정리 기준을 정할 수 있다.
- 데이터가 커지면 매 페이지 COUNT와 CSV 생성 비용을 각각 측정한다.
- 현재 유실·절단 확인은 크기와 읽기 가능 여부를 사용한다. 같은 크기의 내용 변경까지 잡아야 하면 체크섬을 검토할 수 있다.

### 11-3. 팀에서 확인할 점

- 기존 PostgreSQL에는 새 앱이 뜨기 전에 `src/main/resources/db/157-backup-processed.sql`을 적용한다.
- 현재 전제는 백업을 실행하는 앱 한 인스턴스와 같은 영속 저장소다. 인스턴스를 늘리면 실행권 공유와 파일 접근을 함께 확인해야 한다.
- 프론트의 날짜 범위가 종료일 전체를 포함하도록 시각으로 변환하는 규칙을 합의한다.

### 11-4. 리뷰 요약

백업은 진행 이력을 먼저 저장하고 CSV 작성 뒤 결과를 같은 이력에 연결한다. 목록 조회는 정렬값과 ID로 페이지 경계를 만든다. 배포에서는 DB 마이그레이션과 영속 파일 저장소를 함께 확인한다.
