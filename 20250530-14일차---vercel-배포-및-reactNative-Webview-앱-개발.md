## Vercel 배포
[배포링크](https://jang-assistant.vercel.app/)
vercel배포는 정말 쉽다..

## ReactNative Webview
곰곰히 생각을 해보니, 모바일 앱 기반으로 UI가 설계되어있는데, 사용자들에게 링크로 홍보하는 것이 조금 아쉬웠다.

찾아보니까, react-native로 구현하지 않아도 웹뷰 형태로 앱을 배포할 수 있는 방법이 있었다.

# 📱 Next.js 웹앱을 Expo + React Native로 앱스토어에 배포하는 전체 과정

Next.js로 만든 웹앱을 모바일 앱 형태로 포장하여 **iOS App Store**와 **Android Play Store**에 배포하는 전체 과정을 설명합니다.  
이 방법은 `Expo`와 `React Native WebView`를 활용하여 하이브리드 앱을 만드는 방식입니다.

---

## 📦 1. Next.js 웹앱 배포

Next.js 웹앱을 배포하여 공개 URL을 확보합니다.  
[Vercel](https://vercel.com), [Netlify](https://www.netlify.com), Cloudflare Pages 등을 사용할 수 있습니다.

예시:

```
https://my-nextjs-app.vercel.app
```

이 URL을 모바일 앱 내부의 WebView에서 사용할 예정입니다.

---

## ⚙️ 2. Expo 프로젝트 생성

Expo CLI를 사용해 React Native 프로젝트를 생성합니다.

```bash
npx create-expo-app my-webview-app
cd my-webview-app
```

---

## 🌐 3. WebView 설치 및 적용

WebView는 웹 페이지를 앱 내에 띄우기 위해 필요합니다.

```bash
npx expo install react-native-webview
```

설치 후, `App.js` 또는 `App.tsx` 파일을 다음과 같이 수정합니다:

```jsx
import React from 'react';
import { WebView } from 'react-native-webview';

export default function App() {
  return (
    <WebView
      source={{ uri: 'https://my-nextjs-app.vercel.app' }}
      startInLoadingState={true}
    />
  );
}
```

> `uri`는 배포된 Next.js 웹앱 주소로 변경하세요.

---

## 📱 4. 앱 테스트

### 🔍 Expo Go 앱으로 테스트

```bash
npx expo start
```

- 터미널에 QR 코드가 표시됩니다.
- 스마트폰에서 **Expo Go** 앱을 설치하고 QR 코드를 스캔합니다.

> Expo Go는 앱 설치 없이 실기기 테스트가 가능하게 해주는 앱입니다.

### 🧪 에뮬레이터 테스트

- Android:

```bash
npx expo start --android
```

- iOS (Mac 전용):

```bash
npx expo start --ios
```

### 🌍 웹 테스트 (제한적)

```bash
npx expo start --web
```

> WebView는 웹 환경에서 완전히 동작하지 않을 수 있습니다.

---

## 🏗️ 5. EAS(Build)로 앱 빌드

Expo의 EAS(Build) 시스템으로 실제 앱스토어에 업로드 가능한 `.aab`(Android) 또는 `.ipa`(iOS) 파일을 생성합니다.

### 📌 EAS 초기 설정

```bash
npx expo install expo-dev-client
npx eas build:configure
```

`eas.json` 파일이 생성됩니다.

### 📦 Android 앱 빌드

```bash
npx eas build -p android
```

- 빌드 완료 후 `.aab` 파일을 다운로드해 **Google Play Console**에 업로드할 수 있습니다.

### 📦 iOS 앱 빌드

```bash
npx eas build -p ios
```

- 빌드 완료 후 `.ipa` 파일이 제공되며, **App Store Connect**를 통해 업로드합니다.
- Apple Developer 계정 필요

---

## 🚀 6. 앱 등록 및 배포

### 📤 Google Play 등록 절차

1. [Google Play Console](https://play.google.com/console) 접속
2. 새 앱 생성
3. `.aab` 파일 업로드
4. 앱 정보 및 콘텐츠 등 입력
5. 정책 동의 및 심사 요청 → 배포

### 📤 Apple App Store 등록 절차

1. [App Store Connect](https://appstoreconnect.apple.com) 접속
2. 새 앱 생성
3. `.ipa` 파일을 **Transporter 앱**으로 업로드
4. 앱 정보, 스크린샷, 정책 입력
5. 심사 요청 → 승인 후 배포

> [Transporter 앱 다운로드](https://apps.apple.com/app/transporter/id1450874784)

---

## ⚠️ 7. 주의사항 및 팁

- App Store는 WebView만 사용하는 앱을 **리젝**할 가능성이 있습니다.
  - 카메라, 위치, 푸시 알림 등의 네이티브 기능 일부 추가 시 통과 확률 증가
- 앱 이름, 아이콘, 스플래시 화면 등은 `app.json` 또는 `app.config.js`에서 설정
- UX 향상을 위한 로딩 상태 및 에러 처리 예시:

```jsx
<WebView
  source={{ uri: 'https://my-nextjs-app.vercel.app' }}
  startInLoadingState={true}
  renderLoading={() => <ActivityIndicator size="large" />}
  renderError={() => <Text>페이지를 불러올 수 없습니다.</Text>}
/>
```

---

## ✅ 요약

| 단계 | 설명 |
|------|------|
| 1 | Next.js 웹앱 배포 (Vercel 등) |
| 2 | Expo 프로젝트 생성 |
| 3 | WebView로 웹앱 감싸기 |
| 4 | Expo Go 또는 에뮬레이터로 테스트 |
| 5 | EAS(Build)로 `.aab` 또는 `.ipa` 파일 생성 |
| 6 | 앱스토어에 앱 등록 및 심사 요청 |
| 7 | 네이티브 기능 추가로 리젝 방지, UX 향상 고려 |

---

## 📚 참고 자료

- [Expo 공식 문서](https://docs.expo.dev/)
- [EAS Build 가이드](https://docs.expo.dev/build/introduction/)
- [React Native WebView](https://github.com/react-native-webview/react-native-webview)
- [Google Play Console](https://play.google.com/console)
- [App Store Connect](https://appstoreconnect.apple.com)
- [Transporter 앱 (iOS 파일 업로드)](https://apps.apple.com/app/transporter/id1450874784)
