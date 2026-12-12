# AUTH-001 - 만료된 쿠키의 API  접근

## 1. 테스트 정보
- Test ID : AUTH-002
- Target  : GET /api/recipe/getMyRecipies
- 카테고리 : Authentication
- 활용 도구 : Burp Suite Repeater
- 현재 상태 : Pass

## 2. 테스트 목표
만료된 토큰이 Spring Security 필터 체인을 통과해 인증이 필요한 recipe API에 접근이 가능한지 여부를 확인.

## 3. 테스트 조건
- JWT Cookie: 만료(expire 60초로 수정 후 테스트)
- 인증 상태 : Pass

## 4. 관찰 결과
- HTTP 상태 코드 : 403 Forbidden
- 응답 BODY : {"timestamp":"2026-12-10T02:27:46.831+00:00","status":403,"error":"Forbidden","path":"/api/recipe/getMyRecipes"}
- Spring Security 로그 : 2026-12-10T11:27:46.821+09:00 DEBUG 412 --- [coffeewriter-api] [0.0-8080-exec-2] o.s.s.w.a.Http403ForbiddenEntryPoint     : Pre-authenticated entry point called. Rejecting access

## 5. 분석
토큰 만료 후 테스트 결과 요청이 Spring Security Filter chain 단계를 통과하지 못하고 403 Forbidden 상태 코드를 반환

## 6. 결론
상태 : Pass
만료된 토큰이 설계된 보안 과정에 의해 성공적으로 차단되는 것을 확인하였다. 
