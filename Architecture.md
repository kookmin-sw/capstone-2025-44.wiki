# 🏗️ EUM Frontend 아키텍처

EUM Frontend는 현대적인 React 기반 아키텍처로 구성되어 있습니다.

---

## ⚙️ 기술 스택

| 범주             | 기술 스택                                   |
|------------------|---------------------------------------------|
| **프론트엔드**   | React, TypeScript                           |
| **라우팅**       | React Router DOM                            |
| **스타일링**     | Styled Components                           |
| **상태 관리**    | Recoil, React Query                         |
| **API 통신**     | Axios, StompJS (WebSocket)                  |
| **인증**         | OAuth (Google, Kakao)                       |
| **PWA**          | Service Worker, Web Manifest                |
| **푸시 알림**    | Firebase Cloud Messaging                    |
| **UI 컴포넌트**  | Swiper, Framer Motion                       |
| **개발 도구**    | CRACO, ESLint, Prettier                     |

---

## 📁 디렉토리 구조

```plaintext
src/
├── assets/          // 아이콘 등의 정적 자산
├── components/      // 재사용 가능한 UI 컴포넌트
│   ├── common/      // 공통 컴포넌트
│   ├── input/       // 입력 관련 컴포넌트
│   └── modal/       // 모달 및 바텀 시트 컴포넌트
├── pages/           // 페이지 컴포넌트
├── routes/          // 라우팅 설정
├── services/        // API 통신 및 서비스 로직
├── states/          // 상태 관리 (Recoil 등)
├── utils/           // 유틸리티 함수
└── index.tsx        // 앱 진입점
```

---

## 🔗 관련 문서

- [Overview](Overview)

---

## 💾 관련 소스 파일

- [`src/routes/index.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/routes/index.tsx)
- [`src/index.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/index.tsx)
- [`craco.config.js`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/craco.config.js)
- [`package.json`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/package.json)
- [`.eslintrc.cjs`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/.eslintrc.cjs)