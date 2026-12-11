# Backup API Guide

직원 데이터를 CSV로 백업하고, 백업 이력을 검색하거나 결과 파일을 다운로드하는 API입니다.

## API 목록

| Method | Path | 설명 |
| --- | --- | --- |
| POST | `/api/backups` | 수동 백업 실행 |
| GET | `/api/backups` | 백업 이력 검색, 정렬, 커서 페이지네이션 |
| GET | `/api/backups/latest` | 지정한 상태의 최신 백업 조회 |
| GET | `/api/files/{id}/download` | 백업 CSV 또는 실패 로그 다운로드 |

아래 예시는 로컬 서버 `http://localhost:8080`을 사용합니다.

## 1. 수동 백업 실행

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

## 2. 백업 이력 조회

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

### 다음 페이지 요청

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

## 3. 최신 백업 조회

```bash
# 가장 최근에 시작한 완료 백업
curl -sS 'http://localhost:8080/api/backups/latest'

# 실패 이력 중 가장 최근에 시작한 백업
curl -sS 'http://localhost:8080/api/backups/latest?status=FAILED'
```

`status`를 생략하면 `COMPLETED`를 조회합니다. 시작 시각이 같으면 ID가 큰 이력을 반환합니다. 해당 이력이 없으면 HTTP 200과 JSON `null`을 반환합니다.

## 4. 백업 파일 다운로드

다운로드 경로의 ID에는 **백업 이력의 `fileId`**를 넣습니다. 아래 예시의 `17`을 실제 응답 값으로 바꿉니다.

```bash
curl -fSLo employees-backup.csv 'http://localhost:8080/api/files/17/download'
```

실패 이력에 로그 파일이 연결돼 있다면 같은 경로로 다운로드하고 저장 파일명을 `backup-error.log`처럼 지정합니다.

## 오류 응답

| HTTP | 예시 |
| --- | --- |
| 400 | 날짜 범위가 역전됨, 잘못된 상태·정렬값·커서, 페이지 크기 범위 초과 |
| 404 | 다운로드할 파일을 찾을 수 없음 |
| 409 | 수동 백업 요청 시 다른 백업이 진행 중 |
| 500 | 백업 실행 중 오류 발생. 목록에서 실패 이력과 로그 연결 여부 확인 |

## 수동 확인 순서

1. 테스트 직원 정보를 등록하거나 수정한 뒤 `POST /api/backups`를 호출합니다.
2. HTTP 200, `COMPLETED`, `fileId`를 확인하고 CSV를 내려받아 테스트 직원의 정보가 들어갔는지 확인합니다.
3. 직원·부서 정보를 변경하지 않고 다시 호출해 `SKIPPED`를 확인합니다.
4. `GET /api/backups/latest`에서 마지막 완료 백업이 반환되는지 확인합니다.
5. `GET /api/backups?size=1`에서 다음 페이지가 있으면 커서와 ID를 전달하고, 첫 페이지 이력이 중복되지 않는지 확인합니다.
