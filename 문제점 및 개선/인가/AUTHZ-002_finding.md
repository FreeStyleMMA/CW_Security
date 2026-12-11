# [AUTHZ-002] 예외처리 중 500 서버 에러 발생

## 1. 개요

| Item | 설명 |
|---|---|
| Finding ID | AUTHZ-002 |
| 카테고리 | 인증 |
| 위험도 |  Low  |
| 상태 | Resolved  |
| 발견일 | 2026-12-11 |

## 2. 목적

- 다른 소유권자의 데이터에 접근하려는 상황에서 500 에러가 나오는 이유를 확인하고 보안 대책을 수립하여야 한다.
- 발생 가능한 취약점 유형: IDOR

## 3. 조건

| Item | 설명 |
|---|---|
| 타겟 URL / API | /api/recipe/{id} |
| HTTP 메서드 | GET |
| 인증여부 | 필요 |
| 테스트 계정 | testuser2 |
| 테스트 환경 | 로컬 |

## 4. 테스트 시나리오

### 4.1 전제조건

- testuser1 소유의 레시피 자원이 있다.
- 일반 사용자 권한이자 소유자가 아닌 testuser2 계정을 이용해 testuser1의 자원에 접근을 시도한다.  
- 테스트 대상 자원: testuser1 소유의 id = 7 인 recipe

### 4.2 테스트 절차

1. testuser1 소유의 레시피 자원 1개를 확인한다 (id=7)
2. testuser2로 로그인 한다.
3. `/api/recourece/7` url로  GET 요청을 전송한다.
4. 응답을 확인하고 의도한 에러처리가 이루어지는지 확인한다. 

## 5. 기술 분석

### 5.1 어플리케이션 흐름

요청이 Controller, Service, Repository 등을 거쳐 처리되는 흐름을 작성한다.
1. 브라우저의 요청이 Security Filter Chain을 통과해 Controller를 통해 들어온다.
2. Controller는 인증된 토큰에서 memberPk를 추출하고 요청 자원의 id를 인자로 받는다. 
3. Service 로직에 memberPk와 요청 자원의 id가 인자로 전달된다. 
4. Service 로직은 자원의 식별인 id 인자로 Repository에서 자원을 조회한다. 
5. Service 로직은 조회된 자원의 memberPk와 토큰에서 추출한 memberPk를 비교한다.
6. 인증에 성공한 경우 Body에 JSON 응답을 반환한다. 
7. 인증에 실패하였지만 500 InterServerError가 반환되어 정상적인 로직의 처리가 되지 않았다. 

### 5.2 인증 분석

요청한 자원에서 추출한 memberPk와 브라우저가 제출한 JWT에서 추출한 memberPk를 비교한다. 
이 둘이 일치하는 경우에만 인증 성공 처리를 하며 통과하지 못하는 경우 401, 403, 404 등 의도한 에러를 반환해야 한다. 
하지만 500 에러가 발생하며 정상적인 인증 처리가 되지 않았음을 확인하였다. 



## 6. 테스트 결과

| 테스트 환경 | 예상 결과 | 실제 결과 |
|---|---|---|
| testuser2에서 testuser1 소유 자원 접근| 403 Forbidden 응답 | 500 Internal Server Error 응답 |

## 7. 발생 원인

- IllegalArgumentException 에러 처리의 사용.
- IllegalArgumentException는 일반적으로 전달된 인자가 유효범위를 벗어나는 경우 사용한다. 
- 이번 로직의 경우 두 조건을 비교하여 일치하지 않는 경우를 다루기 때문에 로직에서 예외처리를 하지 못하고 500 응답을 하였다. 

## 8. 보안 영향

발생 가능한 보안 영향을 작성한다.

- 기밀성 : 다른 사용자의 레시피 데이터 조회는 차단된 것으로 확인됨. 다만 오류 응답에 내부 정보가 노출될 가능성은 추가 점검 필요.
- 무결성 : 타 사용자 레시피의 수정·삭제 등 데이터 변경이 발생했다는 증거가 없음.
- 가용성 : 접근이 거부되는 상황에서 HTTP 500이 발생하여 정상적인 오류 응답 처리가 이루어지지 않음. 다만 서비스 전체의 가용성 저하나 장애가 확인된 것은 아님.

## 9. 보완 설계

### 9.1 개선 방향 
- 리소스 조회 실패 상황에 적합한 ResourceNotFoundException을 정의한다.
- @RestControllerAdvice를 활용하여 예외를 중앙에서 처리한다.
- 타 사용자의 리소스 접근과 존재하지 않는 리소스 요청에 동일한 HTTP 404 응답을 반환하여 리소스 존재 여부 노출을 최소화한다.
- 예상하지 못한 서버 오류는 내부 정보를 노출하지 않는 일반화된 HTTP 500 응답으로 처리한다.

### 9.2 소스코도 변경 사항 
RecipeService.java

기존 코드:
.orElseThrow(() ->
    new IllegalArgumentException("해당 레시피를 찾을 수 없습니다.")
);

변경 코드:
.orElseThrow(() ->
    new ResourceNotFoundException("레시피를 찾을 수 없습니다.")
);

## 10. 결론

기존에 IllegalArgumentException을 사용하고 있었다. 해당 예외는 일반적으로 전달된 인자가 유효하지 않은 경우 사용한다. 그러나 이번 로직은 입력값 자체의 유효성 문제가 아니라, 요청한 레시피와 현재 인증된 사용자의 소유 관계가 일치하지 않아 조회 결과가 없는 상황이었다. 
따라서 리소스를 찾을 수 없는 상황을 명확하게 표현하는 `ResourceNotFoundException`을 적용하는 것이 적절하다고 판단하였다.
커스텀 예외 처리기를 적용하여 ResourceNotFoundException 발생 시 HTTP 404 Not Found를 반환하도록 개선하였다. 타인 소유의 리소스에 대한 접근 요청과 존재하지 않는 리소스에 대한 요청을 동일하게 처리하여 외부에 리소스의 존재 여부가 노출되는 것을 최소화하였다.

## 11. 연관 문서

- Remediation Verification: