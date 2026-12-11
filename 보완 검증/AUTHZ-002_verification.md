# [AUTHZ-002] 예외처리 중 500 서버 에러 발생
## 1. 개요

| Item | 설명 |
|---|---|
| Finding ID | AUTHZ-002 |
| 카테고리 | 인증 |
| 위험도 |  Low  |
| 상태 | Resolved  |
| 발견일 | 2026-12-11 |


## 2. 검증 목적

개선된 코드에서 예외 처리 시 404 Not Found를 반환하는지 확인한다. 

## 3. 적용된 변경 사항

| 변경 적용 사항 | 상태 |
|---|---|
| 에러 처리 ResourceNotFound 및 404 에러 반환 | 적용 완료 |

## 4. 검증 환경 

| 목록 | 환경 |
|---|---|
| 백엔드 | SpringBoot|
| 프론트엔드 | React |
| DB | Mysql |
| 테스트 도구 | Burp Suite |
| 테스트 계정 | testuser2 |

## 5. 검증 시나리오 

| Test ID | 테스트 시나리오 | 예상 결과 |
|---|---|---|
| TC-AUTHZ-002-001 | 비소유자인 testuser2의 testuser1 소유 자원 접근 시도 | 404 Not Found 응답 반환 |


## 6. 검증 결과

### 6.1 Test Case TC-AUTHZ-002-001

**테스트 목적**

비소유자의 타 사용자 자원의 접근 시도시 올바른 인증 처리가 이루어지는지 확인한다. 

**Request**

```http
[Request]
```
GET /api/recipe/7 HTTP/1.1

Host: 192.168.171.1:8080

User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:153.0) Gecko/20100101 Firefox/153.0

Accept: application/json, text/plain, */*

Accept-Language: en-US,en;q=0.9

Accept-Encoding: gzip, deflate, br

Origin: http://192.168.171.1:5173

Connection: keep-alive

Referer: http://192.168.171.1:5173/

Cookie: accessToken=eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxOCIsInRlc3R1c2VyMiI6MTc5Njk2NTU1NTc4Niwicm9sZSI6IlJPTEVfVVNFUiIsImlhdCI6MTc5Njk2NTU1NSwiZXhwIjoxNzk2OTY5MTU1fQ.R03bpjV8T-dh7sO3rnHsQKENNke-EgITK9hJIowpZuFgIU86A3fZQ0fmF1w1Zjh_u111xITQl97f3IG5KCPgYQ

**예상 결과**

404 Not Found 응답 반환 

**실제 결과**

HTTP/1.1 404 

Vary: Origin

Vary: Access-Control-Request-Method

Vary: Access-Control-Request-Headers

Access-Control-Allow-Origin: http://192.168.171.1:5173

Access-Control-Allow-Credentials: true

X-Content-Type-Options: nosniff

X-XSS-Protection: 0

Cache-Control: no-cache, no-store, max-age=0, must-revalidate

Pragma: no-cache

Expires: 0

X-Frame-Options: DENY

Content-Type: application/json;charset=UTF-8

Date: Fri, 11 Dec 2026 05:40:15 GMT

Keep-Alive: timeout=60

Connection: keep-alive

Content-Length: 133



{"status":404,"error":"NOT_FOUND","message":"해당 레시피를 찾을 수 없습니다.","timestamp":"2026-12-11T14:40:15.8724669"}



**결론:** PASS

---

## 7. Before & After 비교

| 목록 | Before | After |
|---|---|---|
| HTTP Status | 500 | 404 |
| Exception | IllegalArgumentException | ResourceNotFoundException |
| 보안 동작 | 접근은 차단되었지만 내부 서버 에러 발생 | 올바른 접근 제한 |
| 정보 노출 | 없음 | 없음 |

## 8. 보안 검증

| 검증 목록 | 결과 | 
|---|---|---|
| 접근 제한 | PASS | 
| 데이터 노출 | PASS  | 
| 에러 정보 노출| PASS | 
| 정상 기능 동작 | PASS | 

## 9. 추가 이슈

없음

## 10. 최종 결론

최종 재 테스트 결과 404 처리를 확인하였으며 올바른 예외처리를 확인하였다. 

## 11. 증거



