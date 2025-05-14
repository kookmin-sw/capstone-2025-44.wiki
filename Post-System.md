# 📝 EUM Frontend - 게시글 시스템

TimePay에서 핵심 기능 중 하나인 **게시글 시스템 (Post System)**은 사용자가 도움을 요청하거나 지원할 수 있도록 합니다.

---

## 📌 주요 기능

- 도움 요청 게시글 작성
- 게시글 목록 조회
- 상세 게시글 보기
- 게시글에 대한 지원하기
- 필터링 및 정렬

---

## 🧱 구현 방식 요약

- **컴포넌트 기반 구조**
  - `PostList`, `PostCard`, `PostDetail`, `PostForm` 등
- **상태 관리**
  - React Query로 게시글 목록 및 상세 정보 fetch
  - Recoil로 선택된 게시글 상태 관리
- **라우팅**
  - `/posts` – 게시글 목록
  - `/posts/:id` – 게시글 상세 보기
  - `/posts/new` – 게시글 작성

---

## 💾 관련 소스 파일

- [`src/pages/posts/index.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/posts/index.tsx)
- [`src/pages/posts/[id].tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/posts/[id].tsx)
- [`src/components/post/PostCard.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/components/post/PostCard.tsx)
- [`src/services/postService.ts`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/services/postService.ts)
