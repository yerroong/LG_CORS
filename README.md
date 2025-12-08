# 📘 LG U+ 유레카 부트캠프 – Web Security 정리 (Lesson 1~6 + JWT 실습 + bcryptjs 실습)

## 📂 개요

11/28 ~ 12/3 진행한 **웹 시큐리티(Web Security)** 수업 요약입니다.
**Lesson 1~6**까지만 보안 챕터로 구성하고,
**JWT 실습은 별도 섹션**으로 분리했습니다.

---

# 🔐 Lesson 1. Same-Origin Policy(SOP) & CORS 기본

### ✔ Same-Origin Policy

브라우저는 **도메인/포트/프로토콜이 동일한 경우만** 리소스 공유 허용
→ 웹 보안을 위한 기본 규칙

### ✔ CORS(Cross-Origin Resource Sharing)

다른 Origin 간 요청을 허용하기 위한 표준
서버에서 헤더로 허용해줘야 함

#### 주요 CORS 헤더

| 헤더                                 | 설명             |
| ---------------------------------- | -------------- |
| `Access-Control-Allow-Origin`      | 허용할 Origin     |
| `Access-Control-Allow-Methods`     | 허용 HTTP Method |
| `Access-Control-Allow-Headers`     | 허용할 요청 헤더      |
| `Access-Control-Allow-Credentials` | 쿠키/인증 정보 허용 여부 |


# 🔐 Lesson 2. Preflight Request

### ✔ Preflight란?

브라우저가 실제 요청을 보내기 전에 **OPTIONS 요청으로 먼저 확인**하는 과정

### ✔ Preflight가 발생하는 조건

* `GET/POST/HEAD` 외 메서드 사용
* Custom Header(Authorization 등) 존재
* JSON 등 특정 Content-Type 사용 시


# 🔐 Lesson 3. 쿠키 기반 인증

### ✔ 특징

* 브라우저가 자동으로 쿠키 포함
* `SameSite`, `Secure`, `HttpOnly` 속성 설정 중요
* CSRF 공격 취약 — 추가 방어 필요

### ✔ 쿠키 옵션

| 옵션         | 설명                 |
| ---------- | ------------------ |
| `HttpOnly` | JS에서 쿠키 접근 불가      |
| `Secure`   | HTTPS에서만 전송        |
| `SameSite` | Lax/Strict/None 설정 |


# 🔐 Lesson 4. CSRF 공격

### ✔ 정의

사용자의 **쿠키 인증을 악용**한 공격
타 웹사이트에서 자동 요청을 보내 피해 발생

### ✔ 방어 방법

* CSRF Token
* SameSite 쿠키
* Referer/Origin 체크


# 🔐 Lesson 5. XSS(Cross-Site Scripting)

### ✔ 정의

사용자 입력을 신뢰하여 **악성 스크립트가 실행되는 공격**

### ✔ 방어

* 입력 값 검증(Escape)
* CSP(Content-Security-Policy) 설정
* React 사용 시 자동 escape


# 🔐 Lesson 6. React 보안 실습

### ✔ 다룬 내용

* CORS 설정 예시
* Proxy 설정
* fetch 인증 요청 처리
* useEffect 시 **함수 선언 순서 문제 해결**
* 메모이제이션(useMemo, useCallback) 개념
* preflight 발생/미발생 상황 테스트

---

#  JWT 인증 실습 (12.3~4)

> 👉 **JWT는 레슨이 아니라, 완전 별도 실습으로 분리**

### ✔ JWT 특징

* 서버 세션 저장 불필요 (stateless)
* Header + Payload + Signature
* Access Token / Refresh Token 구조

### ✔ 실습 내용

* JWT 발급 API 만들기
* 프론트에서 localStorage 관리
* 만료 시간 체크
* Axios interceptor로 토큰 자동 갱신
* Logout 구현
