# 🔔 Push 알림 시스템

타임페이는 실시간 소통을 위한 **Firebase Cloud Messaging** 기반의 Push 알림을 제공합니다.

---

## 🚨 주요 기능

- 채팅 메시지 수신 알림
- 도움 요청 응답 알림
- 모바일 및 데스크탑 브라우저 지원

---

## 🔧 구현 방식

- Firebase SDK 등록
- 서비스 워커에 FCM 등록
- 토큰 발급 및 서버 연동
- 알림 클릭 시 해당 페이지로 이동 처리

---

## 💾 관련 소스 파일

- [`public/firebase-messaging-sw.js`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/firebase-messaging-sw.js)
- [`src/utils/firebase.ts`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/utils/firebase.ts)
