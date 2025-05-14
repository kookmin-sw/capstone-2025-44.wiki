# 🚀 Progressive Web App Features

**타임페이**는 웹 앱이지만, 네이티브 앱과 유사한 사용자 경험을 제공하기 위해 다양한 PWA 기능을 구현하였습니다.

---

## Relevant Source Files

- [public/manifest.json](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/manifest.json)
- [public/pwabuilder-sw.js](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/pwabuilder-sw.js)
- [public/firebase-messaging-sw.js](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/firebase-messaging-sw.js)
- [public/.well-known/assetlinks.json](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/.well-known/assetlinks.json)
- [public/index.html](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/index.html)
- [public/offline.html](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/offline.html)
- [src/api/fcm-api.tsx](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/api/fcm-api.tsx)
- [src/hooks/queries/usePostFcmToken.ts](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/hooks/queries/usePostFcmToken.ts)
- [src/recoil/atoms/fcm-token-state.ts](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/recoil/atoms/fcm-token-state.ts)

---

## 1. 시스템 개요

타임페이는 다음과 같은 PWA 기능을 통해 네이티브 앱과 유사한 사용자 경험을 제공합니다:

- 웹 앱 매니페스트를 통한 앱 설치 지원  
- 서비스 워커를 통한 오프라인 지원 및 캐싱  
- 푸시 알림을 통한 사용자 재참여 유도  
- Android 플랫폼과의 통합을 위한 Digital Asset Links 구현  

---

## 2. 웹 앱 매니페스트 (Web App Manifest)

`manifest.json` 파일은 앱의 메타데이터를 정의하여, 사용자가 홈 화면에 앱을 설치하고 실행할 수 있도록 지원합니다.

### 주요 속성

| 속성             | 값                   | 설명                             |
|------------------|----------------------|----------------------------------|
| `short_name`     | "타임페이"           | 앱 아이콘 아래에 표시될 이름     |
| `name`           | "타임페이"           | 전체 앱 이름                     |
| `description`    | "동네 주민들과 도움을 주고 받아요" | 앱의 간단한 설명                |
| `start_url`      | "/"                  | 앱 실행 시 시작할 URL            |
| `display`        | "standalone"         | 브라우저 UI 없이 전체 화면 표시  |
| `theme_color`    | "#253659"            | 앱의 테마 색상                   |
| `background_color` | "#ffffff"          | 앱 로딩 시 배경 색상             |
| `orientation`    | "portrait-primary"   | 기본 화면 방향                   |
| `icons`          | 다양한 크기의 아이콘 | 앱 아이콘으로 사용될 이미지들    |
| `screenshots`    | 여러 이미지          | 앱 스토어에 표시될 스크린샷들    |

또한, Android의 적응형 아이콘을 위한 maskable 아이콘과 iOS 지원을 위한 특정 아이콘도 포함되어 있습니다.

**Sources:**

- [public/manifest.json](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/manifest.json)
- [public/index.html](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/index.html)

---

## 3. 서비스 워커 구현 (Service Worker Implementation)

서비스 워커는 오프라인 기능, 리소스 캐싱, 백그라운드 처리를 지원합니다. 타임페이는 Workbox 라이브러리를 기반으로 한 서비스 워커를 사용합니다.

### 서비스 워커 생명주기

1. **설치 과정**: 설치 시 오프라인 대체 페이지를 캐시에 저장합니다.  
2. **네비게이션 프리로드**: 온라인 상태에서 초기 페이지 로딩을 빠르게 합니다.  
3. **페치 처리**: 네비게이션 요청을 가로채고 오프라인 대체 페이지를 제공합니다.  
4. **캐시 관리**: Workbox를 사용하여 효율적인 캐시 관리를 수행합니다.  

**Sources:**

- [public/pwabuilder-sw.js](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/pwabuilder-sw.js)
- [public/index.html](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/index.html)
- [public/offline.html](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/offline.html)

---

## 4. 모바일 통합 (Mobile Integration)

타임페이는 Android 플랫폼과의 통합을 위해 Digital Asset Links 프로토콜을 구현하여 Trusted Web Activity (TWA) 기능을 지원합니다.

### Android 앱 통합

`assetlinks.json` 파일은 웹 앱과 Android 패키지 간의 신뢰할 수 있는 연결을 설정합니다. 이를 통해:

1. **딥 링크**: Android 인텐트를 통해 PWA에서 콘텐츠를 직접 열 수 있습니다.  
2. **TWA 구현**: PWA를 Google Play 스토어 앱으로 패키징할 수 있습니다.  
3. **앱 인증**: SHA256 인증서를 사용하여 연결을 검증합니다.  

**Sources:**

- [public/.well-known/assetlinks.json](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/.well-known/assetlinks.json)

---

## 5. 푸시 알림 (Push Notifications)

타임페이는 Firebase Cloud Messaging (FCM)을 사용하여 푸시 알림을 구현합니다.

### 주요 구성 요소

- **FCM API 연동**: `fcm-api.tsx`를 통해 백엔드와 통신합니다.  
- **FCM 토큰 관리**: `usePostFcmToken.ts` 훅과 `fcm-token-state.ts` 아톰을 사용하여 토큰을 관리합니다.  
- **서비스 워커**: `firebase-messaging-sw.js`를 통해 백그라운드에서 알림을 처리합니다.  

**Sources:**

- [src/api/fcm-api.tsx](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/api/fcm-api.tsx)
- [src/hooks/queries/usePostFcmToken.ts](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/hooks/queries/usePostFcmToken.ts)
- [src/recoil/atoms/fcm-token-state.ts](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/recoil/atoms/fcm-token-state.ts)
- [public/firebase-messaging-sw.js](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/public/firebase-messaging-sw.js)

---

## 6. 요약

타임페이의 PWA 구현은 다음과 같은 기능을 포함합니다:

- 📲 **앱 설치 지원**: 웹 앱 매니페스트를 통한 홈 화면 설치  
- 📶 **오프라인 지원**: 서비스 워커를 통한 오프라인 기능 제공  
- 🔔 **푸시 알림**: FCM을 통한 실시간 알림 수신  
- 🤝 **모바일 통합**: Android 플랫폼과의 깊은 통합을 위한 Digital Asset Links 구현  

이러한 기능들은 타임페이를 네이티브 앱과 유사한 사용자 경험을 제공하는 강력한 웹 애플리케이션으로 만들어줍니다.
