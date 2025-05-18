
# 🧪 Timepay 프로그램 로컬 실행 및 Android Studio 빌드 가이드

## 📦 로컬에서 Timepay 프로그램 실행하기

### 1. 프로젝트 디렉토리 이동

```bash
cd capstone-2025-44-master/frontEnd
```

### 2. 로컬 실행 또는 빌드 시 CRACO 오류 발생

```
npm start
# 또는
npm run build
```

실행 시 아래와 같은 CRACO 관련 오류가 발생할 수 있습니다.  
![CRACO 오류 스크린샷](https://github.com/user-attachments/assets/708dd34c-f1f0-4560-bdf4-5e44b0fa1d8c)

### ✅ 해결 방법

CRACO를 아래 명령어로 설치합니다.

```bash
npm install @craco/craco --save-dev
# 또는
yarn add @craco/craco -D
```
![craco설치](https://github.com/user-attachments/assets/5f418f9c-3b4f-4792-9e70-a2710149cbb0)

설치가 완료되면 다음 명령어로 개발 서버를 실행할 수 있습니다.

```bash
npm start
```

정상적으로 실행되면 `http://localhost:3000` 에서 다음과 같은 화면을 볼 수 있습니다. 
 
![host3000](https://github.com/user-attachments/assets/eb85b646-6fa2-403e-938c-d2fd4982cf4a)



---

## 📱 Timepay 앱 Android Studio에서 빌드하기

### 1. 웹 애플리케이션 빌드

```bash
npm run build
```

### 2. Capacitor 설치

```bash
npm install @capacitor/core @capacitor/cli
npm install @capacitor/android
```

### 3. Capacitor 초기 설정

```bash
npx cap init
```

실행 시 다음과 같은 질문이 주어집니다:

- **App name?** → 예: `TimePay`
- **App ID?** → 예: `com.timepay.app`

![capacitor init](https://github.com/user-attachments/assets/2aa2b4ef-c914-42f6-b7c5-2652e2b88348)

### 4. Android 플랫폼 추가

```bash
npx cap add android
```

이 명령어를 실행하면 `android/` 디렉토리가 생성됩니다.

### 5. 빌드 결과 복사

```bash
npx cap copy
```

> `build/` 디렉토리의 웹 결과물이 네이티브 Android 프로젝트로 복사됩니다.

### 6. Android Studio에서 열기

```bash
npx cap open android
```

Android Studio가 실행되며, 프로젝트가 자동으로 열립니다.


---

## 📲 휴대폰에서 앱 실행 테스트

- USB로 휴대폰을 연결
- **휴대폰에서 개발자 모드 활성화** 및 **USB 디버깅 허용**
- Android Studio에서 에뮬레이터 또는 실제 기기 선택 후 실행

![Android Studio](https://github.com/user-attachments/assets/cd90cbd2-773f-49ec-87d1-ed909471d3d9)


---

