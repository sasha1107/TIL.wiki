# useState
- state에 변화가 생기면 알아서 리렌더링

# useEffect
- 리액트 컴포넌트의 main effect
    - 컴포넌트에서 리턴되는 결과를 화면에 그려주는 것
- 리액트 컴포넌트의 side effect
- 컴포넌트가 화면에 렌더링이 끝난 다음에 어떤 정보를 fetch/axios 등을 통해서 가져와서 나중에 내용을 변경 시키는 등의 네트워크 통신을 함으로써 컴포넌트 자체 렌더링과는 상관없는 뭔가 저 멀리 있는것을 약간 예외적으로 바꾼다.


## useEffect와 의존성 배열

### 의존성 배열을 전달하지 않음
```js
useEffect(() => {
    // 작업 내용 (콜백 함수 작성)   
})
```
- `componentDidMount` 와 `componentDidUpdate` 를 합친 것처럼 동작
- 처음 렌더링 된 직후에 첫 번째 함수 인자인 콜백함수가 실행되고, props를 받거나 상태가 변경되면 컴포넌트의 리렌더링이 발생해 콜백함수가 실행

### 빈 배열
```js
useEffect(()=> {
  //작업 내용 (Callback 함수 작성)
},[])
```
- `componentDidMount`처럼 동작
- 마운트되고 첫 렌더링이 끝난 직후에만 첫 번째 인자인 함수가 실행

### 배열에 상태나 속성을 지정
```js
useEffect(()=> {
	//작업 내용 (Callback 함수 작성)
}, [state, props.a])
```
- `componentDidMount` 와 `componentDidUpdate` 를 합친 것처럼 동작
- 처음 렌더링 된 직후(`componentDidMount`)에도 첫번째 함수 인자인 콜백함수가 실행되고, 이 배열에 들어있는 어떤 값에 변경이 생겼을 때(`componentDidUpdate`)도 첫 번째 인자인 콜백함수가 실행
-  -> 즉, 의존성 배열에 지정한 요소를 관찰하다가 해당 요소의 리렌더링이 발생하는 경우 콜백함수가 실행 

## clean-up function
- `componentWillUnmount를 useEffect 훅으로 표현한 것
- 컴포넌트가 언마운트 될 때 이 반환된 함수를 실행
- useEffect에서 parameter로 넣은 함수의 return 함수 
- Component의 unmount이전 / update직전에 어떠한 작업을 수행하고 싶다면 Clean-up 함수를 반환해 주어야 한다.
- clean-up함수를 사용하게되면, 작동 순서는 
    > re-render -> 이전 effect clean-up -> effect로 실행이 된다.


# useContext

## props drilling
props가 필요한 자식 컴포넌트가 아니더라도, 그 아래 자식 컴포넌트에게 전달하기 위해 props를 전달해야 하는 불필요하고 반복적인 작업
-> 전역적으로 context로 데이터를 관리하자!

## context API
- 데이터를 전달해주고 싶은 컨텍스트를 `Context.Provider`로 감싸준다,
- 데이터를 전달받고 싶은 위치에서 `Context.Consumer`를 사용하여 데이터를 받는다. 

**App.jsx**

`Context.Provider` 의 속성으로는 전달해주고 싶은 값을 value 를 통해서 전달할 수 있습니다.

```jsx
import Customer1 from "./Customer1";
import Customer2 from "./Customer2";
import { MenuContext } from "./Context";

function App() {
  return (
    <MenuContext.Provider
      value={{
        아메리카노: "3500",
        카페라떼: "4000",
      }}
    >
      <Customer1 />
      <Customer2 />
    </MenuContext.Provider>
  );
}
export default App;
```

**Context.jsx**

Context는 따로 파일을 생성하여 사용해주도록 하였습니다.`createContext`안에는 데이터의 초깃값이 들어갑니다.  단, 이 초기값은 `Context.Provider` 를 통해 value 값을 설정해주지 않았을 때, 작동합니다.

```jsx
import { createContext } from "react";
export const MenuContext = createContext(null);
```

**Customer1.jsx 와 Customer2.jsx**

아래 예제처럼 데이터를 사용할 하위 컴포넌트에서 `MenuContext.Consumer` 태그로 감싸주어 사용해주어야 합니다.

## useContext
**Context.jsx**

```jsx
import { createContext } from "react";
const Menu = {
  아메리카노: "3500",
  카페라떼: "4000",
};
export const MenuContext = createContext(Menu);
```

**Customer1.jsx**

```jsx
import { useContext } from "react";
import { MenuContext } from "./Context";

export default function Customer1() {
  const price = useContext(MenuContext);
  return <div>1번 고객님은 {price.아메리카노}원을 지불합니다. </div>;
}
```

# useReducer

<table>
<thead>
    <tr align="center">
        <td>useState</td>
        <td>useReducer</td>
    </tr>
</thead>
<tbody>
    <tr>
        <td colspan=2 align="center">컴포넌트의 state를 생성하고 관리하기 위한 hook</td>
    </tr>
    <tr>
        <td>사용자가 직접 상태에 접근하는 것이 가능</td>
        <td>action 객체와 reducer 함수를 통해 상태에 접근<br>복잡한 state를 다루어야 할 때 사용</td>
    </tr>
</tbody>
</table>

## useReducer 기본 구조

```js
const [state, dispatch] = useReducer(reducer, initialArg, init);
```

- `state` : 컴포넌트에서 사용하는 상태
- `dispatch` : reducer 함수를 실행시키는 함수
- `reducer` : state를 업데이트 하는 함수
    - 현재의 state와 action값을 전달받아 새로운 state를 반환하는 함수
    - reducer 함수의 조건
        - 순수함수로 작성해야 한다.
        - 상태 변이(stagtue mutation) 지양
        - => 깊은 복사를 사용하여 업데이트한 state를 반환하여 기존 state를 대체합니다. 구체적인 방법으로는 Object.assign() 또는 spread 연산자를 사용하여 깊은 복사를 수행합니다. 이를 통해 state의 불변을 유지할 수 있습니다.
- `initialArg` : state의 기본값
- `init` : 초기함수 전달 (선택사항)

## useReducer 사용법
#### useReducer 사용 X

```jsx
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);
  console.log(count);

  function down() {
    setCount(count - 1);
    console.log('사과를 1개 먹었습니다.');
  }

  function reset() {
    setCount(0);
    console.log('사과를 모두 먹었습니다.');
  }

  function up() {
    setCount(count + 1);
    console.log('사과를 1개 구매했습니다.');
  }

  return (
    <div>
      <p>현재 나에게 있는 사과의 개수는 {count}개</p>
      <input type="button" value="🍏 1개 먹음!" onClick={down}></input>
      <input type="button" value="🍎 1개 구매!" onClick={up}></input>
      <input type="button" value="🍽️ 모두 먹음!" onClick={reset}></input>
    </div>
  );
}

export default App;
```
### useReducer 사용
```jsx
import { useReducer } from "react";

function reducer(prevCount, action) { // --- ⓷
  if (action === "up") {
    return prevCount + 1;
  } else if (action === "down") {
    return prevCount - 1;
  } else if (action === "reset") {
    return 0;
  }
}

function App() {
  const [count, dispatch] = useReducer(reducer, 0); // --- ⓵
	// count를 변경하기 위해서는 dispatch를 사용

  function down() { // --- ⓶ action 값 전달
    dispatch("down");
  }

  function reset() {
    dispatch("reset");
  }

  function up() {
    dispatch("up");
  }

  return (
    <div>
      <p>현재 나에게 있는 사과의 개수는 {count}개</p>
      <input type="button" value="🍏 1개 먹음!" onClick={down}></input>
      <input type="button" value="🍎 1개 구매!" onClick={up}></input>
      <input type="button" value="🍽️ 모두 먹음!" onClick={reset}></input>
    </div>
  );
}

export default App;
```

# useMemo
- 컴포넌트 성능 최적화를 위해 사용
- memoization으로 수행한 연산의 결과값을 기억함으로써 불필요한 계산 최소화, 리렌더링 방지

## Memoization
- 연산의 결과값을 메모리에 저장해두고, 이전 렌더링에서 계산한 값과 현재 렌더링에서의 결과가 같은 경우, 중복 연산을 할 필요 없이 저장해둔 값을 재사용할 수 있으므로 성능을 최적화할 수 있다.

## useMemo의 구조
```jsx
// 빈 배열이 들어간 경우
const result = useMemo(() => calc(a, b), []);     

// 요소가 들어간 경우
const result = useMemo(() => calc(a, b), [item]); 
```
- 첫번째 인자 : 콜백 함수
    - 콜백 함수의 결과값은 useMemo의 리턴값 -> 재사용하는 결괏값이 됨
- 두번째 인자 : 의존성 배열
    - 의존성 배열에 요소가 들어간 경우
        - 의존성 배열의 전달 값이 변경될 때만 콜백 함수가 실행
        - 렌더링 과정에서 배열 안의 요소 item의 값이 변경되었는지를 확인 -> 값이 변경된 경우에만 콜백함수 동작

## useMemo VS useEffect
<table>
<thead>
    <tr align="center">
        <td>useEffect</td>
        <td>useMemo</td>
    </tr>
</thead>
<tbody>
    <tr>
        <td colspan=2 align="center">의존성 배열(Array dependencies)에 전달된 값의 변경 여부에 따라 콜백 함수가 실행</td>
    </tr>
    <tr>
        <td>모든 렌더링이 완료된 이후에 실행</td>
        <td>렌더링 과정 중에 실행<br>렌더링 과정 중에 의존성 배열의 값이 변경되었는지 확인 한 후 값이 변경되었다면 이전에 저장한 값과 비교하여 값이 다른 경우에만 리렌더링</td>
    </tr>
</tbody>
</table>

# useCallback
- 성능 최적화를 위해 사용되는 훅
- 불필요한 리렌더링을 방지하기 위해 특정 함수를 새로 만들지 않고 재사용하고 싶을 때 사용
- useMemo에서 값이 아닌 함수를 사용할 때의 편의성을 증진시킨 Hook

## useMemo VS useCallback

<table>
<thead>
    <tr align="center">
        <td>useMemo</td>
        <td>useCallback</td>
    </tr>
</thead>
<tbody>
    <tr>
        <td colspan=2 align="center">성능 최적화가 목적</td>
    </tr>
    <tr>
        <td>특정 값을 재사용</td>
        <td>특정 함수를 재사용</td>
    </tr>
    <tr>
        <td>값의 재사용을 위해 전달된 함수를 실행하고 그 <strong>결과</strong> 를 메모이제이션</td>
        <td>함수의 재사용을 위해 전달된 <strong>함수 자체</strong>를 메모이제이션</td>
    </tr>
</tbody>
</table>

## 기본 구조

```js
const memoizedCallback = useCallback(() => {doSomething(a, b)},[a, b]);
```

- 첫 번째 인자 : 메모이제이션 할 콜백함수
  - 의존성 배열의 값이 변경되었을 경우에만 갱신
  - 의존성 배열의 값이 동일하다면 => 해당 함수를 사용하는 컴포넌트가 리렌더링되더라도 새로운 함수가 생성되지 않고 기존 함수가 반환됨
- 두 번째 인자 : 의존성 배열


# useRef
- 순수 자바스크립트 객체를 생성하는 훅
- `{ current: initialValue }` 의 형태로 반환이 되기 때문에 `ref.current` 의 형태로 값의 접근이 가능

## useRef의 사용 목적
> 1. 특정 DOM에 접근하여 제어해야 할 경우
> 2. 렌더링과 관계없이 값을 변경하고 싶을 경우

### 1. 특정 DOM에 접근하여 제어해야 할 경우
리액트의 경우 `querySelector`, `getElementById` 등을 통해 직접 DOM을 조작하는 것을 권장하지 X

그럼에도 불구하고 스크롤바 위치를 파악해야 할 경우나 input 요소에 자동 포커스를 설정해주는 등 직접 DOM을 조작해야 하는 예외적 상황이 있다. => 이 때 `useRef` 사용

**리액트에서 직접 DOM 조작 권장하지 않는 이유**
> 리액트에서는 virtual DOM을 사용하기 때문에 DOM 조작으로 인한 브라우저 렌더링을 최소화한다는 장점이 있다. 직접 DOM을 조작하게 된다면 virtual DOM을 사용한 브라우저 렌더링 최소화라는 리액트의 장점을 놓치는 일이 발생

```jsx
import React, { useRef } from "react";

function App() {

  const textInput = useRef(null);  // --- ⓵ useRef 생성

  const ClickBtn = () => {
    console.log("Click!");
  };

  const handleClickBtn = () => {
    textInput.current.focus();  // --- ⓷ useRef가 가리키는 input 태그에 포커스 이벤트 적용
  };
  return (
    <div>
      <input type="text" />
      <input type="button" value="ref X" onClick={ClickBtn} />
      <br />
      <input type="text" ref={textInput} />  // --- ⓶ ref props로 전달
      <input type="button" value="ref O" onClick={handleClickBtn} />  
    </div>
  );
};

export default App;
```

### 2. 렌더링과 관계없이 값을 변경하고 싶을 경우

`useRef`는 `.current`의 값이 변경되어도 컴포넌트 리렌더링을 발생시키지 않고, 렌더링을 할 때 동일한 ref 객체를 제공

-> 컴포넌트가 계속해서 렌더링되더라도 컴포넌트가 언마운트되기 전까지 값이 그대로 유지

-> 컴포넌트 값의 변경은 관리해야 하지만 리렌더링을 발생시킬 필요는 없을 때 활용 

## useRef VS useState
<table>
<thead>
    <tr align="center">
        <td>useState</td>
        <td>useRef</td>
    </tr>
</thead>
<tbody>
    <tr>
        <td colspan=2 align="center">상태 관리를 위해 사용</td>
    </tr>
    <tr>
        <td>state가 변경된 후 리렌더링</td>
        <td>state가 변경되어도 리렌더링 하지 않음<br>
          내부적으로 값이 변하여 컴포넌트가 렌더링 되기 전까지는 변경된 값이 보이지 않다가 렌더링이 되는 시점에 변경된 값이 보이게 됨
        </td>
    </tr>
    <tr>
        <td>컴포넌트의 생애주기와 밀접한 연관이 있는 요소<br>-> 렌더링과 관련이 없는 값을 저장하기에 적합하지 않다.</td>
        <td>state 렌더링과 무관한 값과 이전의 값을 저장하기에 적합하다.</td>
    </tr>
</tbody>
</table>


# 커스텀 훅

## useTitle

```mermaid
graph TD;
    A[새로운 컴포넌트가 mount]-->B[해당 컴포넌트에서 useTitle 호출 + 변경하고자 하는 title 전달];
    B-->|useTitle|C[Document Title을 입력받은 title로 변경];
    subgraph useEffect
    C-->|해당 컴포넌트가 사라질 때 동작할 clean up 함수 반환|D[Document Title 원래대로 돌려넣기 위한 clean up function];
    end
```

**useTitle.js**
```js
import { useEffect } from 'react';

const useTitle = (title) => {
  useEffect(() => {
    const prevTitle = document.title;
    document.title = title;

    return () => (document.title = prevTitle);
  }, [title]);
};

export default useTitle;
```
**Login.js**
```jsx
import useTitle from './useTitle';

function Login() {
  useTitle('Login - React');

  return <div>Login 페이지</div>
}

export default Login;
```

## useToggle

**useToggle.js**
```js
import { useState } from "react";

const useToggle = (initialValue = false) => {
  const [value, setValue] = useState(initialValue);

  const toggleValue = () => { setValue(!value) };

  return [value, toggleValue];
};

export default useToggle;
```

- 매개변수로 초기값을 받으며, 값이 없을 경우 `false`가 지정
- 현재 토글의 상태를 나타내는 state 변수와 토글의 상태를 전환시키는 함수를 설정하여 배열로 반환

**useToggle 사용하여 체크박스 만들기**
```jsx
function App() {
  const [isChecked, setIsChecked] = useToggle();

return (
<>
	<h3>음료를 주문하시겠어요? 🥤</h3>
  <label for='check'>
    <input
      type='checkbox'
      id='check'
      onChange={setIsChecked}
    />
    {isChecked ? "네" : "아니요"}
  </label>
</>
	);
}
```

## useAxios
- 첫번째 인자 : url
- 두번째 인자 : headers, 추가할 데이터를 담은 객체 형식의 데이터 작성

**useAxios.js**
```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';

axios.defaults.baseURL = 'https://jsonplaceholder.typicode.com';

function useAxios(params) {
    const [response, setResponse] = useState(null);
    const [error, setError] = useState('');
    const [loading, setLoading] = useState(true);

    const fetchData = async (params) => {
        try{
            const res = await axios(params);
            setResponse(res.data);
            }catch(err) {
                setError(err);
            }
            finally{
                setLoading(false);
            };
    };

    useEffect(() => {
        fetchData(params);
    }, []);

    return { response, error, loading };
};

export default useAxios;
```

- 렌더링될 떄 최초로 한 번 `fetchData` 함수 실행
-> `response`, `error`, `loading`을 return + `params`라는 인자를 받음
  - `response`: 요청 방식에 따른 데이터
  - `error`: 요청에 성공하지 못했을 때 에러 메시지
  - `loading`: 요청이 완료되기 전까지 사용자에게 보여질 메시지를 컨트롤하는 역할

**useAxios 활용예제**
```jsx
import useAxios from './useAxios';

function App() {
  const { response, error, loading } = useAxios({
    method: 'GET',
    url: '/posts',
  });
//  {url, method, body, headers}로 구성된 객체를 생성하고 useAxios 에 인수를 전달하여 HTTP 호출을 수행합니다.

  return (
    <div className="app">
      {loading ? (
        <div>Loading...</div>
      ) : (
        <>
          <h1>게시글 목록</h1>
          <ul>
            {response && response.map(
              (res, index) => 
                <li key={index}>
                  <h1> 제목 : 
                    {error && error.message}
                    {res && res.title}
                  </h1>
                  <p>{res.body}</p>
                </li>
              
            )}    
          </ul>
        </>
        
      )}
    </div>
  );
};

export default App;
```