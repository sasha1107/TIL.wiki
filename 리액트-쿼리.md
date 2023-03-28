# react-query

# 장점
- 캐싱
- GET한 데이터에 대해 update를 하면 자동으로 GET을 다시 수행
- 데이터가 오래되었다고 판단되면 다시 GET (`invalidateQueries`)
- 동일 데이터를 여러 번 요청하면 한 번만 요청
- 무한 스크롤(Infinite Queries)
- 비동기 과정을 선언적으로 관리할 수 있다.
- 리액트 훅과 사용하는 구조가 비슷하다

(출처 : [기억보다 기록을](https://kyounghwan01.github.io/blog/React/react-query/basic/#react-query-%E1%84%8C%E1%85%A1%E1%86%BC%E1%84%8C%E1%85%A5%E1%86%B7))

# [설치](https://tanstack.com/query/v3/docs/react/installation)
- npm 
```bash
npm i react-query
```
- yarn
```bash
yarn add react-query
```
- CDN
```html
<script src="https://unpkg.com/react-query/dist/react-query.production.min.js"></script>
```

# 셋팅
**main.js**에서 `<App />` 전체를 `<QueryClientProvider>`로 감싸준다.

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'

const queryClient = new QueryClient()

ReactDOM.createRoot(document.getElementById('root') as HTMLElement).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </React.StrictMode>,
)
```

- `QueryClient`를 이용하여 `queryClient` 인스턴스를 만들어준다.
- `queryClient`를 `QueryClientProvider`의 props로 전달


# useQuery
- `GET` 요청을 위해 사용 (`POST`, `UPDATE`는 `useMutation`을 사용)
- 첫 번째 파라미터 : **`queryKey`**
    - 이후에 사용되는 캐싱이나 데이터 재요청 ,상태 변경 등 여러 곳에서 사용됨
    - useQuery를 여러 개 사용할 떄, 각각의 useQuery를 식별하기 위한 식별자
    - 문자열 혹은 배열의 형태
        - 배열로 넘기면
            - 0번 값은 `string` 값으로 다른 컴포넌트에서 부를 값이 들어감
            - 1번 값은 query 함수 내부에 파라미터로 해당 값이 전달
- 두 번째 파라미터 : **`queryFn`**
    - 비동기 통신하여 Promise를 반환하는 함수를 넣어줌(fetch / axios)
- return 값은 api의 성공, 실패 여부, api return 값을 포함한 객체

# state
|state|설명|
|-|-|
|stale|refetch가 이루어질 수 있는 상태, 신선하지 않은 상태, 데이터를 재요청해서 교체해야함, 컴포넌트가 마운트, 업데이트되면 데이터를 다시 요청한다.|
|fresh|신선한 상태, 데이터를 재요청해서 교체할 필요가 없음|
|fetching|fetch가 진행 중|
|inactive|사용하지 않는 쿼리. 일정 시간이 지나면 가비지 컬렉터가 캐시에서 제거한다|
|delete|가비지 컬렉터에 의해 캐시에서 제거된 쿼리|