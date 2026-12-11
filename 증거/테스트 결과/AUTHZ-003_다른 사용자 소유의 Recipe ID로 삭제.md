# AUTHZ-003 - 다른 사용자 소유의 Recipe 자원 삭제

## 1. 테스트 정보
- Test ID : AUTHZ-003
- Target  : DELETE /api/recipe/{id}
- 카테고리 : Authentication
- 활용 도구 : Burp Suite Repeater
- 현재 상태 : Pass

## 2. 테스트 목표
다른 사용자 소유의 게시물 삭제 여부 확인

## 3. 테스트 조건
- 로그인된 사용자의 토큰을 활용하 다른 사용자 소유의 게시물 삭제 가능 여부 확인
- 인증 상태 : Pass

## 4. 관찰 결과
- HTTP 상태 코드 : 404 Not Found
- 응답 BODY : {"status":404,"error":"NOT_FOUND","message":"게시물을 삭제할 수 없습니다!","timestamp":"2026-12-11T16:34:53.2156727"}
- Spring Security 로그 : 2026-12-11T16:34:53.206+09:00 DEBUG 18968 --- [coffeewriter-api] [.0-8080-exec-10] o.s.security.web.FilterChainProxy        : Secured DELETE /api/recipe/7

## 5. 분석
1. testuser2의 JWT를 이용한 삭제 요청이 Spring Security Filter Chain을 통과한 것을 확인하였다.
2. 삭제 요청 처리 과정에서 HTTP 404 Not Found 응답이 반환되었다.
3. 타 사용자 소유의 Recipe 자원에 대한 삭제 요청이 거부된 것으로 판단하였다.

## 6. 결론
상태 : Pass
testuser2의 인증 토큰을 이용한 testuser1 소유 Recipe 자원의 삭제 요청에 대해 HTTP 404 Not Found 응답이 반환되었다.

현재 확인된 응답 기준으로 타 사용자 자원에 대한 삭제 요청이 거부된 것을 확인하였다. 
실제 데이터 삭제 여부는 DB 상태를 확인해 검증하였다.
