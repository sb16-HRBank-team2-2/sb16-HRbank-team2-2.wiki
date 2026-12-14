# 파일 관리 API 코드 정리

직원 프로필 사진과 백업 CSV는 생성 경로가 다르지만 같은 방식으로 내려받습니다. 직원 응답의 `profileImageId` 또는 백업 응답의 `fileId`를 `GET /api/files/{id}/download`에 전달합니다.

파일이 저장되는 과정과 프로필 교체 도중 오류가 났을 때 기존 사진을 보존하는 방법을 살펴봅니다. 기준 코드는 `develop` [b86611f](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/commit/b86611f74f8ce58a343f5e1e55f886a62b7a087f)입니다.

## 목차

1. [파일이 생성되는 경로](#1-파일이-생성되는-경로)
2. [저장 구조와 메타데이터](#2-저장-구조와-메타데이터)
3. [프로필 교체와 트랜잭션](#3-프로필-교체와-트랜잭션)
4. [백업 파일 저장](#4-백업-파일-저장)
5. [다운로드 요청과 응답](#5-다운로드-요청과-응답)
6. [예외 처리](#6-예외-처리)
7. [테스트와 코드 리뷰](#7-테스트와-코드-리뷰)

## 1. 파일이 생성되는 경로

`FileController`가 제공하는 HTTP API는 다운로드 한 가지입니다. 저장과 삭제는 직원·백업 서비스가 공통 파일 서비스를 호출해 처리합니다.

| 시작점 | 파일 처리 | 사용할 ID |
| --- | --- | --- |
| `POST /api/employees` | 직원 등록 시 선택한 프로필 이미지 저장 | `EmployeeDto.profileImageId` |
| `PATCH /api/employees/{id}` | 새 프로필이 있으면 교체 | 변경 후 `profileImageId` |
| `DELETE /api/employees/{id}` | 직원 삭제 시 연결된 프로필 정리 | 기존 프로필 ID를 내부에서 사용 |
| 수동·자동 백업 | CSV 생성 또는 실패 로그 저장 | `BackupDto.fileId` |
| `GET /api/files/{id}/download` | 메타데이터 조회 후 파일 내용 전송 | 파일 메타데이터의 `id` |

예를 들어 직원 ID가 7이고 `profileImageId`가 42이면 다운로드 경로는 `/api/files/42/download`입니다. 파일 ID가 `null`이면 다운로드할 파일이 연결되어 있지 않습니다.

직원 등록과 수정은 `multipart/form-data` 요청입니다. `employee` 파트에 직원 정보 JSON을 담고, `profile` 파트에 선택한 이미지 파일을 담습니다. 수정 시 `profile`을 생략하거나 빈 파일을 보내면 기존 사진이 유지됩니다.

## 2. 저장 구조와 메타데이터

| 구성 요소 | 역할 |
| --- | --- |
| [BasicStoredFileService](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/service/basic/BasicStoredFileService.java) | 저장 키 발급, 메타데이터 저장·조회·삭제, 트랜잭션 후속 처리 |
| [StoredFile](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/entity/StoredFile.java) | `file_metadata` 테이블에 파일 정보 기록 |
| [StoredFileRepository](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/repository/StoredFileRepository.java) | 파일 ID로 메타데이터 조회 및 관리 |
| [FileStorage](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/storage/FileStorage.java) | 쓰기·읽기·삭제·읽기 가능 여부 확인을 위한 인터페이스 |
| [LocalFileStorage](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/storage/local/LocalFileStorage.java) | `hrbank.storage.root-path` 아래에서 실제 파일 입출력 수행 |

### 파일명과 저장 키

| 필드 | 용도 |
| --- | --- |
| `id` | 직원·백업 응답과 다운로드 URL에서 사용하는 숫자 ID |
| `fileName` | 다운로드 시 제안할 이름. 예를 들어 `직원.csv` |
| `contentType`, `size` | 응답의 미디어 타입과 바이트 길이 |
| `storagePath` | 디스크에서 파일을 찾는 고유한 UUID 문자열 |
| `purpose` | `PROFILE_IMAGE`, `BACKUP_CSV`, `BACKUP_LOG` 중 하나 |
| `createdAt` | 메타데이터 생성 시각 |

사용자 두 명이 모두 `profile.png`를 등록해도 각각 다른 UUID가 발급됩니다. 로컬 저장소는 UUID 형식을 확인하고 `CREATE_NEW` 옵션으로 파일을 열어 기존 파일의 덮어쓰기를 방지합니다.

### 저장 순서

```java
String storagePath = UUID.randomUUID().toString();
fileStorage.put(storagePath, inputStream);
deleteFileOnRollback(storagePath);
StoredFile storedFile = new StoredFile(fileName, contentType, size, storagePath, purpose);
return storedFileRepository.save(storedFile).getId();
```

쓰는 도중 예외가 발생하면 `LocalFileStorage.put`이 미완성 파일을 삭제하려고 시도합니다. 쓰기가 끝난 뒤에는 서비스가 롤백 콜백을 등록합니다. 이후 DB 저장이 취소되는 경우까지 처리하기 위해서입니다.

## 3. 프로필 교체와 트랜잭션

DB가 롤백돼도 디스크에 기록한 파일은 남습니다. 반대로 디스크에서 삭제한 기존 사진은 DB가 이전 연결을 복구해도 저절로 돌아오지 않습니다. 그래서 새 파일과 기존 파일의 삭제 시점을 다르게 둡니다.

[BasicEmployeeService](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/service/basic/BasicEmployeeService.java)의 `replaceProfileIfPresent`는 새 파일을 저장한 다음 직원의 프로필 연결을 바꿉니다.

```java
StoredFile newProfile = saveProfile(profile);
if (newProfile == null) {
    return;
}
Long oldProfileId = employee.getStoredFile() != null ? employee.getStoredFile().getId() : null;
employee.changeProfile(newProfile);
deleteProfileIfPresent(oldProfileId);
```

기존 사진 A를 새 사진 B로 바꾸는 과정을 따라가 봅니다.

| 시점 | DB에서 일어나는 일 | 디스크에서 일어나는 일 |
| --- | --- | --- |
| 수정 전 | 직원이 A를 참조 | A 보관 |
| 수정 트랜잭션 진행 중 | B 메타데이터 저장, 직원 참조를 B로 변경, A 메타데이터 삭제 요청 | A와 B 모두 보관 |
| 커밋한 경우 | B 연결 확정 | `afterCommit`에서 A 삭제 시도 |
| 롤백한 경우 | A 연결 유지, B 저장 취소 | `afterCompletion`에서 `STATUS_ROLLED_BACK`을 확인한 후 B 삭제 시도 |

커밋과 롤백은 서로 다른 종료 결과입니다. 예를 들어 사진을 바꾼 뒤 직원 변경 이력을 기록하다가 트랜잭션이 롤백되면, 기존 사진 A가 계속 다운로드되어야 합니다. 직원 삭제 시에도 기존 파일은 DB 커밋 이후 정리합니다.

## 4. 백업 파일 저장

### 백업 성공 시 CSV

[BasicBackupCsvStorageService](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/service/basic/BasicBackupCsvStorageService.java)는 다음 순서로 CSV를 저장합니다.

1. 임시 CSV를 만들고 Excel에서 한글을 인식하도록 UTF-8 BOM을 먼저 기록합니다.
2. 직원 데이터를 출력 스트림에 쓴 뒤 스트림을 닫습니다.
3. `Files.size`로 BOM을 포함한 실제 바이트 수를 구합니다.
4. 임시 파일을 입력 스트림으로 열고 `text/csv`, `BACKUP_CSV`와 함께 공통 저장 서비스에 전달합니다.
5. 성공과 실패 모두 `finally`에서 임시 파일 삭제를 시도합니다.

전체 CSV를 메모리에 한꺼번에 올리지 않고 파일 길이를 확인할 수 있습니다. 저장하는 동안에는 임시 파일과 최종 파일이 동시에 존재할 수 있으므로 디스크 여유 공간이 필요합니다.

### 백업 실패 시 로그

[BasicBackupFailureService](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/service/basic/BasicBackupFailureService.java)는 실패 정보를 `backup-{백업 ID}-failure.log` 이름으로 저장합니다. 미디어 타입은 `text/plain`, 용도는 `BACKUP_LOG`입니다. 실패 이력에 로그가 연결되면 해당 이력의 `fileId`로 내려받을 수 있습니다.

## 5. 다운로드 요청과 응답

```http
GET /api/files/42/download
```

1. [FileController](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/controller/FileController.java)가 경로의 `id`를 서비스에 전달합니다.
2. `BasicStoredFileService.download`가 메타데이터에서 `storagePath`를 찾고 `fileStorage.get`으로 입력 스트림을 엽니다.
3. [FileDownloadDto](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/main/java/com/codeit/hrbank/dto/response/FileDownloadDto.java)에 파일명, 미디어 타입, 크기, 스트림을 담아 컨트롤러로 돌려줍니다.
4. 컨트롤러가 헤더를 구성하고 `InputStreamResource`를 응답 본문으로 반환합니다.

예를 들어 파일명이 `직원.csv`이고 크기가 1,024바이트라면 응답 헤더는 다음과 같습니다.

```http
HTTP/1.1 200 OK
Content-Type: text/csv
Content-Length: 1024
Content-Disposition: attachment; filename*=UTF-8''%EC%A7%81%EC%9B%90.csv
```

본문에는 파일 바이트가 전송됩니다. `filename*`에는 UTF-8로 인코딩한 이름을 넣습니다. 저장된 미디어 타입을 해석할 수 없거나 `image/*`처럼 구체적인 형식이 없으면 `application/octet-stream`을 사용합니다.

## 6. 예외 처리

| 상황 | 처리 결과 | 확인할 항목 |
| --- | --- | --- |
| DB에 파일 ID가 없음 | 404 · `FILE_NOT_FOUND` | 직원·백업 응답에 있는 파일 ID를 사용했는지 확인 |
| 메타데이터는 있으나 실제 파일이 없음 | 404 · `FILE_NOT_FOUND` | 저장 루트와 해당 UUID 파일 확인 |
| 다운로드 스트림을 열 때 그 밖의 I/O 오류 발생 | 500 · `FILE_DOWNLOAD_FAILED` | 파일 읽기 권한과 저장소 상태 확인 |
| 직원 프로필 저장 중 I/O 예외 발생 | 500 · `FILE_UPLOAD_FAILED` | 저장 경로, 쓰기 권한, 디스크 여유 공간 확인 |
| 커밋·롤백 후 파일 정리 중 I/O 예외 발생 | 서버 오류 로그에 기록 | 로그의 UUID와 DB 참조 상태 대조 |

같은 404라도 DB 행이 사라진 경우와 디스크 파일만 사라진 경우가 있습니다. 다운로드가 실패한다는 사실만으로 디스크의 파일까지 정리됐다고 판단할 수 없습니다.

## 7. 테스트와 코드 리뷰

| 저장소의 테스트 | 확인하는 동작 |
| --- | --- |
| [EmployeeProfileReplaceIntegrationTest](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/test/java/com/codeit/hrbank/service/EmployeeProfileReplaceIntegrationTest.java) | 교체 후 기존 파일 삭제, 빈 파일 전송 시 유지, 롤백 후 새 파일 정리, 변경 이력 |
| [BackupCsvStorageServiceTest](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/test/java/com/codeit/hrbank/service/BackupCsvStorageServiceTest.java) | BOM과 바이트 크기, CSV 생성 실패 시 저장 중단, 저장 오류 전달 |
| [BackupEmployeeFileIntegrationTest](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/test/java/com/codeit/hrbank/service/BackupEmployeeFileIntegrationTest.java) | 직원 변경 사항이 반영된 CSV 다운로드와 변경 없는 백업 건너뛰기 |
| [LocalFileStorageTest](https://github.com/sb16-HRBank-team2-2/sb16-HRbank-team2-2/blob/b86611f74f8ce58a343f5e1e55f886a62b7a087f/src/test/java/com/codeit/hrbank/storage/LocalFileStorageTest.java) | 첫 바이트를 읽을 수 있어도 기대 크기보다 짧은 파일은 검증 실패 |

**디스크까지 검사하는 이유**

프로필 교체 통합 테스트는 임시 저장 디렉터리에서 실제 파일 내용을 확인합니다. 커밋 후 B만 남는지, 롤백 후 A만 남는지 검사하면 DB와 디스크 상태를 함께 검증할 수 있습니다.

**정리 실패에 대한 개선 제안**

현재 삭제 콜백은 I/O 오류를 로그에 남깁니다. 삭제 실패가 반복되면 참조되지 않는 파일이 쌓일 수 있습니다. 후속 작업으로 실패한 UUID를 기록하고, 재시도 직전에 해당 키를 참조하는 메타데이터가 없는지 확인한 후 삭제하는 방식을 검토할 수 있습니다.

[직원 관리 가이드](Employee-API-Guide) · [백업 가이드](Backup-API-Guide) · [대시보드 가이드](Dashboard-API-Guide) · [Wiki 홈](Home)
