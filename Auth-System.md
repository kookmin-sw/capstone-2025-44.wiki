# 🔐 인증 시스템

타임페이에서는 Google, Kakao OAuth를 통한 **소셜 로그인**을 지원합니다.

---

## 🌐 주요 기능

- Google, Kakao 계정으로 로그인
- 로그인 성공 시 액세스 토큰 저장
- 사용자 정보 서버에 전송 및 등록
- 토큰 만료 및 자동 로그아웃 처리

---

## ⚙️ 구현 방식

- OAuth SDK 또는 REST 방식 로그인
- 액세스 토큰을 로컬 스토리지에 저장
- Axios 인터셉터로 인증 헤더 추가
- 로그인 여부에 따른 라우팅 분기 처리

---

## 💾 관련 소스 파일

- [`src/pages/login/index.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/login/index.tsx)
- [`src/services/authService.ts`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/services/authService.ts)
- [`src/states/userState.ts`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/states/userState.ts)
