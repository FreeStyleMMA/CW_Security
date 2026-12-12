# INPUT-002 - SQLInjection 검증

## 1. 테스트 정보
- Test ID : INPUT-002
- Target  : GET /api/beans
- 카테고리 : INPUT
- 활용 도구 : Burp Suite Repeater
- 현재 상태 : Pass

## 2. 테스트 목표
원두 검색 창에 SQL Injection 검증을 통해 입력값의 적절한 처리 여부 확인.

## 3. 테스트 조건
- 원두 검색 입력값으로 SQL Injection 구문을 넣어 입력값의 처리 로직 확인.
- 인증 상태 : Pass

## 4. 관찰 결과
- HTTP 상태 코드 : 200 OK
응답 BODY : [], 빈 배열
- Spring Security 로그 :
2026-12-11T21:20:24.768+09:00 TRACE 18848 --- [coffeewriter-api] [0.0-8080-exec-8] 
org.hibernate.orm.jdbc.bind : binding parameter (1:VARCHAR) <- [%'%]
2026-12-11T21:20:24.768+09:00 TRACE 18848 --- [coffeewriter-api] [0.0-8080-exec-8] 
org.hibernate.orm.jdbc.bind: binding parameter (2:VARCHAR) <- [%'%]

## 5. 분석
1. 작은따옴표('), ' OR '1'='1 , ' OR 1=1 # 등 SqlInjection 구문을 원두 검색의 입력값으로 전송하였다.
2. 모든 점검 결과 SQL 구문 전체가 바인딩 되어 전달되는 것을 확인하였다. 
3. 기본적인 형태의 SqlInjection 구문은 적절한 바인딩 로직을 통해 방어되고 있는 것을 확인하였다. 

## 6. 결론
상태 : Pass
SqlInjection 구문이 적절히 바인딩 되어 처리되는 것을 확인할 수 있었다. 
모든 접근 권한이 허용되는 페이지이기 때문에 %같은 와일드카드 구문은 허용하는 것으로 확인하였다. 
추후 Union Selection구문 등 다양한 방식의 SqlInjection 테스트를 진행하여 추가적인 안정성 확인을 진행 할 계획이다. 