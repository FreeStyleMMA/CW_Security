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
- JWT 발급 및 Cookie 보안 속성 확인
- 인증 사용자 정보 응답에 불필요한 정보가 포함되는지 확인

**잠재적 공격 표면**

- Brute Force
- Credential Stuffing
- Authentication Bypass
- JWT Validation Issues
- Cookie Security Misconfiguration
- Sensitive Information Exposure

### 3.2 MemberController

**Base Path:** `/api/members`

| Method | Endpoint | Input | Response | Main Function |
|---|---|---|---|---|
| POST | `/api/members/register` | SignupRequestDTO | ResponseEntity | 회원가입 |

**Security Analysis**

- 회원가입 입력값 검증
- 이메일 및 계정 중복 확인
- 비밀번호 저장 방식
- 사용자 권한(Role) 초기 설정
- 사용자 입력값의 DB 전달 과정 확인

**Potential Attack Surface**

- Improper Input Validation
- Weak Password Policy
- Mass Assignment
- SQL Injection
- Sensitive Information Exposure

### 3.3 RecipeController

**Base Path:** `/api/recipe`

| Method | Endpoint | Input | Response | Main Function |
|---|---|---|---|---|
| POST | `/api/recipe/write` | RecipeDTO | ResponseEntity | 레시피 등록 |
| GET | `/api/recipe/getRecipes` | memberId (RequestParam) | List<RecipeDTO> | 사용자별 레시피 조회 |
| GET | `/api/recipe/{id}` | id (PathVariable) | RecipeDTO | 레시피 상세 조회 |
| PUT | `/api/recipe/{id}` | id, RecipeDTO | RecipeDTO | 레시피 수정 |
| DELETE | `/api/recipe/{id}` | id (PathVariable) | ResponseEntity | 레시피 삭제 |

**Security Analysis**

- `memberId` 요청값과 인증된 사용자 식별 정보의 관계 확인
- 레시피 조회 시 공개 범위 및 소유권 검증 확인
- 수정 및 삭제 요청에서 리소스 소유권 확인
- RecipeDTO의 입력 필드가 서버에서 적절하게 제한되는지 확인
- 반환 데이터에 작성자 개인정보 등 불필요한 정보가 포함되는지 확인

**Potential Attack Surface**

- IDOR / BOLA
- Broken Access Control
- Mass Assignment
- Improper Input Validation
- Stored XSS (사용자 입력값이 화면에 출력되는 경우)
- Unauthorized Data Modification

### 3.4 BeanController

**Base Path:** `/api/beans`

| Method | Endpoint | Input | Response | Main Function |
|---|---|---|---|---|
| POST | `/api/beans` | BeanDTO | BeanDTO | 원두 정보 등록 |
| GET | `/api/beans` | keyword (Optional) | List<BeanDTO> | 원두 목록 조회 |
| GET | `/api/beans/{id}` | id (PathVariable) | BeanDTO | 원두 상세 조회 |
| PUT | `/api/beans/{id}` | id, BeanDTO | BeanDTO | 원두 정보 수정 |
| DELETE | `/api/beans/{id}` | id (PathVariable) | ResponseEntity | 원두 정보 삭제 |

**Security Analysis**

- 원두 등록 및 수정 권한 확인
- PathVariable의 식별자 검증
- 검색 키워드에 대한 입력값 검증
- BeanDTO의 검증 및 DB 처리 과정 확인
- 원두 정보의 공개 범위 및 수정 권한 확인

**Potential Attack Surface**

- IDOR / BOLA
- SQL Injection
- Stored XSS
- Improper Input Validation
- Unauthorized Data Modification

### 3.5 RoasteryController

**Base Path:** `/api/roasteries`

| Method | Endpoint | Input | Response | Main Function |
|---|---|---|---|---|
| POST | `/api/roasteries` | RoasteryDTO | RoasteryDTO | 로스터리 등록 |
| GET | `/api/roasteries` | keyword (Optional) | List<RoasteryDTO> | 로스터리 목록 조회 |
| GET | `/api/roasteries/{id}` | id (PathVariable) | RoasteryDTO | 로스터리 상세 조회 |
| PUT | `/api/roasteries/{id}` | id, RoasteryDTO | RoasteryDTO | 로스터리 수정 |
| DELETE | `/api/roasteries/{id}` | id (PathVariable) | ResponseEntity | 로스터리 삭제 |

**Security Analysis**

- 로스터리 등록 및 수정 권한 확인
- 식별자 기반 데이터 접근 제어 확인
- 검색 키워드 처리 과정 확인
- DTO 입력값 검증 및 응답 데이터 확인

**Potential Attack Surface**

- Broken Access Control
- SQL Injection
- Stored XSS
- Improper Input Validation
- Unauthorized Data Modification

### 3.6 CoffeeOriginController

**Base Path:** `/api/coffee-origins`

| Method | Endpoint | Input | Response | Main Function |
|---|---|---|---|---|
| POST | `/api/coffee-origins` | 확인 필요 | 확인 필요 | 원산지 등록 |
| GET | `/api/coffee-origins` | 확인 필요 | 확인 필요 | 원산지 목록 조회 |
| GET | `/api/coffee-origins/{id}` | id (PathVariable) | 확인 필요 | 원산지 상세 조회 |
| GET | `/api/coffee-origins/options` | 확인 필요 | 확인 필요 | 선택 옵션 조회 |
| PUT | `/api/coffee-origins/{id}` | 확인 필요 | 확인 필요 | 원산지 수정 |

**Security Analysis**

- Controller 및 DTO의 실제 파라미터 확인
- 등록 및 수정 권한 확인
- 식별자 기반 데이터 조회 및 변경 과정 확인
- 응답 데이터의 불필요한 정보 포함 여부 확인

**Potential Attack Surface**

- Broken Access Control
- Improper Input Validation
- SQL Injection
- Mass Assignment

※ 실제 파라미터와 반환 타입은 Controller 소스 코드를 확인한 후 갱신한다.

### 3.7 DashBoardController

**Base Path:** `/api/dashboard`

| Method | Endpoint | Input | Response | Main Function |
|---|---|---|---|---|
| GET | `/api/dashboard/overview` | 확인 필요 | 확인 필요 | 대시보드 요약 정보 |
| GET | `/api/dashboard/recent-records` | 확인 필요 | 확인 필요 | 최근 활동 정보 |

**Security Analysis**

- 대시보드 정보의 사용자별 분리 여부
- 관리자 전용 정보 포함 여부
- 최근 활동 데이터에 다른 사용자의 정보가 포함되는지 확인
- 응답 데이터에 개인정보 및 내부 정보가 포함되는지 확인

**Potential Attack Surface**

- Broken Access Control
- IDOR / BOLA
- Sensitive Information Exposure
- Excessive Data Exposure

## 4. Common Attack Surface

API 전반에서 공통적으로 검토할 보안 항목은 다음과 같다.

| Category | Analysis Target | Related Security Risk |
|---|---|---|
| Authentication | JWT 및 Cookie 인증 처리 | Authentication Bypass |
| Authorization | 사용자 및 관리자 권한 검증 | Broken Access Control |
| Input Validation | RequestBody, RequestParam, PathVariable | Injection, Improper Input Validation |
| Data Exposure | API Response 및 DTO | Sensitive Information Exposure |
| Resource Ownership | 사용자별 데이터 접근 | IDOR / BOLA |
| Session Management | JWT 만료 및 Cookie 설정 | Session Management Issues |
| Error Handling | 예외 메시지 및 오류 응답 | Information Disclosure |
| HTTP Configuration | CORS, CSRF, Security Headers | Security Misconfiguration |

## 5. Dynamic Security Test Candidates

아래 항목은 실제 취약점으로 확정된 사항이 아니라, 소스 코드 분석을 통해 도출한 테스트 후보이다.

| Test ID | Target | Test Scenario | Expected Security Behavior | Status |
|---|---|---|---|---|
| API-001 | Recipe API | 비로그인 상태에서 비공개 데이터 조회 | 인증 또는 접근 거부 | Not Tested |
| API-002 | Recipe API | 다른 사용자의 memberId 전달 | 타 사용자 비공개 데이터 접근 차단 | Not Tested |
| API-003 | Recipe API | 다른 사용자의 Recipe ID로 수정 시도 | 소유권 검증 및 접근 거부 | Not Tested |
| API-004 | Recipe API | 다른 사용자의 Recipe ID로 삭제 시도 | 소유권 검증 및 접근 거부 | Not Tested |
| API-005 | Bean API | 비정상적인 PathVariable 전달 | 적절한 오류 처리 | Not Tested |
| API-006 | Bean API | 검색 키워드에 특수문자 입력 | 안전한 입력 처리 | Not Tested |
| API-007 | Member API | 회원가입 시 비정상적인 입력값 전달 | 서버 측 검증 수행 | Not Tested |
| API-008 | Dashboard API | 일반 사용자로 관리자 정보 조회 | 권한에 따른 접근 제한 | Not Tested |
| API-009 | Auth API | 잘못되거나 만료된 JWT 전달 | 인증 실패 처리 | Not Tested |
| API-010 | Common API | 오류 상황에서 내부 예외 정보 노출 확인 | 민감한 내부 정보 비노출 | Not Tested |

## 6. Evidence Collection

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

## 7. Analysis Limitations

본 문서는 Controller 및 관련 소스 코드에서 확인한 API 구조를 기반으로 작성한다.

다음 항목은 추가적인 소스 코드 분석 또는 동적 테스트가 필요하다.

- Service 계층의 실제 데이터 처리 로직
- Repository 및 SQL 쿼리 처리 방식
- Spring Security의 전체 URL 접근 제어 정책
- 사용자별 리소스 소유권 검증
- 실제 API 응답에 포함되는 데이터
- 배포 환경에서의 외부 접근 가능 여부

잠재적인 공격 표면은 실제 취약점과 동일한 의미가 아니며, 취약점 판정은 재현 결과와 보안 영향을 근거로 수행한다.

## 8. Conclusion

CoffeeWriter의 주요 Controller를 기준으로 API 요청 및 응답 구조와 잠재적인 공격 표면을 식별하였다.

특히 사용자별 리소스 접근이 발생하는 Recipe API와 사용자 인증 정보를 처리하는 Auth API는 우선적인 검증 대상으로 분류하였다.

향후 각 API에 대해 인증, 인가, 입력값 검증, 데이터 노출 여부를 동적으로 테스트하고, 검증된 결과는 `findings/`에 개별 취약점 보고서로 기록한다.

실제 수정 사항과 재검증 결과는 `remediation/`에 별도로 관리한다.