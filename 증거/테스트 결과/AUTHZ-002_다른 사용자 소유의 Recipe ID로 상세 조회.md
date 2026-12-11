# AUTHZ-002 - 다른 사용자 소유의 Recipe 자원 상세 조회

## 1. 테스트 정보
- Test ID : AUTHZ-002
- Target  : GET /api/recipe/{id}
- 카테고리 : Authentication
- 활용 도구 : Burp Suite Repeater
- 현재 상태 : Pass

## 2. 테스트 목표
다른 사용자 소유의 게시물 접근 여부 확인

## 3. 테스트 조건
- 로그인된 사용자의 토큰을 활용하 다른 사용자 소유의 게시물 접근 가능 여부 확인
- 인증 상태 : Pass

## 4. 관찰 결과
- HTTP 상태 코드 : 500 Internal Server Error
- 응답 BODY : {"timestamp":"2026-12-10T03:09:33.183+00:00","status":500,"error":"Internal Server Error","path":"/api/recipe/7"}
- Spring Security 로그 : 2026-12-10T11:27:46.821+09:00 DEBUG 412 --- [coffeewriter-api] [0.0-8080-exec-2] o.s.s.w.a.Http403ForbiddenEntryPoint     : Pre-authenticated entry point called. Rejecting access

## 5. 분석
다른 소유자의 recipe 자원 요청 시 인증 이 실패하고 접근이 거부되는 것을 확인하였다.
하지만 올바른 처리가 되지 않고 500 Internal Server Error를 반환하는 것 또한 확인되었다. 

## 6. 결론
상태 : Fail
접근 처리 거부 확인으로 자원의 소유권 검사 로직은 이루어지고 있다고 추측할 수 있다. 
하지만 500 에러 응답을 확인하여 예외처리 등 소스코드를 검토하여 401, 403, 404 등 의도된 방향으로 서버의 로직이 동작하는지 점검할 필요가 있다. 