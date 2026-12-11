# 06. API 흐름과 공격 표면 분석

## 1. 목적

 CoffeeWriter 애플리케이션에서 제공하는 REST API의 요청 및 응답 흐름을 분석하고, 각 API가 노출하는 공격 표면(Attack Surface)을 식별한다.

주요 분석 목적

- Controller별 API 엔드포인트 및 HTTP Method 식별
- 요청 파라미터(Request Parameters)와 데이터 전달 구조 분석
- 응답 데이터(Response Data) 및 민감정보 노출 가능성 검토
- API 입력값에 대한 검증 및 처리 흐름 분석
- 인증·인가와 별개로 API 자체의 공격 표면 식별
- 향후 동적 보안 테스트를 위한 테스트 후보 도출

본 문서는 소스 코드 분석을 기반으로 작성하며, 실제 취약점 여부는 별도의 동적 테스트를 통해 검증한다.

## 2. 분석

### 2.1 타겟 구성요소

| 구성요소 | 분석 타겟 |
|---|---|
| AuthController | 로그인 및 인증 정보 조회 |
| MemberController | 회원가입 및 사용자 정보 처리 |
| RecipeController | 레시피 등록, 조회, 수정, 삭제 |
| BeanController | 원두 정보 등록 및 관리 |
| RoasteryController | 로스터리 정보 등록 및 관리 |
| CoffeeOriginController | 커피 원산지 정보 관리 |
| DashBoardController | 대시보드 정보 조회 |

### 2.2 분석 요소

각 API에 대해 다음 항목을 확인한다.

- HTTP Method 및 Endpoint
- Request Parameter 및 Request Body
- Response Type 및 Response Body
- 사용자 입력값 검증 여부
- 데이터 조회 및 변경 처리 여부
- 민감정보 포함 여부
- 주요 공격 표면
- 추가 검증이 필요한 보안 항목

## 3. API 저장 및 데이터 흐름

### 3.1 AuthController

**기본 경로 :** `/api/auth`

| HTTP 메서드 | 엔드포인트 | 입력값 | 응답 | 주요 기능|
|---|---|---|---|---|
| POST | `/api/auth/login` | LoginDTO | ResponseEntity | 사용자 로그인 |
| GET | `/api/auth` | 인증 쿠키 또는 인증 정보 | 인증 사용자 정보 | 로그인 상태 및 사용자 정보 조회 |

**보안 분석**

- 로그인 요청에서 사용자 입력값 검증 여부 확인
- 비밀번호 검증 및 인증 처리 흐름 확인
- JWT 발급 및 쿠키 보안 속성 확인
- 인증 사용자 정보 응답에 불필요한 정보가 포함되는지 확인

**잠재적 공격 표면**

- 무차별 대입 공격
- Credential Stuffing
- 인증 우회
- JWT 유효성
- 쿠키 보안 오설정
- 민감 정보 노출

### 3.2 MemberController

**기본 경로:** `/api/members`

| HTTP 메서드 | 엔드포인트 | 입력값 | 응답 | 주요 기능|
|---|---|---|---|---|
| POST | `/api/members/register` | SignupRequestDTO | ResponseEntity | 회원가입 |

**보안 분석**

- 회원가입 입력값 검증
- 이메일 및 계정 중복 확인
- 비밀번호 저장 방식
- 사용자 권한(Role) 초기 설정
- 사용자 입력값의 DB 전달 과정 확인

**잠재적 공격 표면**

- 부적절한 입력값 검증
- 약한 패스워드 정책
- SQL Injection
- 민감 정보 노출

### 3.3 RecipeController

**기본 경로:** `/api/recipe`

| HTTP 메서드 | 엔드포인트 | 입력값 | 응답 | 주요 기능|
|---|---|---|---|---|
| POST | `/api/recipe/write` | RecipeDTO | ResponseEntity | 레시피 등록 |
| GET | `/api/recipe/getRecipes` | memberId (RequestParam) | List<RecipeDTO> | 사용자별 레시피 조회 |
| GET | `/api/recipe/{id}` | id (PathVariable) | RecipeDTO | 레시피 상세 조회 |
| PUT | `/api/recipe/{id}` | id, RecipeDTO | RecipeDTO | 레시피 수정 |
| DELETE | `/api/recipe/{id}` | id (PathVariable) | ResponseEntity | 레시피 삭제 |

**보안 분석**

- `memberId` 요청값과 인증된 사용자 식별 정보의 관계 확인
- 레시피 조회 시 공개 범위 및 소유권 검증 확인
- 수정 및 삭제 요청에서 리소스 소유권 확인
- RecipeDTO의 입력 필드가 서버에서 적절하게 제한되는지 확인
- 반환 데이터에 작성자 개인정보 등 불필요한 정보가 포함되는지 확인

**잠재적 공격 표면**

- IDOR / BOLA
- Broken Access Control
- 부적절한 입력값
- Stored XSS (사용자 입력값이 화면에 출력되는 경우)
- 허가되지 않은 데이터 수정

### 3.4 BeanController

**기본 경로:** `/api/beans`

| HTTP 메서드 | 엔드포인트 | 입력값 | 응답 | 주요 기능|
|---|---|---|---|---|
| POST | `/api/beans` | BeanDTO | BeanDTO | 원두 정보 등록 |
| GET | `/api/beans` | keyword (Optional) | List<BeanDTO> | 원두 목록 조회 |
| GET | `/api/beans/{id}` | id (PathVariable) | BeanDTO | 원두 상세 조회 |
| PUT | `/api/beans/{id}` | id, BeanDTO | BeanDTO | 원두 정보 수정 |
| DELETE | `/api/beans/{id}` | id (PathVariable) | ResponseEntity | 원두 정보 삭제 |

**보안 분석**

- 원두 등록 및 수정 권한 확인
- PathVariable의 식별자 검증
- 검색 키워드에 대한 입력값 검증
- BeanDTO의 검증 및 DB 처리 과정 확인
- 원두 정보의 공개 범위 및 수정 권한 확인

**잠재적 공격 표면**

- IDOR / BOLA
- SQL Injection
- Stored XSS
- 부적절한 입력값 검증
- 허가되지 않은 데이터 수정

### 3.5 RoasteryController

**기본 경로:** `/api/roasteries`

| HTTP 메서드 | 엔드포인트 | 입력값 | 응답 | 주요 기능|
|---|---|---|---|---|
| POST | `/api/roasteries` | RoasteryDTO | RoasteryDTO | 로스터리 등록 |
| GET | `/api/roasteries` | keyword (Optional) | List<RoasteryDTO> | 로스터리 목록 조회 |
| GET | `/api/roasteries/{id}` | id (PathVariable) | RoasteryDTO | 로스터리 상세 조회 |
| PUT | `/api/roasteries/{id}` | id, RoasteryDTO | RoasteryDTO | 로스터리 수정 |
| DELETE | `/api/roasteries/{id}` | id (PathVariable) | ResponseEntity | 로스터리 삭제 |

**보안 분석**

- 로스터리 등록 및 수정 권한 확인
- 식별자 기반 데이터 접근 제어 확인
- 검색 키워드 처리 과정 확인
- DTO 입력값 검증 및 응답 데이터 확인

**잠재적 공격 표면**

- Broken Access Control
- SQL Injection
- Stored XSS
- 부적절한 입력값 검증
- 허가되지 않은 데이터 수정

### 3.6 CoffeeOriginController

**기본 경로:** `/api/coffee-origins`

| HTTP 메서드 | 엔드포인트 | 입력값 | 응답 | 주요 기능|
|---|---|---|---|---|
| POST | `/api/coffee-origins` | 확인 필요 | 확인 필요 | 원산지 등록 |
| GET | `/api/coffee-origins` | 확인 필요 | 확인 필요 | 원산지 목록 조회 |
| GET | `/api/coffee-origins/{id}` | id (PathVariable) | 확인 필요 | 원산지 상세 조회 |
| GET | `/api/coffee-origins/options` | 확인 필요 | 확인 필요 | 선택 옵션 조회 |
| PUT | `/api/coffee-origins/{id}` | 확인 필요 | 확인 필요 | 원산지 수정 |

**보안 분석**

- Controller 및 DTO의 실제 파라미터 확인
- 등록 및 수정 권한 확인
- 식별자 기반 데이터 조회 및 변경 과정 확인
- 응답 데이터의 불필요한 정보 포함 여부 확인

**잠재적 공격 표면**

- Broken Access Control
- Improper Input Validation
- SQL Injection
- Mass Assignment

※ 실제 파라미터와 반환 타입은 Controller 소스 코드를 확인한 후 갱신한다.

### 3.7 DashBoardController

**기본 경로:** `/api/dashboard`

| HTTP 메서드 | 엔드포인트 | 입력값 | 응답 | 주요 기능|
|---|---|---|---|---|
| GET | `/api/dashboard/overview` | 확인 필요 | 확인 필요 | 대시보드 요약 정보 |
| GET | `/api/dashboard/recent-records` | 확인 필요 | 확인 필요 | 최근 활동 정보 |

**보안 분석**

- 대시보드 정보의 사용자별 분리 여부
- 관리자 전용 정보 포함 여부
- 최근 활동 데이터에 다른 사용자의 정보가 포함되는지 확인
- 응답 데이터에 개인정보 및 내부 정보가 포함되는지 확인

**잠재적 공격 표면**

- Broken Access Control
- IDOR / BOLA
- 민감 정보 노출
- 과도한 데이터 노출

## 4. 공통 공격 표면

API 전반에서 공통적으로 검토할 보안 항목은 다음과 같다.

| 카테고리 | 분석 대상 | 관련 보안 위험 |
|---|---|---|
| 인증 | JWT 및 Cookie 인증 처리 | 인증 우회 |
| 인가 | 사용자 및 관리자 권한 검증 | Broken Access Control |
| 입력값 검증 | RequestBody, RequestParam, PathVariable | Injection, 부적절한 입력값 검증 |
| 데이터 노출 | API Response 및 DTO | 민감 정보 노출 |
| 자원의 소유 | 사용자별 데이터 접근 | IDOR / BOLA |
| 세션 관리 | JWT 만료 및 Cookie 설정 | 세선 관리 이슈 |
| 에러 처리 | 예외 메시지 및 오류 응답 | 정보 노출 |
| HTTP 설정 | CORS, CSRF, Security Headers | 보안 오설정 |

## 5. 동적 보안 분석 대상 (Dynamic Security Assessment Targets)

### 5.1 목적

본 항목은 CoffeeWriter 애플리케이션의 소스 코드 분석을 통해 도출한 주요 보안 테스트 후보를 정의한다.

인증, 인가, 입력값 검증 및 오류 처리 등 웹 애플리케이션의 핵심 보안 영역을 중심으로 동적 테스트를 수행한다.

아래 항목은 실제 취약점으로 확정된 사항이 아니며, 테스트 수행 전 모든 항목의 상태는 `Not Tested`로 관리한다.

### 5.2 Authentication - 인증 검증

| Test ID | Target | 테스트 시나리오 | 예상 결과 | 실제 관찰 결과 | 현재 상태 |
|---|---|---|---|---|
| AUTH-001 | Auth API | 비로그인 상태에서 인증이 필요한 API 요청 | 인증되지 않은 요청 차단 | 403 Forbidden | Pass |  
| AUTH-002 | Auth API | 잘못되거나 변조된 JWT 전달 | 인증 실패 처리 | 403 Forbidden | Pass |
| AUTH-003 | Auth API | 만료된 JWT 전달 | 만료된 토큰을 통한 접근 차단 | 403 Forbidden | Pass |

### 5.3 Authorization - 인가 및 접근 제어

| Test ID | Target | 테스트 시나리오 | 예상 결과 | 실제 관찰 결과 | 현재 상태 |
|---|---|---|---|---|
| AUTHZ-001 | Recipe API | 다른 사용자의 memberId를 전달하여 레시피 조회 | 타 사용자 비공개 데이터 접근 차단 | 인증 구조 개선으로 memberId 파라미터 삭제, 서버단 토큰에서 추출 방식으로 개선 | Pass |
| AUTHZ-002 | Recipe API | 다른 사용자 소유의 Recipe ID로 상세 조회 | 소유권에 따른 접근 제한 | Pass |
| AUTHZ-003 | Recipe API | 다른 사용자 소유의 Recipe ID로 삭제 시도 | 소유권 검증 및 삭제 차단 | Pass |
| AUTHZ-004 | Dashboard API | 일반 사용자 계정으로 관리자 정보 조회 | 관리자 권한이 필요한 정보에 대한 접근 차단 | Not Tested |

### 5.4 Input Validation - 입력값 검증

| Test ID | Target | 테스트 시나리오 | 예상 결과 | 실제 관찰 결과 | 현재 상태 |
|---|---|---|---|---|
| INPUT-001 | Member API | 회원가입 시 필수 입력값 누락 또는 잘못된 형식 전달 | 서버 측 입력값 검증 및 요청 거부 | Pass |
| INPUT-002 | Bean API | 검색 키워드에 특수문자 및 SQL 구문 형태의 문자열 입력 | SQL Injection 방지 및 안전한 검색 처리 | Pass |
| INPUT-003 | Bean API | 검색 키워드에 UNION SELECT 관련 SQL 구문 형태의 문자열 입력 | UNION SELECT 베이스의 SQL Injection 방지 및 안전한 검색 처리 | Pass |
| INPUT-004 | Recipe API | 레시피 작성 및 수정 시 비정상적인 입력값 전달 | 입력값 검증 및 안전한 데이터 처리 | Not Tested |

### 5.5 Error Handling - 오류 처리

| Test ID | Target | 테스트 시나리오 | 예상 결과 | 실제 관찰 결과 | 현재 상태 |
|---|---|---|---|---|
| ERROR-001 | Common API | 잘못된 요청 또는 존재하지 않는 리소스 접근 | 적절한 HTTP 상태 코드 반환 및 내부 예외 정보 비노출 | Not Tested |

### 5.6 테스트 수행 및 증거 관리

각 테스트는 다음 절차에 따라 수행한다.

1. 테스트 대상 API와 요청 조건 확인
2. Burp Suite 또는 Postman을 이용한 HTTP 요청 전송
3. 서버 응답 코드 및 응답 데이터 확인
4. 기대한 보안 동작과 실제 결과 비교
5. 요청, 응답 및 테스트 결과 저장
6. 취약점이 확인된 경우 Finding 보고서 작성

테스트 결과는 다음 상태로 관리한다.

| Status | Description |
|---|---|
| Not Tested | 테스트 미실시 |
| Pass | 기대한 보안 동작 확인 |
| Fail | 기대한 보안 동작을 충족하지 못함 |
| Needs Review | 추가 검증 필요 |
| Not Applicable | 테스트 대상에 적용되지 않음 |

실제 취약점으로 확인되지 않은 테스트는 Findings에 등록하지 않는다. 정상적으로 통과한 테스트와 실패한 테스트의 요청 및 응답 증거는 Evidence에 보관한다.

## 6. 증거 수집

분석 및 테스트 과정에서 확보한 증거는 `evidence/` 디렉터리에 저장한다.

| Evidence Type | Description | Storage Location |
|---|---|---|
| Source Code | Controller 및 Service 코드 | evidence/ |
| Configuration | SecurityConfig, application.yml 등 | evidence/ |
| HTTP Request | Burp Suite 요청 데이터 | evidence/requests/ |
| HTTP Response | API 응답 데이터 | evidence/requests/ |
| Screenshots | 테스트 화면 및 결과 | evidence/screenshots/ |
| Logs | Spring Boot 및 Nginx 로그 | evidence/logs/ |
| Test Results | 테스트 결과 및 비교 자료 | evidence/test-results/ |

증거 자료에 포함된 JWT, 비밀번호, 개인정보 및 기타 인증 정보는 저장 전에 마스킹한다.

## 7. 분석의 한계점

본 문서는 Controller 및 관련 소스 코드에서 확인한 API 구조를 기반으로 작성한다.

다음 항목은 추가적인 소스 코드 분석 또는 동적 테스트가 필요하다.

- Service 계층의 실제 데이터 처리 로직
- Repository 및 SQL 쿼리 처리 방식
- Spring Security의 전체 URL 접근 제어 정책
- 사용자별 리소스 소유권 검증
- 실제 API 응답에 포함되는 데이터
- 배포 환경에서의 외부 접근 가능 여부

잠재적인 공격 표면은 실제 취약점과 동일한 의미가 아니며, 취약점 판정은 재현 결과와 보안 영향을 근거로 수행한다.

## 8. 결론
CoffeeWriter의 주요 Controller를 기준으로 API 요청 및 응답 구조와 잠재적인 공격 표면을 식별하였다.

특히 사용자별 리소스 접근이 발생하는 Recipe API와 사용자 인증 정보를 처리하는 Auth API는 우선적인 검증 대상으로 분류하였다.

향후 각 API에 대해 인증, 인가, 입력값 검증, 데이터 노출 여부를 동적으로 테스트하고, 검증된 결과는 `findings/`에 개별 취약점 보고서로 기록한다.

실제 수정 사항과 재검증 결과는 `remediation/`에 별도로 관리한다.