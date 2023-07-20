# 상태 관리 툴이 필요한 이유

!https://velog.velcdn.com/images/sasha1107/post/2fcf6fa4-667b-4fd1-948b-cb56688e6145/image.png

<aside>
🪛 Props Drilling 이란 props 를 하위 컴포넌트로 전달하는 과정에서 몇개의 컴포넌트를 뚫고 들어가는 형태를 의미한다.
props로 전달하는 컴포넌트 수가 적으면 크게 문제가 되지 않지만, 많은 컴포넌트들을 뚫고 state를 전달해야 한다면 그 props를 추적하기 어려워진다.
redux, recoil 등의 전역 상태 관리 라이브러리를 사용하여 이와 같은 props drilling을 방지할 수 있다.

</aside>

# Context API는 왜 안쓰나요

**Context Provider로 제공하는 값들을 useContext로 소비하는 모든 컴포넌트가 리렌더링 됩니다.**

그래서 context를 실제로 사용하는곳에만 전달해주기 위해서 해당 상태만 갖고 있는 컨텍스트를 별도로 만들어줘야합니다.

- context API의 리렌더링 이슈를 해결하는 법
    - ****context 분할****
        - 객체와 배열 등의 데이터가 value로 관리될 때 렌더링 이슈가 발생합니다. 따라서 위와 같이 값을 분할한 뒤, Context를 각각 생성해 두 개로 관리하면 렌더링 문제는 해결할 수 있습니다.
        - Context가 많아져 결국 유지보수에 큰 어려움을 겪게 될 수 있습니다.
    - **필요한 값만 memoization**
        - 하지만, 컴포넌트의 수가 많아집니다.
        - 관리하는 state, props가 늘어날 때마다 useMemo의 dependency에도 추가를 해줘야 해서 유지보수가 힘듦

# 상태 관리 패턴

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dbd8ce70-5f26-4dba-88f0-b936730fd5db/Untitled.png)

## Flux (Redux, Zustand)

<aside>
<img src="/icons/aquarius_gray.svg" alt="/icons/aquarius_gray.svg" width="40px" /> **Store라는 상태 저장소**를 기반으로, **Action 타입을 Reducer에 전달하면 해당 타입에 맞는 동작에 따라 상태값을 갱신**
컴포넌트는 **Selector**를 사용해 Store에서 **필요한 상태값을 구독(subscribing)**하는 형태

</aside>

- `장점` : 단방향 데이터 구조 → 예측 가능한 상태 관리
- `단점` : 많은 보일러플레이트 코드
- **Action**
    - 어떤 행동을 할지 나타내는 자바스크립트 객체
    - 예) "카운트를 1 증가시킨다", "상품을 카트에 추가한다"와 같은 행동
    - 액션을 Dispatch하면 액션이 스토어로 전달
- **Dispatcher**
    - Dispatcher는 Flux 어플리케이션의 모든 데이터 흐름을 관리하는 일종의 허브 역할
    - 액션이 발생하면 Dispatcher로 액션 객체가 전달되고 Dispatcher에서는 액션 객체를 스토어로 전달
- **Store**
    - 애플리케이션의 전체 상태 트리를 저장하는 장소
    - Dispatcher를 사용해서 전달된 Action을 기반으로 애플리케이션의 상태를 변화시킨다.
- **View**
    - Store에서 변경된 데이터를 가져와 화면을 보여주는 역할

---

## Atomic (Recoil, Jotai)

<aside>
⛳ React의 state와 비슷하게, **컴포넌트 트리 안에 상태들이 존재**하며 이들이 **상향식(bottom-up)으로 수집 및 공유**되는 패턴이다.

상태들은 **atom이라고 불리는 객체에서 설정**하며, 값의 참조와 조작은 React.useState와 유사하게 [state, setState] 튜플로 수행한다.

Store에서 하향식(top-down)으로 관리되던 기존 패턴과 매우 다르기에, 다른 라이브러리보단 React의 Hooks 및 Context API와 많이 비교된다.

</aside>

마지막으로, jotai와 recoil 같은 Atomic 접근 방식은 React에서 사용되는 state와 비슷하게 리액트 트리 안에서 상태를 저장하고 관리하는 방법이다. 나도 jotai에 대해 찾아보면서 `context`와 비슷하다고 느꼈었는데, 실제로 다른 상태 관리 라이브러리들보다는 `context`나 `useState`와 비교되는 경우가 더 많다.

- atom: 하나의 전역 상태
    - 하나의 전역 상태
    - 어느 하나의 컴포넌트에 묶여있지 않고, 모든 컴포넌트에서 접근 가능한 하나의 그래프
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1105db89-c030-48ef-907c-47b395d75e22/Untitled.png)
    
    • Selector는 전역 상태 값을 기반으로 어떤 계산을 통해 파생된 상태(derived state)를 반환하는 `순수함수`입니다.
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/751aa5b1-ab08-4f7b-990f-6c34ce1d09cf/Untitled.png)
    

# Map & WeakMap

## Map

map의 key에는 string, number, boolean, object등 다양한 자료형이 사용가능합니다.

객체에서는 문자열(String) 혹은 심볼(Symbol)만 프로퍼티의 키로 사용할 수 있었는데요. 맵 객체에서는 함수나 객체를 포함한 모든 자료형이 프로퍼티의 키로 쓰일 수 있습니다.

### 객체를 키로 사용하는 경우

```jsx
const map = new Map();

const chris = {
  name:"Chris"
}

const marry = {
  name: "Marry"
}

map.set(chris, "chris value")
map.set(marry, "marry value")

// 순회
for(let obj of map.keys()){
  console.log(obj);
}
// {name: "Chris"}
// {name: "Marry"}
```

일반적으로 객체가 아래와 같이 참조를 잃는 경우

```jsx
let sam = { name: "Sam" }
sam = null;
```

{ name: "Sam" } 에는 더이상 접근할 수 있는 방법이 없어

자바스크립트 엔진의 가비지 컬렉션에 의해 메모리에서 삭제됩니다

그러나 위의 map 예시에서 chris의 참조를 끊고 동일하게

map을 순회하며 출력해보면

```jsx
const map = new Map();

const chris = {
  name:"Chris"
}

const marry = {
  name: "Marry"
}

map.set(chris, "chris value")
map.set(marry, "marry value")

chris = null;

// 순회
for(let obj of map.keys()){
  console.log(obj);
}
// {name: "Chris"}
// {name: "Marry"}
```

데이터 { name: "Chris" } 는 여전히 살아있습니다.

객체는 참조가 끊어졌지만 이전에 map의 key로 사용되면서

map구조 안에서 잔여물처럼 존재하게됩니다.

자료의 양이 많거나 key로 사용되는 객체의 삭제가 활발한 어플리케이션이라면

좋지 않은 자료구조입니다.

객체 참조의 유실과 동시에

메모리삭제까지 이루어지는 자료구조를 원한다면

weak map을 사용할 수 있습니다.

### weakmap

key로 사용되는 객체가 참조를 잃는경우

해당 객체는

일반적인 객체와 같이 가비지컬렉션의 대상이 됩니다.

(weak. 약하게 참조)

```jsx
let map = new WeakMap();

let chris = {
  name:"Chris"
}

let marry = {
  name: "Marry"
}

map.set(chris, "chris value")
map.set(marry, "marry value")

chris = null;// { name: "Chris" }는 메모리에서 삭제
```

---

# Jotai

```mermaid
graph LR;
	A{atom}===B((primitive atom));
	B---G[boolean, number, string, object, array, set, map 등 모든 타입]
	G-.->H(항상 writable)
	A===C((derived atom));
	C---C1[다른 atom으로 부터 파생된 atom]
	C1-.->D(read-only atom)
	C1-.->E(write-only atom)
	C1-.->F(read-write atom)
```

## Atom 생성

!https://velog.velcdn.com/images/sasha1107/post/6ce4b341-b557-4c3c-b6b9-b6b1aebcff47/image.png

### Primitive Atom

!https://velog.velcdn.com/images/sasha1107/post/9e4bdb5c-422b-4b13-8460-858d44d1282f/image.png

```jsx
const primitiveAtom = atom(initialValue) // initialValue : atom 값이 변경될 때까지 atom이 반환할 초기값
```

- boolean, number, string, object, array, set, map 등 모든 타입이 될 수 있다.
- 항상 writable
- 예시
    
    ```jsx
    import { atom } from 'jotai'
    
    const countAtom = atom(0)
    
    const countryAtom = atom('Japan')
    
    const citiesAtom = atom(['Tokyo', 'Kyoto', 'Osaka'])
    
    const animeAtom = atom([
      {
        title: 'Ghost in the Shell',
        year: 1995,
        watched: true
      },
      {
        title: 'Serial Experiments Lain',
        year: 1998,
        watched: false
      }
    ])
    
    ```
    

### Derived Atom

다른 atom으로 부터 파생된 atom

- derived atom을 생성하려면 read 함수와 optional write 함수를 전달한다.
- **derived atom의 3가지 패턴**
    - Read-Write atom — `useAtom`
    - Read-only atom — `useAtomValue`
    - Write-only atom — `useSetAtom`
- **Signiture**
    - Read-Write atom
        
        !https://velog.velcdn.com/images/sasha1107/post/4ef625de-906e-40c4-bf16-edfab3d3a466/image.png
        
    
    ```jsx
    const derivedAtomWithReadWrite = atom(read, write)
    ```
    
    - `write`: 아톰의 값을 변경하는데 사용되는 함수 - `useAtom()[1]`
        - primitive atom이 변경되면
            - `set`: atom config와 new value를 받은 다음 Provider의 atom 값을 업데이트하는 함수
            - `update`: `useAtom()[1]`이 반환한 업데이트 함수가 인자로 받은 임의의 값
    - Read-only atom
        
        !https://velog.velcdn.com/images/sasha1107/post/03919417-1425-4d72-b3c5-0e8c6c241947/image.png
        
    
    ```jsx
    const derivedAtomWithRead = atom(read)
    ```
    
    - `read`: 렌더링할 때 마다 호출되는 함수
    - `get`: atom config를 받아 프로바이더에 저장된 값을 반환하는 함수
        - 종속성이 추적되므로, 한 원자에서 get이 한 번 이상 사용되면 원자 값이 변경될 때마다 read 한 값이 재평가된다.
    - Write-only atom
        
        !https://velog.velcdn.com/images/sasha1107/post/b67c2013-1925-47b3-ab82-1f07672811f6/image.png
        
    
    ```jsx
    const derivedAtomWithWriteOnly = atom(null, write)
    ```
    
    - 첫번째 인자로 `null`을 넣어주는 것을 컨벤션으로 함
    - `write` 함수에서의 `get`은 읽기 위한 것이지만, 추적되지 않는다.
    - `set`은 atom 을 `write` 하기 위한 것이다. 타겟 atom의 `write`함수를 호출한다.

> **⛳ render 함수에서 아톰 생성 시 주의 사항**
atom config 는 어디서나 생성할 수 있지만, referential equality가 중요하다. 동적으로 생성할 수도 있다. 렌더 함수에서 아톰을 생성하려면 안정적인 참조를 얻기 위해 useMemo나 useRef를 사용해야 한다. Memoization을 위해 useMemo 와 useRef 중 어떤 것을 사용해야 할지 확실하지 않다면 useMemo를 사용해라. 그렇지 않으면 useAtom으로 인해 무한 루프가 발생할 수 있다.
> 

```jsx
const Component = ({ value }) => {
  const valueAtom = useMemo(() => atom({ value }), [value])
  // ...
}
```

## Atom 사용

- Read-Write — `useAtom`
- Read-only — `useAtomValue`
- Write-only — `useSetAtom`

> 아톰 값을 읽거나 쓰기만 하는 경우, 리렌더링을 최적화하기 위해 별도의 useAtomValue 및 useSetAtom 훅을 사용합니다.
> 

### Read-Write atom — `useAtom`

```jsx
// atom.js
import { atom, useAtom } from 'jotai';

const countAtom = atom(0)

const Counter = () => {
  const [count, setCount] = useAtom(countAtom)

  return (
    <>
      <div>count: {count}</div>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </>
  )
}
```

- `useAtom` 은 리액트의 `useState` 와 비슷하게 사용 가능하고 **값**과 **update function**로 구성된 튜플로 전달된다.
- state는 atom config와 atom value의 **WeakMap**으로 볼 수 있다.
- 처음에는 atom과 연관된 값이 없다. `useAtom`을 통해 atom이 사용된 후에만 initial value가 state에 저장된다. 만약 그 atom이 derived atom이라면, read 함수가 호출되어 초기값을 계산한다.
- atom이 더 이상 사용되지 않을 때(아톰을 사용하는 컴포넌트들이 언마운트될 때) atom config가 더 이상 존재하지 않게 되고, 상태값이 GC(Garbage Collected)된다. -- WeakMap이기 때문에 가능하다.
- `const [value, setValue] = useAtom(anAtom)`
    - setValue는 한 개의 인자만 받는다.
    - 이 인수는 atom의 write함수의 3번째 인자로 전달된다.

### Read-only — `useAtomValue`

```jsx
import { atom, useAtomValue } from 'jotai';

const countAtom = atom(0)

const Counter = () => {
  const count = useAtomValue(countAtom)

  return (
    <>
      <div>count: {count}</div>
    </>
  )
}
```

- `useAtomValue`
    - 읽기 전용
    - 렌더링 최적화를 위해 만들어진 별도의 훅

### Write-only — `useSetAtom`

```jsx
import { atom, useSetAtom } from 'jotai';

const countAtom = atom(0)

const Counter = () => {
  const setCount = useSetAtom(countAtom)

  return (
    <>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </>
  )
}
```

### 🤔 참고 - `Map` & `WeakMap`

- **Map**

> key와 value로 이루어지는 자료구조
> 
- map의 key에는 string, number, boolean, object등 다양한 자료형을 사용할 수 있다.
- 그 중 객체를 key로 가지는 경우, 객체가 Map과의 참조를 잃더라도 Map이 메모리에 남아있는 한 객체도 메모리에 남아, GC 대상이 되지 않는다.
- **WeakMap**
    - key로 쓰인 객체가 GC 대상이 된다.
    - key는 반드시 객체여야 한다.
    - key로 사용된 객체를 참조하는 것이 아무것도 없다면 해당 객체는 메모리와 WeakMap에서 자동으로 삭제된다.

## Provider

<aside>
⬇️ provider 는 기본적으로 atom 을 전역으로 쓸 때, 어디까지 저장하여 사용할 지 범위를 지정한다고 생각하면 좋다.

</aside>

만약 atom이 provider없이 사용된다면, 기본 상태를 사용하는 것이다. (provider-less mode)

provider는 다음과 같은 상황에서 유용하다.

- 각각의 서브트리에서 다른 상태를 사용하는 경우
- atom의 초기값을 받는 경우
- remounting을 통해 모든 atom의 값을 지우는 경우

## Utils

### atomWithStorage

```jsx
import { useAtom } from 'jotai'
import { atomWithStorage } from 'jotai/utils'

const darkModeAtom = atomWithStorage('darkMode', false)

const Page = () => {
  const [darkMode, setDarkMode] = useAtom(darkModeAtom)

  return (
    <>
      <h1>Welcome to {darkMode ? 'dark' : 'light'} mode!</h1>
      <button onClick={() => setDarkMode(!darkMode)}>toggle theme</button>
    </>
  )
}

```

!https://velog.velcdn.com/images/sasha1107/post/d04324b5-37b0-4499-abf7-3b28aca73eca/image.gif

로컬스토리지나 세션스토리지에 상태를 저장하고 사용할 수 있다.

### Async

모든 아톰은 비동기 읽기 또는 비동기 쓰기와 같은 비동기 동작을 지원한다.

- **loadable**
    - async atom들이 suspend 되거나 에러 바운더리로 throw되는 것을 원하지 않는 경우 `loadable` 유틸을 사용할 수 있다.
    - 사용 방법: `loadable` 유틸로 atom을 감싼다.
    - 이 함수는 `loading` / `hasData` / `hasError` 세 가지 상태 중 하나를 반환한다.
    
    ```jsx
    import { loadable } from "jotai/utils"
    
    const asyncAtom = atom(async (get) => ...)
    const loadableAtom = loadable(asyncAtom)
    // Does not need to be wrapped by a <Suspense> element
    const Component = () => {
      const [value] = useAtom(loadableAtom)
      if (value.state === 'hasError') return <Text>{value.error}</Text>
      if (value.state === 'loading') {
        return <Text>Loading...</Text>
      }
      console.log(value.data) // Results of the Promise
      return <Text>Value: {value.data}</Text>
    }
    ```
    

## 다른 라이브러리와 Integration

### [react-query](https://jotai.org/docs/integrations/query)

```jsx
import { atom, useAtom } from 'jotai'
import { atomsWithQuery } from 'jotai-tanstack-query'

const idAtom = atom(1)
const [userAtom] = atomsWithQuery((get) => ({
  queryKey: ['users', get(idAtom)],
  queryFn: async ({ queryKey: [, id] }) => {
    const res = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`)
    return res.json()
  },
}))

const UserData = () => {
  const [data] = useAtom(userAtom)
  return <div>{JSON.stringify(data)}</div>
}
```

- `atomsWithQuery` for QueryObserver
- `atomsWithInfiniteQuery` for InfiniteQueryObserver
- `atomsWithMutation` for MutationObserver

그 외에도

- [Immer](https://jotai.org/docs/integrations/immer)
- [tRPC](https://jotai.org/docs/integrations/trpc)
- [URQL](https://jotai.org/docs/integrations/urql)
- [XState](https://jotai.org/docs/integrations/xstate)
- [Location](https://jotai.org/docs/integrations/location)
- [Cache](https://jotai.org/docs/integrations/cache)
- [Molecules](https://jotai.org/docs/integrations/molecules)
- [Optics](https://jotai.org/docs/integrations/optics)

라이브러리와의 Integration을 지원한다.

---

### 참고자료

- [https://velog.io/@ggong/상태-관리를-위한-라이브러리-jotai](https://velog.io/@ggong/%EC%83%81%ED%83%9C-%EA%B4%80%EB%A6%AC%EB%A5%BC-%EC%9C%84%ED%95%9C-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-jotai)
- https://blog.hwahae.co.kr/all/tech/tech-tech/6099
- https://yozm.wishket.com/magazine/detail/1663/
- [https://velog.io/@teo/프론트엔드에서-MV-아키텍쳐란-무엇인가요#flux-패턴의-한계](https://velog.io/@teo/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C%EC%97%90%EC%84%9C-MV-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94#flux-%ED%8C%A8%ED%84%B4%EC%9D%98-%ED%95%9C%EA%B3%84)
- https://codingbroker.tistory.com/133 - map & weakmap
- https://tech.toktokhan.dev/2021/04/28/context-mobx-redux/ - context 안 쓰는 이유
- https://solo5star.tistory.com/42- context 안 쓰는 이유