# 🏗️ 타임페이 아키텍처

타임페이는 현대적인 React 기반 아키텍처로 구성되어 있습니다.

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
├── assets/       # 아이콘 등의 정적 에셋
├── components/   # 재사용 가능한 UI 컴포넌트
│   ├── common/   # 공통 UI 요소
│   ├── layout/   # 레이아웃 컴포넌트
│   └── login/    # 인증 관련 컴포넌트
├── lib/          # 유틸리티 라이브러리
├── pages/        # 애플리케이션 페이지
│   ├── chat/     # 채팅 시스템 페이지
│   ├── login/    # 로그인 관련 페이지
│   ├── mypage/   # 마이페이지 및 사용자 정보 페이지
│   ├── post/     # 게시글 시스템 페이지
│   └── posting/  # 게시글 작성 플로우
├── routes/       # 애플리케이션 라우팅 설정
├── style/        # 전역 스타일 정의
└── utils/        # 유틸리티 함수 모음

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