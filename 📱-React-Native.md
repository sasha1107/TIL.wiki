# React Native 기본 원리

```mermaid
flowchart LR
    A[JS] --> B;
    B[React Native] --> |JS Bundle| C;
    B[React Native] --> |JS Bundle| D;
    subgraph IOS Platform
        direction TB
        C <--> E[Native Threads]
        C[Bridge];
        C <--> F[JS Thread]
    end
    subgraph Android Platform
        direction TB
        D[Bridge];
        D <--> G[Native Threads]
        D <--> H[JS Thread]
    end
```

-   JS Bundle : 앱의 전체 로직을 갖고 있음 -> 플랫폼에 심어줌
    -   JS Thread에 의해 실행
-   Native Thread : 각 플랫폼에서 앱을 실행하기 위한 Thread
    -   JS Thread와 직접 커뮤니케이션 할 수 없음
        -> RN에서 제공하는 `Bridge`와 상호작용

# Expo CLI VS React Native CLI

|      |                                                                                                Expo CLI                                                                                                |                                                                               React Native CLI                                                                               |
| :--: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| 특징 |                                                                           자주 사용되는 네이티브 기능들을 패키지로 묶어 제공                                                                           |                                                                   React Native만을 이용해서 개발을 하는 것                                                                   |
| 장점 |                                                                            - 개발환경 구축 용이<br>- 실제 개발이 쉽고 편함                                                                             | - Expo로는 접근하지 못하는 Native 기능에 접근 가능<br>- 원하는 언어 추가 작성 가능<br>- 필요한 기능이 있는 경우 모듈을 직접 제작 가능<br>- OS Layer와 직접적인 상호작용 가능 |
| 단점 | - OS Layer와 직접 상호작용 불가능<br>- Expo에서 제공해주는 모듈만 사용 가능<br>- Expo Client에서는 잘 동자하지만 실제 Simulator 및 단말기에서 잘 동작하지 않을 수 있음<br>- 개발관점에서의 자유도 낮음 |                       - 초기 개발환경 구축 및 실제 앱 개발시간 다소 소요React Native만을 이용해서 개발을 하는 것<br>- MAC일 경우에만, iOS/Android 지원                       |

## Expo CLI로 프로젝트 시작하기

```bash
npm install --global expo-cli
```

```bash
expo init my-project
```

<img width="703" alt="image" src="https://user-images.githubusercontent.com/78977003/222302102-c5cd75f9-d020-414b-ba73-71a18f0eb830.png">

원하는 옵션 선택 후 엔터~!

<img width="694" alt="image" src="https://user-images.githubusercontent.com/78977003/222302126-4fdea7ce-3e9a-42d6-bf75-8a2f1ec08049.png">

아이폰 app store 에서 expo go 깔고

```bash
yarn start
혹은
npm start
혹은
expo start
```

했을 때 나오는 큐알코드 핸드폰으로 찍기

## React Native CLI로 프로젝트 시작하기

```bash
react-native init --version 0.61.5 my_app(생성할프로젝트명)
```

# Simulator 구동(React Native CLI)

## iOS Simulator

```bash
react-native run-ios
```

시뮬레이터 기기 명시

```bash
react-native run-ios --simulator="iPhone 14"
```

다음 에러 발생 시 아래 명령어로 해결

> error Could not find "Podfile.lock" at /Users/kangseunghun/Desktop/ksh/sample/ios/Podfile.lock. Did you run "pod install" in iOS directory?

```
$ cd ios
$ pod repo update
$ pod install
```

## Android Simulator

```bash
react-native run-android
```

# React Native Component

## `<View>`

-   다른 컴포넌트를 감싸주는 역할
-   화면을 채우는 컨테이너 역할

## `<Text>`

-   텍스트

## `<TouchableOpacity>`

-   리액트 네이티브 버튼기능
-   **리액트 네이티브에서 Button 컴포넌트를 사용하지 않고 TouchableOpacity를 사용하는 이유**
    > Button 컴포넌트는 안드로이드와 ios에서 다르게 보이기 때문에 관리하는데 어려움이 있다.
-   [property 더보기](https://reactnative.dev/docs/touchableopacity)
    -   `activeOpacity`
        -   깜빡임을 조절하는 기능. 보통 0.8을 많이 씀.
    -   `hitSlop`
        -   터치영역을 확장해주는 기능. 이미지나 텍스트 영역보다 더 떨어진 영역을 클릭해도 실행시켜줌.

## `<Button>`

```jsx
<Button title='Add Number' />
```

-   필수 프로퍼티
    -   `title`
-   iOS 와 Android에서 default style이 다르다.

## `<ScrollView>`

-   데이터의 양이 많아서 화면을 넘어가면 스크롤이 생기게 해줌
-   [property 더보기](https://reactnative.dev/docs/scrollview#props)
    -   `onMomentumScrollBegin`
        -   스크롤이 움직이기 시작했을 때 트리거 되는 함수
    -   `onMomentumScrollEnd`
        -   스크롤이 멈췄을 때 트리거되는 함수
    -   `onScroll`
        -   스크롤 움직임이 발생했을 때 트리거되는 함수
    -   `onContentSizeChange`
        -   사이즈가 바뀔 때 트리거
    -   `bounces`
        -   default: true
        -   스크롤 끝날 때 바운스 효과 able/disable

## `<TextInput>`

-   input창
-   iOS / Android default style 상이
-   [property 더보기](https://reactnative.dev/docs/textinput)
    -   `multiline = {true}`
        -   입력한 내용이 길어지먄 개행
    -   `maxLength = {10}`
        -   글자 수 제한
    -   `autoCaplitalize = {'none'}`
        -   대문자 자동 수정 하지 않음
    -   `editable={false}`
        -   text input이 disable

## `<Picker>`

| Android                                                                                                         | iOS                                                                                                         | PickerIOS                                                                                                      | Windows                                                                                                         | MacOS                                                                                                         |
| --------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| <img src="https://github.com/react-native-picker/picker/raw/master/screenshots/picker-android.png" width="150"> | <img src="https://github.com/react-native-picker/picker/raw/master/screenshots/picker-ios.png" width="150"> | <img src="https://github.com/react-native-picker/picker/raw/master/screenshots/pickerios-ios.png" width="150"> | <img src="https://github.com/react-native-picker/picker/raw/master/screenshots/picker-windows.png" width="300"> | <img src="https://github.com/react-native-picker/picker/raw/master/screenshots/picker-macos.png" width="300"> |

-   select box
-   [GitHub](https://github.com/react-native-picker/picker)
-   설치
    -   ```bash
        npm install @react-native-picker/picker --save
        ```
-   사용

    ```jsx
    import { Picker } from '@react-native-picker/picker';
    ...
    const [selectedLanguage, setSelectedLanguage] = useState();
    ...
    const PickerComp = () => {
        return (
            <Picker
                selectedValue={selectedLanguage}
                onValueChange={(itemValue, itemIndex) =>
                    setSelectedLanguage(itemValue)
                }
            >
                <Picker.Item label='Java' value='java' />
                <Picker.Item label='JavaScript' value='js' />
            </Picker>
        );
    };
    ```

## `<Slider>`

|                                                         iOS                                                          |                                                           Android                                                            |                                                           Windows                                                            |                                                         Web                                                          |
| :------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------: |
| ![iOS Screenshot](https://github.com/callstack/react-native-slider/raw/main/.github/Examples/Slider-iOS-Example.gif) | ![Android Screenshot](https://github.com/callstack/react-native-slider/raw/main/.github/Examples/Slider-Android-Example.gif) | ![Windows Screenshot](https://github.com/callstack/react-native-slider/raw/main/.github/Examples/Slider-Windows-Example.gif) | ![Web Screenshot](https://github.com/callstack/react-native-slider/raw/main/.github/Examples/Slider-Web-Example.gif) |

-   [GitHub](https://github.com/callstack/react-native-slider)
-   설치
    -   ```bash
        npm install @react-native-community/slider --save
        ```
-   사용

    ```jsx
    import Slider from '@react-native-community/slider';

    const [value, setValue] = useState(50);

    <Slider
        style={{ width: 200, height: 40 }}
        minimumValue={0}
        maximumValue={1}
        value={value}
        minimumTrackTintColor='#FFFFFF'
        maximumTrackTintColor='#000000'
        onValueChange={() => {
            setValue(value);
        }}
    />;
    ```

-   [property 더보기](https://github.com/callstack/react-native-slider#properties)
    -   `minimumTrackTintColor`
        -   선택된 값을 기준으로 왼쪽 영역의 색깔
    -   `maximumTrackTintColor`
        -   선택된 값을 기준으로 오른쪽 영역의 색깔
    -   `step = {10}`
        -   값이 바뀌는 단위
        -   변하는 값의 interval
        -   step = {1}로 하면 정수로 설정할 수 있다.

## `<ActivityIndicator>`

-   로딩 스피너
-   [docs](https://reactnative.dev/docs/activityindicator)
-   property
    -   color
    -   size
        -   'small' / 'large' / number(Android)
    -   hidesWhenStopped
        -   true/false
    -   animating
        -   true/false 로 display여부 활성화 / 비활성화


## `<Image>`

### 로컬에서 이미지 불러오기
```jsx
import { View, Image, StyleSheet } from "react-native"
import AppleImg from "assets/apple.png"

// ...

<View>
    <Image
        style = {styles.imgaeg}
        source = {AppleImg}
        resizeMode = "contain"
    />
</View>
// ..
const styles = StyleSheet.create(
    image: {
        width: '100%'
    }
)
```

### 이미지 url로 삽입하기
```jsx
import { View, Image, StyleSheet } from "react-native"
import AppleImg from "assets/apple.png"

// ...

<View>
    <Image
        style = {styles.imgaeg}
        source = {{uri : 'https://user-images.githubusercontent.com/78977003/222302102-c5cd75f9-d020-414b-ba73-71a18f0eb830.png'}}
        resizeMode = "contain"
        onLoadEnd={() => alert('Image Loaded!')}
    />
</View>
// ..
```

- [property 더보기](https://reactnative.dev/docs/image#props)
    - `resizeMode`
        - `cover`, `contain`, `stretch`, `repeat`, `center` 
    - `onLoadEnd`
        - 이미지 로드가 끝났을 때 트리거

## `<Modal>`
- 화면 가장 위에 표시될 레이어
- [property 더보기](https://reactnative.dev/docs/modal#props)
    - visible
        - `true`일 때만 모달이 보인다.
    - animationType
        - `none`(defualt), `slide`, `fade`
    - `onShow`
        - 모달창이 떴을 때 트리거

# 스타일 지정하기
## inline-style

```jsx
<View style={{
    backgroundColor: "green",
    marginTop: 50
}}>
```

## 객체 형태로 지정

```jsx
import { View, StyleSheet } from 'react-native';

function App() {
    return <View style={styles.mainView}></View>;
}
const styles = StyleSheet.create({
    mainView: {
        backgroundColor: 'green',
        marginTop: 50,
    },
});
```

# Event

```jsx
import { View, TouchableOpacity }

const Header = () => (
    <TouchableOpacity onPress={() => alert("Hello World")}>
        <View>
        </View>
    </TouchableOpacity>
)
```

## Touch Event

-   `onPress`
    -   터치 시 호출
-   `onLongPress`
    -   긴 터치 시 호출
-   `onPressIn`
    -   터치 시작 시 호출
-   `onPressOut`
    -   터치 종료 시 호출

## Etc

-   `onChange`

    -   변화를 감지하는 이벤트로써 주로 TextInput에 자주 쓰면서 TextWatcher의 역할을 합니다.

    ```jsx
    import React, { useState } from "react";
    import { View, TextInput }

    const InputEvent = () => {
        const [text, setText] = useState('');
        const handleInput = (e) => setText(event.nativeEvent.text);
        return (
            <View>
                <TextInput onChange = {handleInput}>
                </TextInput>
            </View>
        )
    }
    ```

### 네이티브 이벤트 객체

```
"nativeEvent" : {
	"eventCount" :
    "target" :
    "text" :
}
```
