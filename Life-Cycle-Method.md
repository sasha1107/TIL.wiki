# Class 컴포넌트 VS Function 컴포넌트 장단점 비교
## 클래스 컴포넌트
|장점|단점|
|:-:|:-:|
|리액트의 기능을 풀로 사용할 수 있다.|클래스 문법을 알아야 한다.|


## 함수 컴포넌트
|장점|단점|
|:-:|:-:|
|함수 문법만 알면 사용 가능|기능이 부족했다.<br>(컴포넌트 내부의 state를 만들어 사용하는 것, 컴포넌트 생성 소멸에 대한 이벤트인 라이프사이클 api를 사용할 수 없었다)<br>=>상위 컴포넌트가 시키는 일만 처리하는 단순한 컴포넌트에만 사용됐다.<br>=> 최신 리액트에 훅이라는 개념이 도입<br>=> 덕분에 함수 방식에서도 내부적으로 상태를 다룰 수 있게 되었고 컴포넌트의 라이프 사이클에 따라서 해야할 작업을 정의할 수 있게 되었다.|

# Props 전달하기
## App.jsx
```jsx
function App() {
    return (
        <div className="App">
            <FuncComp initNumber={2} />
            <ClassComp initNumber={2} />
        </div>
    );
}
```

## 클래스 컴포넌트
```jsx
import React from "react";

class ClassComp extends React.Component {
    render() {
        return (
            <div className="container">
                <h2>Class Style Component</h2>
                <p>Number: {this.props.initNumber}</p>
            </div>
        );
    }
}
export default ClassComp;
```

## 함수 컴포넌트
```jsx
import React from "react";

export default function FuncComp(props) {
    return (
        <div className="container">
            <h2>Function Style Component</h2>
            <p>Number: {props.initNumber}</p>
        </div>
    );
}
```

# state 사용하기
## 클래스 컴포넌트
- state의 값이 바뀌면 render 메소드가 호출
```jsx
import React from "react";

class ClassComp extends React.Component {
    state = {
        number: this.props.initNumber,
    };
    render() {
        return (
            <div className="container">
                <h2>Class Style Component</h2>
                <p>Number: {this.state.number}</p>
                <input
                    type="button"
                    value="random"
                    onClick={function () {
                        this.setState({ number: Math.random() });
                    }.bind(this)}
                />
            </div>
        );
    }
}
export default ClassComp;
```
## 함수 컴포넌트
- useState 훅 사용
```jsx
import React, { useState } from "react";

export default function FuncComp(props) {
    const [number, setNumber] = useState(props.initNumber);
    return (
        <div className="container">
            <h2>Function Style Component</h2>
            <p>Number: {number}</p>
            <input
                type="button"
                value="random"
                onClick={() => setNumber(Math.random())}
            />
        </div>
    );
}
```

# Life Cycle

## 클래스 컴포넌트의 Life Cycle
![https://miro.medium.com/max/1400/1*6X_7HKFdQoh9eXqWgwQuvQ.png](https://miro.medium.com/max/1400/1*6X_7HKFdQoh9eXqWgwQuvQ.png)

- 출처 : [Enlear Academy](https://enlear.academy/a-deep-dive-into-react-lifecycle-methods-41e6acfd635a)
### 마운트 됐을 때
([실행 페이지](https://sasha1107.github.io/react-class/)의 console.log 참조)

`class => componentWillMount 실행`

`class => render 실행`

`class => componentDidMount 실행`

### random 버튼 클릭하여 업데이트(state 변화)
![image](https://user-images.githubusercontent.com/78977003/224904188-041d7a0b-f6bf-44d7-8f0d-6f12e4de7a38.png)


`class => shouldComponentUpdate`

`class => componentWillUpdate`

`class => render 실행`

`class => componentDidUpdate`

## 함수 컴포넌트
### 마운트 됐을 때

`func => render1`

`func => useEffect(componentDidMount & componentDidUpdate)`

### random 버튼 클릭하여 업데이트(state 변화)
![image](https://user-images.githubusercontent.com/78977003/224910222-b2298eb7-f3b7-4a3c-97d2-289672f0a4de.png)

`func => render2`

`func => useEffect(componentDidMount & componentDidUpdate)`

### random 버튼 클릭하여 업데이트(state 변화) + cleanup
![image](https://user-images.githubusercontent.com/78977003/224910222-b2298eb7-f3b7-4a3c-97d2-289672f0a4de.png)

`func => render2`

`func => useEffect return`⭐️

`func => useEffect(componentDidMount & componentDidUpdate)`

## useEffect
- 여기서 effect는 side effect
- 리액트 컴포넌트의 main effect
    - 컴포넌트에서 리턴되는 결과를 화면에 그려주는 것
- 리액트 컴포넌트의 side effect
    - 컴포넌트가 화면에 렌더링이 끝난 다음에 어떤 정보를 fetch/axios 등을 통해서 가져와서 나중에 내용을 변경 시키는 등의 네트워크 통신을 함으로써 
    - 컴퍼넌트 자체 렌더링과는 상관없는 뭔가 저 멀리 있는것을 약간 예외적으로 바꾼다.
- clean-up
    - useEffect에서 parameter로 넣은 함수의 return 함수 
    - Component의 unmount이전 / update직전에 어떠한 작업을 수행하고 싶다면 Clean-up 함수를 반환해 주어야 한다.
    - clean-up함수를 사용하게되면, 작동 순서는 
    > re-render -> 이전 effect clean-up -> effect로 실행이 된다.

## 레거시 메소드
라이프 사이클 메서드 중 일부가 안전하지 않은 코딩 관행을 조장하는 경향이 있다.
- `componentWillMount`
- `componentWillReceiveProps`
- `componentWillUpdate`

사용 시 다음과 같은 warning 이 나타난다. 
![image](https://user-images.githubusercontent.com/78977003/224914074-6ea76274-db07-43e2-a394-8610183b37a1.png)

### React 버전 별 마이그레이션 현황
- **16.3**
    - `UNSAFE_` 접두사를 추가(여기서 "unsafe"는 보안을 의미하는 것이 아니라 이러한 수명 주기를 사용하는 코드가 특히 비동기 렌더링이 활성화되면 향후 버전의 React에서 버그가 발생할 가능성이 더 높다는 것을 의미합니다.)
    - `UNSAFE_componentWillMount`, `UNSAFE_componentWillReceiveProps`, `UNSAFE_componentWillUpdate`
    - 접두사 유무와 관계 없이 작동
- **향후 16.x 릴리스**
    - `componentWillMount`, `componentWillReceiveProps`, `componentWillUpdate` 에 대한 지원 중단 경고를 활성화
    - 접두사 유무와 관계 없이 작동하지만 DEV 모드 경고를 기록
- **17.0**
    - `componentWillMount`, `componentWillReceiveProps`, `componentWillUpdate`을 제거
    - 이 시점부터는 새로운 `UNSAFE_ + 라이프 사이클 메서드이름` 만 작동

> 이러한 구성 요소를 마이그레이션하거나 테스트할 시간이 없다면 이름을 자동으로 바꾸는 ["codemod" 스크립트를 실행하는 것이 좋습니다.](https://medium.com/@cpojer/effective-javascript-codemods-5a6686bb46fb)
```sh
cd your_project
npx react-codemod rename-unsafe-lifecycles
```

> 마이그레이션 내용([`0fd40e7`](https://github.com/sasha1107/react-class/commit/0fd40e7c2575342e60ec7509e37aa23310d5578a))

## React 16.3에 도입된 새로운 Life Cycle API
### `getDerivedStateFromProps`
- props 로 받아온 것을 state 에 넣어주고 싶을 때 사용
- 구성 요소가 인스턴스화된 후와 다시 렌더링되기 전에 호출
- 다른 생명주기 메서드와는 달리 앞에 `static` 을 필요로 하고, 이 안에서는 `this`를 조회 할 수 없습니다.
- 여기서 특정 객체를 반환하게 되면 해당 객체 안에 있는 내용들이 컴포넌트의 state 로 설정됨. 반면 null 을 반환하게 되면 아무 일도 발생하지 않음.
- 이 메서드는 컴포넌트가 처음 렌더링 되기 전에도 호출 되고, 그 이후 리렌더링 되기 전에도 매번 실행

### `getSnapshotBeforeUpdate`
- 컴포넌트에 변화가 일어나기 직전의 DOM 상태를 가져와서 특정 값을 반환하면 그 다음 발생하게 되는 `componentDidUpdate` 함수에서 받아와서 사용을 할 수 있다.
- DOM 에 변화가 반영되기 직전에 DOM 의 속성을 확인하고 싶을 때 사용
- 함수형 컴포넌트 + Hooks 를 사용 할 때에는 이 `getSnapshotBeforeUpdate` 를 대체 할 수 있는 기능이 아직 없다.
