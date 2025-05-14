# 💬 Chat 시스템

타임페이는 지원자와 게시글 작성자 간의 **실시간 채팅**을 제공합니다.

---

## 🔥 주요 기능

- 1:1 실시간 채팅
- WebSocket 기반의 메시지 송수신
- 채팅방 목록, 메시지 목록, 입력창 UI
- 읽음 처리 및 메시지 상태 표시

---

## 🧱 구현 방식

- **StompJS + WebSocket**
  - 서버와의 양방향 통신 유지
- **채팅 컴포넌트**
  - `ChatRoomList`, `ChatWindow`, `MessageBubble`, `MessageInput` 등
- **상태 관리**
  - 채팅방 목록 및 메시지 → React Query
  - 현재 채팅방 상태 → Recoil

---

## 📂 주요 경로

- `/chats` – 채팅방 목록
- `/chats/:roomId` – 특정 채팅방

---

## 💾 관련 소스 파일

- [`src/pages/chats/index.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/chats/index.tsx)
- [`src/services/chatService.ts`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/services/chatService.ts)
- [`src/components/chat/MessageBubble.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/components/chat/MessageBubble.tsx)
- [`src/components/chat/MessageInput.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/components/chat/MessageInput.tsx)