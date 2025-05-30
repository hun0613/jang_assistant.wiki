## Vercel 배포
[배포링크](https://jang-assistant.vercel.app/)
vercel배포는 정말 쉽다..

## ReactNative Webview
곰곰히 생각을 해보니, 모바일 앱 기반으로 UI가 설계되어있는데, 사용자들에게 링크로 홍보하는 것이 조금 아쉬웠다.

찾아보니까, react-native로 구현하지 않아도 웹뷰 형태로 앱을 배포할 수 있는 방법이 있었다.

[앱 배포 방법](https://github.com/hun0613/jang_assistant/wiki/%EC%95%B1-%EB%B0%B0%ED%8F%AC-%EB%B0%A9%EB%B2%95)

그래서 일단 Native 앱 프로젝트를 하나 파서 WebView로 연결해놓은 상황이다.

```jsx
// app/_layout.tsx
import { DarkTheme, DefaultTheme, ThemeProvider } from "@react-navigation/native";
import { useFonts } from "expo-font";
import { StatusBar } from "expo-status-bar";
import "react-native-reanimated";

import { useColorScheme } from "@/hooks/useColorScheme";
import { Slot } from "expo-router";

export default function RootLayout() {
  const colorScheme = useColorScheme();
  const [loaded] = useFonts({
    SpaceMono: require("../assets/fonts/SpaceMono-Regular.ttf"),
  });

  if (!loaded) {
    // Async font loading only occurs in development.
    return null;
  }

  return (
    <ThemeProvider value={colorScheme === "dark" ? DarkTheme : DefaultTheme}>
      {/* <Stack>
        <Stack.Screen name='(tabs)' options={{ headerShown: false }} />
        <Stack.Screen name='+not-found' />
      </Stack> */}
      <Slot />
      <StatusBar />
    </ThemeProvider>
  );
}
```


```jsx
// app/index.tsx
import { SafeAreaView } from "react-native-safe-area-context";
import WebView from "react-native-webview";

export default function HomeScreen() {
  return (
    <SafeAreaView style={{ flex: 1 }} edges={["top", "left", "right", "bottom"]}>
      <WebView source={{ uri: "https://jang-assistant.vercel.app/" }} style={{ flex: 1 }} />
    </SafeAreaView>
  );
}

```

지금은 따로 프로젝트가 생성되어있는데, 모노레포 환경으로 만들어도 될 것 같다는 생각이 든다.


## PopupAtom
popupAtom내에 popupActionWrapper 라는 아톰을 하나더 추가해줬다.

모달의 버튼 부분에 2개 이상의 버튼이 들어왔을 때, 그 gap의 크기는 모든 모달이 동일하기 때문에 Atom으로 만들어서 재사용하는 것이 더 효율적이라고 판단했다.

## ProgressBarAtom
프로그레스바는 장보기 시작 알림 모달과 장보기 페이지에서 비슷한 형태로 쓰인다.

그래서 Atom으로 관리하고 애니메이션효과, 좌측 게이지에 아이콘 여부, 진행율 표시 등은 props 옵션으로 커스터마이징 할 수 있게 구현하였다.