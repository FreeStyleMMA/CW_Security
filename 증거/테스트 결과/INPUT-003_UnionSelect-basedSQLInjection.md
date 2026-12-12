# INPUT-003 - UNION SELECT based SQLInjection 검증

## 1. 테스트 정보
- Test ID : INPUT-003
- Target  : GET /api/beans
- 카테고리 : INPUT
- 활용 도구 : Burp Suite Repeater
- 현재 상태 : Pass

## 2. 테스트 목표
원두 검색 창에 UNION SELECT based SQL Injection 검증을 통해 입력값의 적절한 처리 여부 확인.

## 3. 테스트 조건
- 원두 검색 입력값으로 SQL Injection 구문을 넣어 입력값의 처리 로직 확인.
- 인증 상태 : Pass

## 4. 관찰 결과
- HTTP 상태 코드 : 200 OK
응답 BODY : [], 빈 배열
- Spring Security 로그 :
2026-12-11T21:38:58.194+09:00 TRACE 18848 --- [coffeewriter-api] [.0-8080-exec-10]
org.hibernate.orm.jdbc.bind : binding parameter (1:VARCHAR) <- [%test' UNION SELECT NULL --%]
2026-12-11T21:38:58.194+09:00 TRACE 18848 --- [coffeewriter-api] [.0-8080-exec-10] 
org.hibernate.orm.jdbc.bind : binding parameter (2:VARCHAR) <- [%test' UNION SELECT NULL --%]

## 5. 분석
1. ' UNION SELECT NULL-- 등 UNION SELECT 기반의 SqlInjection 구문을 원두 검색의 입력값으로 전송하였다.
2. 모든 점검 결과 SQL 구문 전체가 바인딩 되어 전달되는 것을 확인하였다. 
3. UNION SELECT 기반의 SqlInjection 구문도 이전과 마찬가지로 적절한 바인딩 로직을 통해 방어되고 있는 것을 확인하였다. 

## 6. 결론
상태 : Pass
UNION SELECT 기반 SqlInjection 구문이 적절히 바인딩 되어 처리되는 것을 확인할 수 있었다. 
SQL 조회 구문은 바인딩 처리되어 SQL Injection의 위험이 확인되지 않았다. 