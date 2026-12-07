# 인증 및 인가 보안 진단

## 1. 문서 개요

### 1.1 작성 목적

CoffeeWriter 웹 애플리케이션의 인증(Authentication) 및 인가(Authorization) 구조를 분석하고, 사용자 식별 및 데이터 접근 제어 과정에서 발생할 수 있는 보안 문제를 식별하기 위한 문서이다. .

기존 애플리케이션의 JWT 기반 인증 구조와 Spring Security 접근 제어 정책을 분석하고, Controller 및 Service 계층에서 사용자 권한을 검증하는 방식을 검토한다.

주요 분석 목표는 다음과 같다.

- JWT 발급 및 검증 과정 분석
- HttpOnly Cookie 기반 인증 구조 검토
- Spring Security URL별 접근 제어 정책 분석
- 사용자 식별 정보의 신뢰 경계 확인
- CRUD 기능의 리소스 소유권 검증 여부 확인
- 인증 및 인가 로직의 개선 방향 수립
- 개선 전후 보안 테스트 수행

### 1.2 분석 대상

| 구분 | 대상 | 주요 분석 내용 |
|---|---|---|
| Controller | AuthController | 로그인 및 인증 상태 확인 |
| Service | AuthService | 사용자 정보 조회 및 인증 처리 |
| Filter | JwtFilter | JWT 추출 및 인증 객체 생성 |
| Provider | JwtProvider | JWT 생성 및 검증 |
| Configuration | SecurityConfig | URL별 인증 및 인가 정책 |
| Frontend | React AuthContext | 로그인 상태 및 사용자 정보 관리 |
| Database | Member 및 관련 테이블 | 사용자 PK와 데이터 소유권 관계 |

### 1.3 분석 범위

인증 및 인가 중심의 진단.

- Authentication: 사용자가 누구인지 확인
- Authorization: 해당 사용자가 요청한 작업을 수행할 권한이 있는지 확인
- Identity Validation: 서버에서 검증된 사용자 식별 정보 사용 여부
- Resource Ownership: 데이터 소유자와 요청 사용자의 일치 여부
- Session Security: JWT 및 쿠키의 보안 설정

---

## 2. 테스트 환경

### 2.1 로컬 환경

| 구성 요소 | 주소 또는 환경 | 용도 |
|---|---|---|
| React | `http://localhost:5173` | 프론트엔드 |
| Spring Boot | `http://localhost:8080` | 백엔드 API |
| MySQL | TestDB | 테스트 데이터베이스 |
| Burp Suite | Proxy | HTTP 요청 및 응답 분석 |

### 2.2 테스트 계정 및 데이터

테스트 과정에서는 사용자별 권한 및 데이터 접근 차이를 비교하기 위해 전용 계정을 사용한다.

| 계정 | 역할 | 테스트 목적 |
|---|---|---|
| User A | USER | 본인 데이터 접근 |
| User B | USER | 타 사용자 데이터 접근 검증 |
| Admin | ADMIN | 관리자 기능 접근 검증 |
| Unauthenticated | 비로그인 | 인증 필요 API 접근 검증 |

테스트 데이터는 운영 데이터와 분리된 TestDB에 생성한다.

---

## 3. JWT 인증 구조 분석

### 3.1 로그인 처리 흐름

주요 API:

`POST /api/auth/login`

로그인 처리 과정은 다음과 같다.

1. 클라이언트에서 `LoginRequestDTO` 전달
2. AuthController에서 로그인 요청 수신
3. AuthService에서 `memberId`를 기준으로 사용자 조회
4. PasswordEncoder를 통한 비밀번호 일치 여부 검증
5. 인증 성공 시 JwtProvider를 통해 JWT 생성
6. Controller에서 ResponseCookie 생성
7. JWT가 포함된 쿠키를 HTTP 응답에 설정

### 3.2 JWT Cookie 보안 설정

| 속성 | 목적 | 점검 항목 |
|---|---|---|
| HttpOnly | JavaScript의 쿠키 접근 제한 | 활성화 여부 |
| Secure | HTTPS 연결에서만 쿠키 전송 | 운영 환경 활성화 여부 |
| SameSite | Cross-Site 요청에서 쿠키 전송 제어 | Lax 설정 여부 |
| Path | 쿠키 적용 경로 지정 | `/` 설정 여부 |
| Max-Age | 쿠키 유효 기간 지정 | 1시간 설정 여부 |
| Expires | 쿠키 만료 시점 지정 | 실제 응답 헤더 확인 |

**분석 시 주의사항**

로컬 HTTP 환경과 운영 HTTPS 환경의 쿠키 설정을 구분한다.

Secure 속성이 로컬 환경에서 비활성화되어 있더라도 운영 환경에서 동일하게 설정되어 있다고 단정해서는 안 된다.

### 3.3 JwtFilter 분석

JwtFilter는 Spring Security Filter Chain에서 UsernamePasswordAuthenticationFilter보다 먼저 실행되도록 등록되어 있다.

```java
.addFilterBefore(
    new JwtFilter(jwtProvider),
    UsernamePasswordAuthenticationFilter.class
);
```

주요 처리 과정:

1. HTTP 요청에서 JWT 추출
2. 토큰 존재 여부 확인
3. JwtProvider를 통한 토큰 유효성 검증
4. Authentication 객체 생성
5. SecurityContextHolder에 인증 정보 저장
6. 다음 Filter Chain 실행

주요 코드:

```java
try {
    if (token != null && jwtProvider.validateToken(token)) {
        Authentication authentication =
                jwtProvider.getAuthentication(token);

        SecurityContextHolder
                .getContext()
                .setAuthentication(authentication);
    }
} catch (Exception e) {
    SecurityContextHolder.clearContext();
}

filterChain.doFilter(request, response);
```

토큰 검증에 실패하면 인증 정보를 제거한다.

이후 요청의 접근 가능 여부는 Spring Security의 URL별 접근 제어 규칙에 따라 결정된다.

### 3.4 JwtProvider 분석

JwtProvider는 JWT 생성과 검증을 담당한다.

**토큰 생성**

```java
createToken(
    Long id,
    String memberId,
    String nickname,
    Role role
)
```

| Claim | 용도 | 보안 검토 사항 |
|---|---|---|
| id | DB 사용자 PK | 사용자 식별 기준 |
| memberId | 계정 식별자 | 불필요한 정보 포함 여부 |
| nickname | 사용자 표시 정보 | 토큰 내 정보 최소화 |
| role | 사용자 권한 | 권한 변경 및 토큰 만료 정책 |

**토큰 검증**

```java
public boolean validateToken(String token) {
    try {
        Jwts.parser()
                .verifyWith(key)
                .build()
                .parseSignedClaims(token);

        return true;
    } catch (JwtException | IllegalArgumentException e) {
        return false;
    }
}
```

토큰 서명 및 만료 여부를 검증하는 구조이다.

추가 검토 항목:

- SecretKey의 환경 변수 관리
- 서명 알고리즘 제한
- 토큰 만료 시간
- 발급자 및 대상자 검증 필요 여부
- 로그아웃 및 토큰 폐기 처리
- 사용자 권한 변경 시 기존 토큰의 처리 방식

### 3.5 SecretKey 관리

JWT SecretKey는 소스 코드에 직접 노출되지 않도록 관리해야 한다.

| 점검 항목 | 확인 내용 |
|---|---|
| 환경 변수 | SecretKey가 환경 변수로 주입되는가? |
| Git 관리 | `.env` 및 비밀키 파일이 저장소에서 제외되어 있는가? |
| 배포 환경 | AWS 및 Docker 환경에서 안전하게 관리되는가? |
| 접근 권한 | 비밀키를 조회할 수 있는 사용자와 프로세스가 제한되는가? |

---

## 4. Spring Security 접근 제어 분석

### 4.1 기존 SecurityConfig

분석 당시 확인한 접근 제어 정책은 다음과 같다.

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers(
        "/api/auth",
        "/api/auth/**",
        "/api/members",
        "/api/members/**"
    ).permitAll()

    .requestMatchers(
        "/api/recipe/**"
    ).authenticated()

    .requestMatchers(
        "/api/admin/**",
        "/countries/**",
        "/api/roasteries/**"
    ).hasRole("ADMIN")

    .anyRequest().permitAll()
)
```

### 4.2 접근 제어 정책 분석

| 정책 | 대상 URL | 설정 목적 | 추가 검증 |
|---|---|---|---|
| `permitAll()` | `/api/auth/**` | 로그인 및 인증 관련 기능 공개 | 인증 상태별 처리 |
| `permitAll()` | `/api/members/**` | 회원가입 기능 공개 | 회원가입 외 API 확인 |
| `authenticated()` | `/api/recipe/**` | 인증 사용자만 접근 | 리소스 소유권 검증 |
| `hasRole("ADMIN")` | `/api/admin/**` | 관리자 기능 제한 | Role 변환 및 검증 |
| `hasRole("ADMIN")` | `/countries/**` | 원산지 관리 제한 | 실제 API 경로 대조 |
| `hasRole("ADMIN")` | `/api/roasteries/**` | 로스터리 관리 제한 | 일반 사용자 접근 차단 |
| `anyRequest().permitAll()` | 그 외 요청 | 기본 접근 허용 | 의도하지 않은 API 공개 |

### 4.3 추가 검토 사항

- `hasRole("ADMIN")`과 JWT Role Claim의 매핑 확인
- `ROLE_ADMIN` 및 `ROLE_USER` 권한 부여 방식 확인
- 실제 Controller 경로와 SecurityConfig 경로 일치 여부 확인
- `anyRequest().permitAll()`에 해당하는 API 목록 확인
- URL 접근 제한 외에 Service 계층의 권한 검증 확인

특히 `authenticated()`는 로그인 여부를 확인하는 정책이며, 데이터 소유권까지 자동으로 검증하지 않는다.

---

## 5. 사용자 식별 및 데이터 접근 제어 분석

### 5.1 초기 구조에서 확인한 사항

RecipeWrite 기능의 요청 처리 과정을 분석하는 중 브라우저가 전달하는 `memberId`를 DB 조회에 활용하는 구조를 확인했다.

해당 값이 서버에서 인증된 사용자와 일치하는지 별도로 검증하지 않는다면 클라이언트가 사용자 식별값을 변경하여 다른 사용자의 데이터에 접근할 가능성이 있다.

이 문제를 바탕으로 다음 항목을 추가 검토 대상으로 설정했다.

- 사용자 식별값 변경을 통한 데이터 조회
- 타 사용자 명의의 데이터 생성
- 타 사용자 데이터 수정
- 타 사용자 데이터 삭제

**분류:** 사용자 식별 및 리소스 소유권 검증 미흡 가능성

**현재 상태:** 소스 코드 분석에서 구조적 문제 확인. 실제 영향 범위 및 동적 재현 결과는 별도 검증 필요.

### 5.2 CRUD 접근 제어 검토

| 작업 | 검증 내용 | 보안 목적 |
|---|---|---|
| Create | 요청 사용자가 인증된 사용자와 일치하는지 확인 | 타 사용자 명의 데이터 생성 방지 |
| Read | 요청 사용자가 조회 대상 데이터에 접근할 권한이 있는지 확인 | 비인가 정보 조회 방지 |
| Update | 데이터 소유자와 인증 사용자의 일치 여부 확인 | 타 사용자 데이터 수정 방지 |
| Delete | 데이터 소유자 또는 관리자 권한 확인 | 비인가 데이터 삭제 방지 |

---

## 6. 인증 및 인가 로직 개선 설계

### 6.1 개선 목표

클라이언트가 전달하는 사용자 식별값을 신뢰하지 않고, 서버에서 검증된 Authentication 객체를 기준으로 사용자 신원을 식별하도록 변경한다.

개선 목표:

- 사용자 식별 기준을 JWT 인증 정보로 통일
- Controller에서 인증된 사용자 PK 추출
- Service 계층에 인증된 사용자 PK 전달
- 데이터 소유권 검증 수행
- 불필요한 사용자 식별 파라미터 제거

### 6.2 개선된 인증 및 데이터 처리 흐름

```text
[Browser]
    |
    | HTTP Request + JWT Cookie
    v
[JwtFilter]
    |
    | Token Validation
    v
[Authentication]
    |
    | Verified User Information
    v
[Controller]
    |
    | Extract memberPk
    v
[Service]
    |
    | Resource Ownership Validation
    v
[Repository]
    |
    v
[Database]
```

### 6.3 Controller 계층 개선

Controller에서 Authentication 객체를 전달받아 인증된 사용자의 PK를 추출한다.

```java
Long memberPk = Long.parseLong(authentication.getName());
```

위 코드는 Authentication의 principal 구성에 따라 달라질 수 있는 예시이므로, 실제 구현에서는 JwtProvider의 `getAuthentication()`이 반환하는 principal 및 name 구조를 확인한 뒤 적용한다.

중요한 점은 브라우저에서 전달한 `memberId`가 아니라 서버가 검증한 Authentication 정보를 사용한다는 것이다.

### 6.4 Service 계층 개선

Controller에서 추출한 `memberPk`를 Service 계층에 전달한다.

Service에서는 데이터 조회 및 변경 작업을 수행하기 전에 리소스 소유권을 확인한다.

```text
Controller
    |
    | memberPk
    v
Service
    |
    | Find Resource
    |
    | Compare Resource Owner
    |
    +-- Authorized: Continue
    |
    +-- Unauthorized: Reject
    v
Repository
```

### 6.5 개선 전후 비교

| 구분 | 개선 전 | 개선 후 |
|---|---|---|
| 사용자 식별 | 브라우저 전달 `memberId` 활용 | Authentication 기반 식별 |
| 사용자 PK | 요청값에 의존할 가능성 | 검증된 인증 정보에서 추출 |
| Controller | 요청 DTO의 사용자 식별값 활용 | 인증 사용자 PK 전달 |
| Service | 전달된 사용자 식별값으로 처리 | 인증 사용자 PK 기준으로 처리 |
| 데이터 접근 | 소유권 검증 여부 확인 필요 | 리소스 소유권 검증 수행 |
| 클라이언트 입력 | 사용자 식별값 포함 | 불필요한 식별값 제거 |

---

## 7. 프론트엔드 인증 상태 관리 분석

로그인 성공 이후 React에서는 `fetchCurrentUser()`를 호출하여 현재 사용자 정보를 조회한다.

처리 흐름:

1. 로그인 API 호출
2. 서버에서 JWT Cookie 발급
3. `fetchCurrentUser()` 실행
4. `/api/auth` 호출
5. 인증된 사용자 정보 반환
6. User 상태에 사용자 정보 저장
7. AuthContext를 통해 전역 상태 관리

| 구성 요소 | 역할 |
|---|---|
| `fetchCurrentUser()` | 서버의 현재 사용자 정보 조회 |
| `User` | 사용자 정보 저장 |
| `useMemo` | Context 값의 불필요한 재생성 방지 |
| `AuthContext` | 로그인 상태 전역 관리 |

프론트엔드의 로그인 상태는 사용자 인터페이스 제어를 위한 것이다.

실제 접근 권한은 프론트엔드 상태가 아니라 백엔드에서 검증해야 한다.

---

## 8. 보안 테스트 계획

### 8.1 인증 테스트

| 테스트 ID | 테스트 항목 | 기대 결과 | 상태 |
|---|---|---|---|
| AUTH-001 | 정상 로그인 | 인증 성공 및 JWT 발급 | Not Tested |
| AUTH-002 | 잘못된 비밀번호 | 인증 거부 | Not Tested |
| AUTH-003 | 비로그인 사용자 접근 | 보호 대상 API 접근 거부 | Not Tested |
| AUTH-004 | 만료된 JWT | 인증 거부 | Not Tested |
| AUTH-005 | 변조된 JWT | 인증 거부 | Not Tested |
| AUTH-006 | 쿠키 보안 속성 | 환경에 맞는 보안 속성 적용 | Not Tested |
| AUTH-007 | 로그아웃 이후 토큰 재사용 | 로그아웃 정책에 따른 접근 제한 | Not Tested |

### 8.2 인가 테스트

| 테스트 ID | 테스트 항목 | 기대 결과 | 상태 |
|---|---|---|---|
| AUTHZ-001 | User A의 본인 데이터 조회 | 허용 | Not Tested |
| AUTHZ-002 | User A의 User B 비공개 데이터 조회 | 거부 | Not Tested |
| AUTHZ-003 | User A의 User B 데이터 수정 | 거부 | Not Tested |
| AUTHZ-004 | User A의 User B 데이터 삭제 | 거부 | Not Tested |
| AUTHZ-005 | 일반 사용자의 관리자 API 접근 | 거부 | Not Tested |
| AUTHZ-006 | 관리자의 관리자 API 접근 | 허용 | Not Tested |
| AUTHZ-007 | 클라이언트 사용자 식별값 변경 | 서버 인증 사용자 기준 처리 | Not Tested |

### 8.3 CSRF 테스트

현재 SecurityConfig에서 CSRF 보호가 비활성화되어 있는 것으로 확인되었다.

```java
.csrf(csrf -> csrf.disable())
```

JWT가 Cookie에 저장되는 구조에서는 브라우저가 요청에 쿠키를 자동으로 포함할 수 있으므로 CSRF 위험을 별도로 검토해야 한다.

| 테스트 ID | 테스트 항목 | 검증 내용 | 상태 |
|---|---|---|---|
| CSRF-001 | CSRF 설정 확인 | CSRF 보호 비활성화 여부 | 분석 완료 |
| CSRF-002 | SameSite 설정 | 실제 쿠키 속성 확인 | Not Tested |
| CSRF-003 | Origin 검증 | Cross-Site 요청 차단 여부 | Not Tested |
| CSRF-004 | 상태 변경 API | 외부 사이트에서 요청 유발 가능 여부 | Not Tested |

---

## 9. 증거 수집 및 결과 관리

테스트 결과는 재현 가능한 증거를 기준으로 관리한다.

| 증거 ID | 자료 | 저장 위치 |
|---|---|---|
| AUTH-EV-001 | 로그인 요청 및 응답 | `evidence/requests/` |
| AUTH-EV-002 | JWT Cookie 설정 확인 | `evidence/screenshots/` |
| AUTH-EV-003 | JwtFilter 및 JwtProvider 분석 | `evidence/` |
| AUTH-EV-004 | SecurityConfig 접근 제어 설정 | `evidence/` |
| AUTH-EV-005 | 사용자 식별값 변경 테스트 | `evidence/requests/` |
| AUTH-EV-006 | 개선 전후 요청 비교 | `evidence/test-results/` |
| AUTH-EV-007 | 개선 후 CRUD 테스트 | `evidence/test-results/` |

JWT, 비밀번호, 개인정보 등 민감한 값은 증거 수집 시 반드시 마스킹한다.

---

## 10. 개선 및 재검증 기준

개선 사항은 다음 순서로 관리한다.

1. 기존 코드 및 동작 증거 확보
2. 문제점 및 영향 범위 분석
3. 개선 코드 작성
4. 개선 전후 요청 및 응답 비교
5. 동일한 테스트 케이스 재실행
6. 재검증 결과 기록

| 개선 항목 | 개선 방향 | 재검증 기준 |
|---|---|---|
| 사용자 식별 | Authentication 기반 PK 추출 | 클라이언트 식별값 변경에도 인증 사용자 기준 처리 |
| 데이터 소유권 | Service 계층 권한 검증 | 타 사용자 데이터 접근 거부 |
| 관리자 권한 | Role 기반 접근 제어 | 일반 사용자 관리자 API 접근 거부 |
| JWT 관리 | SecretKey 및 토큰 검증 강화 | 변조 및 만료 토큰 거부 |
| Cookie 보안 | 환경별 보안 속성 적용 | 실제 응답 헤더 확인 |
| CSRF | 쿠키 기반 인증에 맞는 보호 정책 검토 | 비인가 Cross-Site 요청 차단 |

---

## 11. 분석 결과

이번 분석에서는 CoffeeWriter의 JWT 인증 구조와 Spring Security 접근 제어 정책을 검토하였다.

주요 분석 결과는 다음과 같다.

- JWT를 활용한 사용자 인증 처리 구조 확인
- HttpOnly Cookie 기반 토큰 전달 구조 확인
- JwtFilter와 JwtProvider의 인증 처리 과정 분석
- Spring Security의 URL별 접근 제어 규칙 확인
- 브라우저에서 전달하는 사용자 식별값을 DB 조회에 활용하는 구조 확인
- Authentication 기반 사용자 식별 및 Service 계층 소유권 검증 구조로 개선 방향 수립

이후 실제 동적 테스트를 통해 사용자 간 데이터 접근 및 변경 가능 여부를 검증하고, 개선 사항의 효과를 재확인한다.

본 문서의 분석 결과와 테스트 상태는 실제 코드 및 테스트 증거에 따라 지속적으로 갱신한다.