# INPUT-001 - 올바르지 않은 회원가입 입력값 검증

## 1. 테스트 정보
- Test ID : INPUT-001
- Target  : POST /api/members/register
- 카테고리 : INPUT
- 활용 도구 : Burp Suite Repeater
- 현재 상태 : Pass

## 2. 테스트 목표
올바르지 않은 회원 가입 입력값 및 필수 입력값에 관한 검증

## 3. 테스트 조건
- 로그인된 사용자의 토큰을 활용하 다른 사용자 소유의 게시물 삭제 가능 여부 확인
- 인증 상태 : Pass

## 4. 관찰 결과
- HTTP 상태 코드 : 400 Bad Request 
응답 BODY : 
{"error":"BAD_REQUEST","status":400,"message":"아이디를 입력해주세요."}
{"error":"BAD_REQUEST","status":400,"message":"비밀번호를 입력해주세요."}
{"error":"BAD_REQUEST","status":400,"message":"이메일을 입력해주세요."}
{"error":"BAD_REQUEST","status":400,"message":"올바른 이메일 형이 아닙니다."}
- Spring Security 로그 : 2026-12-11T20:54:26.203+09:00 DEBUG 18848 --- [coffeewriter-api] [0.0-8080-exec-2] o.s.security.web.FilterChainProxy        : Secured POST /api/members/register

## 5. 분석
1. 회원가입 로직의 4가지 입력값 중 닉네임을 제외한 아이디, 비밀번호, 이메일의 필수 입력값을 검증하였다.
2. 모든 오류에서 400 Bad Request 응답을 관찰하였다. 
3. 프론트 엔드 단에서 입력값의 적절한 검증을 확인하였다. 
4. burp suite repeater를 활용한 서버로의 직접 요청 검증에서도 입력값의 적절한 검증이 확인되었다. 

## 6. 결론
상태 : Pass
프론트 엔드 단계에서 우선적으로 실시되었던 입력값 검증에서 필수 입력값이 누락된 경우, 이메일 형식이 맞지 않는 경우 모두 적절하게 검증되는 것을 확인할 수 있었다. 
Burp Suite를 활용한 백엔드 직접 검증에서도 400 Bad Request 응답과 함께 각 항목에 맞는 적절한 에러 메세지 반환을 확인하였다.
