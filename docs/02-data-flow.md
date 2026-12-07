02. 데이터 흐름 분석

1. 소개

본 문서는 CoffeeWriter의 주요 구성 요소 간 데이터 흐름을 설명합니다.

사용자 요청, 인증 자격 증명, 그리고 애플리케이션 데이터가 시스템 내에서 어떻게 이동하는지 파악하는 것을 목표로 합니다.

 신뢰 경계와 잠재적인 보안 위험을 식별하기 위한 기반을 제공합니다.

2. 일반적 데이터 흐름


[User Browser]
      |
      | HTTP / HTTPS
      v
[React Frontend]
      |
      | API Request
      v
[Nginx Reverse Proxy]
      |
      | Forward Request
      v
[Spring Boot Backend]
      |
      +----> [Spring Security]
      |          |
      |          v
      |      [JWT Filter]
      |
      v
[Controller / Service]
      |
      | SQL Query
      v
[MySQL Database]


3. 인증 흐름

3.1 로그인 과정

사용자가 React 프론트엔드를 통해 로그인 자격 증명(credentials)을 제출.

프론트엔드는 백엔드로 인증 요청.

백엔드의 자격 증명을 검증 수행.

Spring Security가 인증을 수행.

인증이 성공하면 백엔드에서 JWT 생성.

HttpOnly 쿠키를 통해 프론트엔드로 JWT 전송.

브라우저에서 쿠키 저장.


3.2 인증된 요청

사용자가 애플리케이션의 특정 기능에 접근.

브라우저가 API 요청 전송.(쿠키 정책에 따라 쿠키 전송 여부 결정)

요청은 Nginx를 거쳐 Spring Boot로 전달.

JWT 필터가 토큰을 추출하고 검증.

인증된 주체(principal)가 Spring Security 컨텍스트에 설정.

인가(authorization) 규칙에 따라 요청 허용 여부가 결정.

접근이 허용되면 컨트롤러에서 요청 처리.


3.3 인증 흐름도

[사용자]
   |
   v
[로그인 요청]
   |
   v
[Spring Security 인증]
   |
   +---- 자격 증명 오류 ----> [401 Unauthorized]
   |
   v
[JWT 생성]
   |
   v
[Set-Cookie: accessToken]
   |
   v
[브라우저 쿠키 저장]
   |
   v
[보호된 API 요청]
   |
   v
[JWT 필터]
   |
   +---- 토큰 오류/만료 ----> [인증 실패]
   |
   v
[SecurityContext]
   |
   v
[인가 확인]
   |
   +---- 권한 부족 ----> [403 Forbidden]
   |
   v
[컨트롤러 처리]

4. 데이터베이스 접근 흐름

사용자가 애플리케이션에 요청 전송.

Spring Boot에서 요청 검증.

컨트롤러->서비스 계층 요청 로직 전가.

서비스 계층에서 비지니스 로직 수행

Spring Boot에서 설정된 데이터베이스 접근 계층을 통해 MySQL에 접근.

결과도출 및 API 응답을 통한 프론트엔드로의 반환. 

보안 고려 사항:

매개변수화된 SQL 쿼리(Parameterized SQL queries), 데이터베이스 계정 권한, 입력값 검증, 민감 데이터 노출, 오류 메시지 처리


6. 신뢰 경계(Trust Boundaries)

경계

경계를 넘나드는 데이터

잠재적 위험

브라우저 / Nginx

HTTP 요청 및 쿠키

가로채기(Interception), 비인가 요청

Nginx / 백엔드

전달(Forwarded)되는 HTTP 요청

부적절한 프록시 설정

프론트엔드 / 백엔드

API 요청 및 응답

CORS, CSRF, XSS

백엔드 / 데이터베이스

SQL 쿼리 및 결과

SQL 인젝션, 데이터 노출


7. 보안 평가 항목

인증(Authentication)

JWT 서명 검증

토큰 만료 처리

쿠키 속성: HttpOnly, Secure, SameSite

토큰 무효화 및 로그아웃 동작

인가(Authorization)

역할 기반 접근 제어(RBAC)

서버 측 권한 검사

프론트엔드 제한을 우회한 직접적인 API 접근

수평적 및 수직적 권한 상승

데이터 보호

API 응답 내 민감 정보

비밀번호 해싱

데이터베이스 접근 권한

비밀 정보(Secret) 및 자격 증명 관리

통신 보안

HTTPS 강제 적용

리버스 프록시 설정

CORS 정책

CSRF 보호

8. 검증 상태

본 문서에 기술된 흐름은 현재 알려진 애플리케이션 설계를 바탕으로 한 초기 모델입니다.

다음 항목들은 소스 코드 수준 및 런타임 환경에서의 검증이 필요합니다.

로그인 컨트롤러 및 인증 제공자(Authentication Provider)

JWT 생성 및 검증

쿠키 생성 및 속성 설정

JWT 필터 실행 순서

SecurityContext 인증 처리

역할 기반 인가 규칙

데이터베이스 접근 구현

HTTPS 및 리버스 프록시 설정

9. 결론

본 문서는 CoffeeWriter 내의 주요 데이터 흐름을 식별합니다.

인증 자격 증명, 세션 쿠키, 사용자 데이터, 데이터베이스 쿼리 등이 여러 신뢰 경계를 넘나듭니다.

이러한 흐름은 향후 위협 모델링 및 보안 테스트 과정에서 더욱 상세히 검토될 예정입니다.