# API 목록 및 접근 제어 분석

## 1. 개요

### 1.1 작성 목적

CoffeeWriter 웹 어플리케이션의 API 구성과 접근 제어 정책 분석 문서이다. 

주요 목적
- 애플리케이션의 API 엔드포인트와 HTTP 메서드 식별
- API별 인증 및 인가 정책 분석
- JWT 기반 인증 처리 과정 검토
- 잠재적인 접근 제어 취약점 식별
- 후속 보안 테스트를 위한 기준 수립

### 1.2 분석 대상

| 구성 요소 | 설명 |
|---|---|
| 프론트엔드 | React |
| 백엔드 | Spring Boot |
| 보안 프레임워크 | Spring Security |
| 인증 방식 | JWT |
| 토큰 저장 방식 | HttpOnly Cookie |
| 데이터베이스 | MySQL |
| 테스트 도구 | Burp Suite |

### 1.3 분석 방법

다음 절차에 따라 분석을 진행한다.

1. Controller 클래스를 기반으로 API 엔드포인트를 식별한다.
2. HTTP 메서드 및 요청 파라미터를 확인한다.
3. `SecurityConfig`의 접근 제어 규칙을 분석한다.
4. `JwtFilter` 및 `JwtProvider`의 토큰 처리 과정을 분석한다.
5. 리소스 소유권 및 역할 기반 권한 검증 여부를 확인한다.
6. 인증 상태와 사용자 권한에 따른 보안 테스트 항목을 정의한다.

---

## 2. Controller 및 API 목록
### 2.1 Controller 목록

Controller | 기본 경로 | 주요 기능 | 
|---|---|---|
| AuthController | `/api/auth` | 로그인 및 인증 상태 확인 |
| RecipeController | `/api/recipes` | 레시피 관리 |
| BeanController | `/api/beans` | 커피 원두 정보 관리 |
| DashBoardController | `/api/dashboard` | 대시보드 정보 조회 |
| MemberController | `/api/members` | 회원 관리 |
| RoasteryController | `/api/roasteries` | 로스터리 정보 관리 |

#### 2.1.1 AuthController API목록

| HTTP 메서드 | API 경로 | 기능 | 요청 파라미터 | 응답 | 접근 권한 | 
|---|---|---|---|---|
| POST | `/api/auth/login` | 로그인 | `LoginDTO` | JWTCookie | 비로그인 사용자 허용 |
| GET | `/api/auth` | 인증 상태 확인 |  `authentication 객체` | 200 OK (Body 없음) | 인증된 사용자 |

#### 2.1.2 RecipeController API목록
| HTTP 메서드 | API 경로 | 기능 | 요청 파라미터 | 응답 | 접근 권한 | 
|---|---|---|---|---|
| POST | `/api/recipe/write` | 레시피 작성 | `RecipeDTO` | 200 OK (Body 없음) | 인증된 사용자 |
| GET | `/api/recipe/getRecipes` | 레시피 목록 조회 | `memberId` | RecipeDTO | 인증된 사용자 |
| GET | `/api/bean/{id}` | 빈 상세조화 함수 | `id(레시피 고유 id)` | RecipeDTO | 소유자 |
| PUT | `/api/recipe/{id}` | 특정 레시피 수정 | `id(레시피 고유 id)` | RecipeDTO | 소유자 |
| DELETE | `/api/recipe/{id}` | 특정 레시피 삭제 | `id(레시피 고유 id)` | 200 OK (Body 없음) | 소유자 |

#### 2.1.3 BeanController API목록
| HTTP 메서드 | API 경로 | 기능 | 요청 파라미터 | 응답 | 접근 권한 | 
|---|---|---|---|---|
| POST | `/api/beans` | 원두 작성 | `BeanDTO` | 200 OK (Body 없음) | 인증된 사용자 |
| GET | `/api/beans` | 원두 목록 조회 | `keyword` | List<BeanDTO> | 인증된 사용자 |
| GET | `/api/beans/{id}` | 특정 레시피 조회 | `id(Bean 고유 id)` | BeanDTO | 소유자 |
| PUT | `/api/beans/{id}` | 특정 레시피 수정 | `BeanDTO` | BeanDTO | 소유자 |
| DELETE | `/api/beans/{id}` | 특정 레시피 삭제 | `id(Bean 고유 id)` | 200 OK (Body 없음) | 소유자 |

#### 2.1.4 RoasteryController API목록
| HTTP 메서드 | API 경로 | 기능 | 요청 파라미터 | 응답 | 접근 권한 | 
|---|---|---|---|---|
| POST | `/api/roasteries` | 로스터리 작성 | `RoasteryDTO` | 200 OK (Body 없음) | 인증된 사용자 |
| GET | `/api/roasteries` | 로스터리 목록 조회 | `keyword` | List<RoasteryDTO> | 인증된 사용자 |
| GET | `/api/roasteries/{id}` | 로스터리 조회 | `id(Roastery 고유 id)` | BeanDTO | 소유자 |
| PUT | `/api/roasteries/{id}` | 로스터리 수정 | `RoasteryDTO` | BeanDTO | 소유자 |
| DELETE | `/api/roasteries/{id}` | 로스터리 삭제 | `id(Roastery 고유 id)` | 200 OK (Body 없음) | 소유자 |

#### 2.1.5 DashboardController API목록

| HTTP 메서드 | API 경로 | 기능 | 요청 파라미터 | 응답 | 접근 권한 | 
|---|---|---|---|---|
| GET | `/api/dashboard/overview` | 전체 정보 요약 | 없음 | `DashboardOverviewResponse` | 비로그인 사용자 허용 |
| GET | `/api/dashboard/recent-records` | 최근 기록 조회 | 없음 | `List<RecentRecipeResponse>` |  비로그인 사용자 허용 | 

#### 2.1.6 MemberController API목록

| HTTP 메서드 | API 경로 | 기능 | 요청 파라미터 | 응답 | 접근 권한 | 
|---|---|---|---|---|
| POST | `/api/members/register` | 회원가입 | `SignupRequestDTO` | 200 OK (Body 없음) | 비로그인 사용자 허용 |

---

## 3. 인증 및 인가 구조 분석

### 3.1 JWT 인증 처리 과정

CoffeeWriter는 Spring Security와 JWT를 연동하여 사용자 인증을 처리한다.

인증 과정은 다음과 같다.

1. 클라이언트가 JWT 쿠키를 포함한 HTTP 요청을 전송한다.
2. `JwtFilter`가 요청을 가로채 토큰 처리 과정을 수행한다.
3. `JwtProvider.resolveToken(request)`을 통해 요청에서 토큰을 추출한다.
4. `JwtProvider.validate(token)`을 통해 토큰의 유효성을 검증한다.
5. `JwtProvider.getAuthentication(token)`을 통해 인증 객체를 생성한다.
6. 생성된 인증 객체를 `SecurityContextHolder`에 저장한다.
7. 이후 Spring Security 필터 체인에서 접근 권한을 검사한다.

### 3.2 JWT 필터 등록

JWT 필터는 `UsernamePasswordAuthenticationFilter`보다 앞선 위치에 등록된다.

```java
addFilterBefore(
    new JwtFilter(jwtProvider),
    UsernamePasswordAuthenticationFilter.class
);
```

이를 통해 일반적인 사용자 이름 및 비밀번호 인증 필터보다 먼저 JWT 인증 처리를 수행한다.

### 3.3 JWT 인증 처리 구성

| 구성 요소 | 메서드 및 설정 | 역할 |
|---|---|---|
| JwtFilter | `resolveToken(request)` | 요청에서 JWT 추출 |
| JwtProvider | `validate(token)` | 토큰 서명 및 만료 여부 검증 |
| JwtProvider | `getAuthentication(token)` | Authentication 객체 생성 |
| SecurityContextHolder | `setAuthentication(authentication)` | 인증 정보 저장 |
| Filter Chain | `filterChain.doFilter()` | 다음 필터 및 접근 제어 과정 진행 |

### 3.4 접근 제어 규칙

애플리케이션은 Spring Security의 접근 제어 규칙을 사용한다.

| 설정 | 기능 | 보안 검토 사항 |
|---|---|---|
| `permitAll()` | 비인증 사용자 접근 허용 | 공개가 필요한 API에만 적용되었는지 확인 |
| `authenticated()` | 인증된 사용자만 접근 허용 | 리소스 소유권까지 검증하는 것은 아님 |
| `hasRole()` | 특정 역할을 가진 사용자만 접근 허용 | 역할 부여 및 권한 상승 가능성 검토 |
| `anyRequest().permitAll()` | 앞선 규칙에 해당하지 않는 요청 허용 | 의도하지 않은 API 공개 여부 확인 |

특히 다음 기본 접근 정책에 주의해야 한다.

```java
.anyRequest().permitAll()
```

해당 설정이 적용되면 앞선 접근 규칙에 일치하지 않는 요청은 인증 없이 허용될 수 있다.

실제 보안 영향은 요청 매칭 규칙과 애플리케이션 내부의 추가 권한 검증 여부에 따라 달라진다.

---

## 4. 접근 제어 검토

### 4.1 사용자 인증 검증

다음 항목을 검토 대상으로 설정한다.

- 비로그인 사용자가 보호 대상 리소스에 접근할 수 없어야 한다.
- 유효하지 않거나 만료된 JWT로 인증이 성립해서는 안 된다.
- 인증 정보가 요청한 사용자와 정확하게 연결되어야 한다.
- 공개 API는 명시적으로 구분되어야 한다.

### 4.2 리소스 소유권 검증

사용자가 로그인했다는 사실만으로 모든 리소스에 접근할 수 있는 것은 아니다.

예를 들어 인증된 사용자가 요청 파라미터나 리소스 식별자를 변경하여 다른 사용자의 레시피에 접근하려는 상황을 고려해야 한다.

다음 사항을 확인한다.

1. 인증된 사용자의 신원을 확인하는가?
2. 요청한 리소스의 실제 소유자를 확인하는가?
3. 사용자가 해당 리소스를 조회하거나 수정할 권한이 있는가?
4. 관리자 권한이 필요한 작업인지 구분하는가?

리소스 소유권 검증은 서버 측에서 수행해야 하며, 서비스 계층에서 권한을 확인하는 방식이 적절하다.

### 4.3 역할 기반 접근 제어

관리자 전용 API는 요청 사용자의 역할을 검증해야 한다.

다음 상황을 검토 대상으로 설정한다.

- 일반 사용자가 관리자 전용 API에 접근하는 경우
- 관리자가 허용된 관리 기능을 사용하는 경우
- 사용자가 자신의 역할이나 권한 정보를 임의로 변경하려는 경우
- 인증 정보에 잘못된 역할이 설정되거나 누락되는 경우

---

## 5. 잠재적 보안 위험

다음 항목은 보안 검토가 필요한 후보이며, 현재 확정된 취약점을 의미하지 않는다.

| ID | 검토 항목 | 잠재적 위험 | 검증 방법 |
|---|---|---|---|
| AC-001 | 기본 접근 허용 정책 | 의도하지 않은 API 공개 | 요청 매칭 규칙 및 엔드포인트 검토 |
| AC-002 | 리소스 소유권 검증 | IDOR / BOLA | 서로 다른 사용자 계정의 요청 비교 |
| AC-003 | 관리자 권한 검증 | 권한 상승 | 관리자 전용 API 접근 테스트 |
| AC-004 | JWT 유효성 검증 | 인증 우회 | 토큰 검증 코드 및 비정상 토큰 테스트 |
| AC-005 | 공개 API 접근 제어 | 보호 기능에 대한 비인가 접근 | `permitAll()` 적용 API 검토 |

---

## 6. 보안 테스트 시나리오

다음 테스트 케이스를 동적 보안 진단의 기준으로 정의한다.

| 테스트 ID | 테스트 시나리오 | 기대 결과 | 상태 |
|---|---|---|---|
| TC-001 | 비로그인 상태에서 레시피 API 접근 | 접근 정책에 따라 거부 | Not Tested |
| TC-002 | 사용자 A가 본인 레시피 조회 | 접근 허용 | Not Tested |
| TC-003 | 사용자 A가 사용자 B의 비공개 레시피 조회 시도 | 접근 거부 | Not Tested |
| TC-004 | 일반 사용자가 관리자 전용 API 접근 | 접근 거부 | Not Tested |
| TC-005 | 관리자가 관리자 전용 API 접근 | 접근 허용 | Not Tested |

### 6.1 테스트 환경

테스트는 허가된 로컬 또는 Docker 환경에서 전용 테스트 계정을 사용하여 수행한다.

필요한 테스트 계정은 다음과 같다.

- 비로그인 사용자
- 일반 사용자 A
- 일반 사용자 B
- 관리자

Burp Suite를 사용하여 HTTP 요청과 응답을 가로채고, 사용자 권한에 따른 차이를 비교한다.

JWT, 비밀번호, 개인정보 등 민감한 정보는 증거 자료에 저장하기 전에 반드시 마스킹한다.

---

## 7. 분석 결과 및 향후 검증 방향

CoffeeWriter의 API 접근 제어 구조는 Spring Security와 JWT 기반 인증을 중심으로 구성되어 있다.

현재 주요 검증 대상은 다음과 같다.

- 기본 접근 제어 규칙의 적절성
- 리소스 소유권 검증 여부
- 관리자 역할 및 권한 검증
- JWT 유효성 검증과 인증 정보 처리
- 보호 대상 API의 접근 제한 여부

위 항목은 실제 요청·응답 및 관련 소스 코드를 통해 추가 검증해야 한다.

재현 가능한 증거와 코드 분석 결과가 확보된 경우에만 해당 항목을 확정 취약점으로 분류한다.

---
