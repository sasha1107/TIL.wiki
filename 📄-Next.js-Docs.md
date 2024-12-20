# Routing

## Defining Routes ~ Pages

- 폴더를 사용하여 라우트를 정의하는 파일 시스템 기반 라우터
- `page.js`에서 컴포넌트를 내보내는 방식으로 페이지를 정의
- 서버 컴포넌트가 default. 클라이언트 컴포넌트로도 설정 가능

## Pages and Layouts

### Layouts

- 여러 경로간 공유되는 UI
- state를 보존하고, interactivity를 유지하고, 리렌더링하지 않음
- children과 layout 간에 데이터를 전달할 수 없다.
  - 다만 동일한 데이터를 두번 이상 fetch할 수 있으며, 리액트는 성능에 영향을 주지 않고 요청을 자동으로 중복 제거
- 하위 segment에 접근할 수 없음.
  - `useSelectedLayoutSegment`
  - `useSelectedLayoutSegments`

#### Root Layout(required)

- app 디렉토리 최상위 레벨에 정의
- 필수
- html, body 태그를 포함해야 한다.

### Templates

- layout 파일과 유사
- layout과 차이점
  - layout
    - 경로 전체에 걸쳐 상태 유지
  - template
    - 탐색 시 각 하위 레이아웃에 대해 새 인스턴스를 만든다
    - 템플릿을 공유하는 경로 사이를 탐색할 때 컴포넌트의 새 인스턴스가 마운트되고, DOM 요소가 다시 생성되고, 상태가 유지되지 않으며. effect가 다시 동기화
- 써야할 케이스
  - useState, useEffect에 의존하는 기능 (ex. loggin page view, feedback form 페이지)
  - 기본 프레임워크 동작을 변경하고 싶을 때:
    ![image](https://github.com/user-attachments/assets/537c7436-b82c-4722-ba10-54e0bfcdfbeb)

### Metadata

- html head 내용 수정 가능 (title, meta tag)
- `metadata` object나 [`[generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata#generatemetadata-function)`](https://nextjs.org/docs/app/api-reference/functions/generate-metadata#generatemetadata-function)함수를 를 layout.js나 page.js에서 export 하여 정의

---

## Linking and Navigating

next에서 경로를 탐색하는 방법

### 1. <Link> 컴포넌트

- 권장하는 방법
- 스크롤 기본 동작 (스크롤 복원)
  - 새로운 경로 —> 최상단으로 스크롤
  - 뒤로가기/앞으로가기 → 스크롤 위치 유지
  - 이 기본동작 비활성하려면
    - Link `scroll` props → `false`로
    - `router.push()` / `router.replace()`에 `scroll: false`를 전달

### 2. useRouter 훅

- 클라이언트 컴포넌트에서 사용 가능
- Link로 구현 가능한 경우 Link 컴포넌트 사용을 권장

### 3. redirect 함수

- 서버 컴포넌트에서 사용 가능
- 클라이언트 컴포넌트에서도 호출 가능하지만..
  - 렌더링 프로세스 중에서 호출 가능
  - 이벤트 핸들러에서는 호출할 수 없음 —> 대신 useRouter 사용할 것
- 기본적으로 307 상태 코드 반환
- 서버 액션에 사용하면 303 상태 코드 반환 → POST 요청의 결과로 성공 페이지로 리디렉션하는데 사용
- **내부적으로 오류를 throw하므로 try/catch 외부에서 호출해야 함**
- 절대 경로 허용
- 렌더링 프로세스 전에 리디렉션하려면 next.config.js 또는 Middleware 사용하기

### 4. 네이티브 History API

- 페이지를 리로드하지 않고 브라우저 히스토리 스택을 업데이트 할 수 있다.
- [`[window.history.pushState](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState)`](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState)
  - 브라우저 히스토리 스택에 새 항목 추가
  - 이전 상태로 돌아갈 수 있다.
- [`[window.history.replaceState](https://developer.mozilla.org/en-US/docs/Web/API/History/replaceState)`](https://developer.mozilla.org/en-US/docs/Web/API/History/replaceState)
  - 브라우저 히스토리 스택의 현재 항목을 변경
  - 이전 상태로 돌아갈 수 없다.
  - 사용사례: 웹의 locale 변경

## Next에서 routing과 navigation 동작 방식

- 서버에서는 route segment 별로 자동으로 코드 스플리팅됨
- 클라이언트에서는 Next.js가 route segment를 prefetch 하고 캐시함

### 1. 코드 스플리팅

- 서버 컴폰넌트는 route segment 별로 자동 코드 스플리팅
- 현재 경로에 필요한 코드만 내비게이션에 로드

### 2. prefetching

- Link 컴포넌트의 기본 동작: 뷰포트에 요소가 표시될 때 자동으로 prefetch
  - Link 컴포넌트의 prefetch props의 값을 지정하지 않았거나 null로 지정한 경우: 기본 동작은 loading.js 사용법에 따라 달라짐
  - prefetch={null} 혹은 undefined
    - 렌더링된 컴포넌트의 '트리'에서 첫 번째 loading.js 파일까지의 경계까지만 프리페치, 30초 동안 캐시됩니다. 이렇게 하면 전체 동적 경로를 불러오는 데 드는 비용이 줄어들고, 즉각적인 로딩 상태를 표시하여 사용자에게 더 나은 시각적 피드백을 제공할 수 있습니다.
  - prefetch={false} → prefetch 비활성화
  - prefetch={true} → loading 바운더리를 넘어 전체 페이지 데이터를 프리페치
  - develop 환경에서는 prefetch되지 않음
- router.prefetch(): programmaticallyg하게 prefetch하기(useRouter 훅)

### 3. 캐싱

- 라우터 캐시가 있다. (in-memory client-side cache)
- 탐색 시 서버에 새로 요청하는 대신 캐시를 최대한 재사용

### 4. Partial Rendering

- 변경되는 경로 세그먼트만 클라이언트에서 다시 렌더링되고 공유되는 세그먼트는 유지

### 5. Soft Navigation

- partial rendering
- 탐색 중에 react state를 유지할 수 있도록 해준다.

### 6. 뒤로가기, 앞으로가기

- 스크롤 위치 유지
- 라우터 캐시에서 route segment 재사용

### 7. page 디렉토리와 app 디렉토리 간 라우팅

## Loading UI and Streaming

- React Suspense 사용됨
- loading.js

### Suspense로 스트리밍하기

- SSR의 단계
  1. 지정된 페이지의 모든 데이터를 서버에서 가져옴
  2. 서버는 페이지의 HTML을 렌더링
  3. 페이지의 HTML, CSS, JavaScript가 클라이언트로 전송
  4. 생성된 HTML, CSS를 사용하여 non-interactive UI 표시
  5. React는 hydrate를 해서 UI를 상호작용 가능하도록 한다.
- 페이지가 사용자에게 표시되기 전에 서버에서 모든 fetching을 완료해야 함.
- 스트리밍을 사용하면 페이지의 HTML을 더 작은 청크로 나누고 서버에서 클라이언트로 해당 청크를 점진적으로 전송할 수 있다.
- 스트리밍이란: 경로를 더 작은 청크로 나누고 준비되는 대로 서버에서 클라이언트로 점진적으로 스트리밍할 수 있는 데이터 전송 기술
- SEO — 스트리밍된 응답의 첫 부분에 head태그가 포함되도록 보장함, → 스트리밍은 서버에서 렌더링되므로 SEO에 영향을 미치지 않음

## Error Handling

- error.js —> Fallback 컴포넌트로 사용
- React Error Boundary 자동으로 래핑
  - 에러 바운더리 내에서 에러가 발생하면 폴백 컴포넌트가 렌더링
- 에러 컴포넌트는 오류를 복구하는 기능을 표시할 수 있다.

### Error 복구

- reset 함수를 사용하여 사용자에게 에러 복구를 시도하라는 메시지 표시할 수 있다.
  - 이 함수가 실행되면 에러 바운더리의 내용을 다시 렌더링 하려고 시도

### Layout에서 에러 핸들링

- error.js에서 같은 세그먼트의 layout.js나 template.js의 에러를 캐치하지 못함
  - → 부모 세그먼트의 error.js or global-error.js에서 처리

### RootLayout에서 에러 핸들링

- app/global-error.js에서 처리
- global-error.js
  - html, body 태그를 정의해야 한다. (RootLayout 처럼)
  - 프로덕션에서만 활성화

### 서버 에러 핸들링

- 서버 컴포넌트 내에서 오류가 발생하면 Next.js에서는 Error 객체를 가장 가까운 error.js에 error prop으로 전달
  - 여기서 Error 객체는 민감한 정보를 제외하고 `message`, `digest` property만 포함된다.
  - 오류에 포함된 잠재적으로 민감한 세부 정보가 클라이언트에 유출되는 것을 방지하기 위한 보안 예방 조치
  - 개발 환경에서는 오류 객체가 직렬화되며 디버깅을 쉽게 할 수 있도록 원래의 오류 메시지 포함.

## Redirecting

### `redirect`

- 목적: mutation 혹은 이벤트 후 user redirect
- Where: 서버 컴포넌트, 서버 액션, route handlers
- Status Code: 307 (temporary redirect), 303 (Server Action)
- 내부적으로 error를 throw하므로 try/catch 외부에서 호출해야 함
- 렌더링 프로세스 중 클라이언트 컴포넌트에서 호출할 수 있지만, 이벤트 핸들러에서는 호출할 수 없다. -> 대신 useRouter 사용
- 렌더링 프로세스 전에 리디렉션하려면 next.config.js 또는 Middleware 사용

### `parmanentRedirect`

- 목적: mutation 혹은 이벤트 후 user redirect
- Where: 서버 컴포넌트, 서버 액션, route handlers
- Status Code: 308 (permanent)
- 사용자를 다른 URL로 **영구적으로** 리디렉션
- 사용예시) 사용자 username 변경 후 사용자 프로필 URL을 업데이트하는 증 엔티티의 canonical URL을 변경 또는 이벤트 이후 자주 사용

### `useRouter`

- 목적: 클라이언트 사이드 navigation
- Where: 클라이언트 컴포넌트 내 이벤트 핸들러
- Status Code: N/A
- 프로그래밍 방식으로 탐색할 필요 없는 경우 `<Link>` 컴포넌트 사용하기

### `redirects` in `next.config.js`

- 목적: path를 기반으로 들어오는 요청 리디렉션
- Where: `next.config.js`
- Status Code: 307 (temporary redirect), 308 (permanent)
- 요청 경로를 destination 경로로 리디렉션
- 페이지 URL 구조를 변경하거나 미리 알고 있는 리디렉션 목록이 있을 때 유용
- 플랫폼에 따라 개수 제한이 있을 수 있다.

### `NextResponse.redirect`

- 목적: 조건에 따라 요청 리디렉션
- Where: Middleware
- Status Code: Any
- 요청이 완료되기 전에 코드를 실행할 수 있다.
- 요청에 따라 `NextResponse.redirect`를 사용하여 다른 URL로 리디렉션
- 조건(인증, 세션 관리 등)에 따라 사용자를 리디렉션하거나 리디렉션 횟수가 많은 경우 유용
- 실행시점: nextjs.config.js의 redirects -> Middleware -> 렌더링 프로세스

---

## 대규모 리디렉션 관리

- 많은 수의 리디렉션(1000개 이상)을 관리하려면 Middleware를 사용하는 것을 고려할 수 있다.

### 1. 리디렉션 맵 생성

- 리디렉션 맵은 데이터 베이스(key-value store) 또는 JSON 파일에 저장
- Middleware에서 데이터 베이스에서 읽고 들어오는 요청에 따라 사용자를 리디렉션

### 2. data lookup 성능 최적화

- 들어오는 모든 요청에 대해 대규모 데이터셋을 읽어오는 것은 느리고 비용이 많이 들 수 있다.
- 최적화하기
  - Vercel Edge Config 또는 Redis와 같이 빠른 읽기에 최적화된 데이터 베이스 사용
  - [Bloom filer](https://en.wikipedia.org/wiki/Bloom_filter)와 같이 데이터 조회 전략을 사용하여 대용량 리디렉션 파일이나 데이터베이스를 읽기 전에 리디렉션이 존재하는지 효율적으로 확인
  - [npm bloom_filters](https://www.npmjs.com/package/bloom-filters)

## Route Groups

- app router에서 route group을 사용하여 폴더가 URL 경로에 포함되지 않도록 할 수 있다.
- URL 경로 구조에 영향을 주지 않고 route segment와 프로젝트 파일을 논리적 그룹으로 구성할 수 있다.
- 사용 사용사례
  - 사이트 섹션, 의도, 혹은 팀 별로 route를 그룹화
  - 동일한 route segment 레벨에서 중첩 레이아웃 활성화
  - 공통 세그먼트의 특정 경로에 로딩 스켈레톤 추가하기 (`loading.js`)
- 그룹화된 경로들은 유일해야 한다. (겹치면 안됨)

### 컨벤션

> 폴더 이름을 괄호로 묶어 route group 생성
>
> `(folderName)`

- routing group 이름은 정리를 위한 것 외에는 특별한 의미가 없음.

## Project Organization

### 안전한 colocation by default

### 프로젝트 구성 기능

#### private folders

- 폴더명 앞에 언더바를 붙야 비공개 폴더를 만들 수 있다.
- 비공개폴더와 그 모든 하위 폴더들은 라우팅에서 제외됨.
- 앱 디렉토리는 기본적으로 안전하게 코로케이션할 수 있으므로 비공개폴더가 필요하지 않다.
- 그러나 다음 경우 유용
  - UI 로직과 라우팅 로직 분리
  - 프로젝트 및 Next.js 에코시스템 전반에서 내부 파일을 일관되게 구성
  - 코드 에디터에서 파일 정렬 및 그룹화
  - Next.js 파일 규칙과의 이름 지정 충돌 가능성 방지
- 폴더 이름 앞에 `%5F`(밑줄의 URL 인코딩 형식)를 붙여서 밑줄로 시작하는 URL 세그먼트를 만들 수 있다: `%5FfolderName`

#### Route Groups

- 사이트 섹션, 의도, 혹은 팀 별로 route를 그룹화
- 동일한 route segment 레벨에서 중첩 레이아웃 활성화

#### `src` 디렉토리

- `src` 디렉토리(`app` 디렉토리를 포함한)를 선택적으로 구성할 수 있다.
- 프로젝트 루트에 있는 프로젝트 구성 파일에서 애플리케이션 코드가 분리

#### Module Path Aliases

- Next.js는 모듈 경로 별칭을 지원
- 깊게 충첩된 프로젝트 파일에서 import를 쉽게 관리

```js
// before
import { Button } from "../../../components/button";

// after
import { Button } from "@/components/button";
```

### 프로젝트 구성 전략

#### 프로젝트 파일을 app 디렉토리 바깥에 두기

- 모든 애플리케이션 코드를 프로젝트 루트의 공유 폴더에 저장하고
- 앱 디렉토리는 순전히 라우팅 목적으로만 유지

#### 프로젝트 파일을 app 디렉토리 내의 최상위 폴더에 두기

- 모든 애플리케이션 코드를 앱 디렉터리의 루트에 있는 공유 폴더에 저장

#### 기능 또는 경로 별로 프로젝트 파일 분할

- 전역적으로 공유되는 애플리케이션 코드를 루트 앱 디렉토리에 저장
- 이를 사용하는 경로 세그먼트에 보다 구체적인 애플리케이션 코드를 분할

## Dynamic Routes

- 정확한 세그먼트 이름을 미리 알리 못하고 동적 데이터로 경로를 생성
- 요청 시 채워지거나 빌드 시 prerender되는 동적 세그먼트

### 컨벤션

> 폴더 이름을 대괄호로 묶어 생성
>
> `[folderName]`

- 동적 세그먼트는 `layout`, `page`, `route`, `generateMetadata` 함수에 `params` 라는 props로 전달됨
- 🌟Next.js 15 - params 프로퍼티는 promise이기 때문에 async/await를 사용하거나 React use를 사용해야 한다.
- 이전 버전과의 호환성을 위해 Next.js 15에서는 여전히 동기식으로 엑세스할 수 있지만 이 동작은 향후 deprecated될 예정
- 버전 14 이하에서 params는 동기식 props

### `generateStaticParams`

- 온디맨드가 아닌 **빌드 시점에 정적으로** 경로를 생성
- `generateStaticParams` 내에서 `fetch`를 사용하면 요청이 자동으로 메모화됨.

### Catch-all Segments

> `[...folderName]`

- 모든 후속 세그먼트를 포함하도록 함

| Route                        | Example URL   |                             | params |
| ---------------------------- | ------------- | --------------------------- | ------ |
| `app/shop/[...slug]/page.js` | `/shop/a`     | `{ slug: ['a'] }`           |
| `app/shop/[...slug]/page.js` | `/shop/a/b`   | `{ slug: ['a', 'b'] }`      |
| `app/shop/[...slug]/page.js` | `/shop/a/b/c` | `{ slug: ['a', 'b', 'c'] }` |

### Optional Catch-all Segments

> `[[...folderName]]`

- 이중 대괄호 안에 포함하여 선택사항으로 만들 수 있다.
- 매개변수가 없는 경로도 일치 (`/shop`)

### 타입스크립트

- params 타입 -> 15 버전에서부터 Promise로 변경됨

```tsx
// 15 버전 이전
export default function Page({ params }: { params: { slug: string } }) {
  return <h1>My Page</h1>;
}
```

```tsx
export default async function Page({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  return <h1>My Page</h1>;
}
```

-> 향후 타입스크립트 플러그인에 의해 자동으로 수행될 수 있다.

## Parallel Routes

병렬 경로를 사용하면 동일한 레이아웃 내에서 하나 이상의 페이지를 동시에 또는 조건부로 렌더링할 수 있다.

### Slots

- 병렬 경로는 named slot을 사용하여 만들어짐.
- 컨벤션: `@folderName`
- 슬롯은 shared parent layout에 props로 전달됨
- 슬롯은 route segment가 아니며 url 구조에 영향을 미치지 않음

![image](https://github.com/user-attachments/assets/507b3299-4dac-4d2d-a22a-20a8fad8aa7e)

```tsx
export default function Layout({
  children,
  team,
  analytics,
}: {
  children: React.ReactNode;
  analytics: React.ReactNode;
  team: React.ReactNode;
}) {
  return (
    <>
      {children}
      {team}
      {analytics}
    </>
  );
}
```

### Acive state and navigation

- 기본적으로 Next.js는 각 슬록의 활성상태(active state)를 추적한다.
- 그러나 슬롯 내에 렌더링되는 콘텐츠는 navigation 유형에 따라 달라진다.

**Soft Navigation**

- 변경된 경로 세그먼트만 다시 부분적으로 렌더링하는 것
- 클라이언트 navigation 중에 Next.js는 partial render를 수행하여 슬롯 내의 하위 페이지를 변경하는 동시에 다른 슬롯의 활성 하위 페이지가 현재 URL과 일치하지 않더라도 이를 유지.

**Hard Navigation**

- 전체 체이지 로드(브라우저 새로고침) 후 Next.js는 현재 URL과 일치하지 않는 슬롯의 활성 상태를 확인할 수 없다.
- 대신 일치하지 않는 슬롯에 대해 `default.js` 파일을 렌더링하거나, `default.js` 파일이 존재하지 않는 경우 `404`를 렌더링한다.

#### `default.js`

- 초기 로드 혹은 전체 페이지를 다시 로드하는 동안 일치하지 않는 슬롯에 대한 폴백으로 렌더링할 파일

#### `useSelectedLayoutSegment(s)`

- 슬롯 내에서 active 경로 세그먼트를 읽을 수 있는 `parallelRoutesKey` 매개변수를 허용한다.

### 예시

#### Conditional Routes

- 병렬 경로를 사용하여 user role에 따라 조건부로 경로를 렌더링할 수 있다.
- 예) admin, user 역할에 대해 다른 대시보드 페이지를 렌더링할 수 있다.

#### Tab Groups

- 슬롯 안에 `layout`을 추가하여 사용자가 슬롯을 독립적으로 탐색할 수 있도록 할 수 있다.
- 이 기능은 탭을 만들 때 유용하다.

#### 모달

- 병렬 경로를 Intercepting Route와 함께 사용하여 _딥링킹을 지원하는 모달_(?)을 만들 수 있다.
- 이를 통헤 모달을 만들 때의 다음과 같은 일반적인 문제를 해결할 수 있다.
  - URL을 통해 모달 컨텐츠를 공유할 수 있게 만들ㄹ기
  - 페이지가 새로고침될 때 모달을 닫는 대신 Context 유지하기
  - 뒤로가기 탐색 시 이전 경로로 이동하지 않고 모달 닫기
  - 앞으로가기 탐색 시 모달 다시 열기

## Intercepting Routes

- 현재 표기되는 페이지의 레이아웃을 그대로 사용하면서 화면 상에 표현되는 url에 따라 추가적인 뷰를 그릴 수 있게 합니다.
- 사용자가 다른 컨텍스트로 전환하지 않고 경로의 콘텐츠를 표시하려는 경우 유용

### 컨벤션

> `(..)folderName`

- `(..)` 표기 시에 한 디렉토리 위의 route를 인터셉트 하며
- `(...)` 표기 시 app 디렉토리를 기준으로 relative path를 인터셉트 합니다.

### 예시

![image](https://github.com/user-attachments/assets/ca7d20ad-aefa-4a88-8647-61209df5cfbc)

- 이를 통헤 모달을 만들 때의 다음과 같은 일반적인 문제를 해결할 수 있다.
  - URL을 통해 모달 컨텐츠를 공유할 수 있게 만들ㄹ기
  - 페이지가 새로고침될 때 모달을 닫는 대신 Context 유지하기
  - 뒤로가기 탐색 시 이전 경로로 이동하지 않고 모달 닫기
  - 앞으로가기 탐색 시 모달 다시 열기
    [Intercepting Routes Example](https://nextgram.vercel.app/)

## Route Handlers

- app 디렉토리 내에서만 사용 가능

### 컨벤션

> app 디렉터리 내의 `route.js` 파일에 정의

- 지원 메서드
  - GET
  - POST
  - PUT
  - DELETE
  - PATCH
  - HEAD
  - OPTIONS
  - 그 외 지원하지 않는 메서드가 호출되면 `405 Method Not Allowed` 반환

### Behavior

#### 캐싱

- 기본적으로 캐시되지 않는다.
- `GET` 메서드에 대해 캐싱을 선택할 수 있다. (다른 메서드는 캐시되지 않음)
- `GET` 메서드를 캐시하려면 라우터 핸들러 파일에 `export const dynamic = 'force-static'` 다음과 같이 추가

#### Special Route Handlers

- `sitemap.ts`, `opengraph-image.tsx`, `icon.tsx` 등
- 동적 api 또는 dynamic config options를 사용하지 않는 한 기본적으로 정적으로 유지

#### 라우트

- route를 가장 낮은 수준의 라우팅 primitive로 간주할 수 있다.
- `page.js`와 동일한 경로에 `route.js` 파일이 있을 수 없다.

### 예시

#### 캐시 revalidating

```ts
export const revalidate = 60;

export async function GET() {
  const data = await fetch("https://api.vercel.app/blog");
  const posts = await data.json();

  return Response.json(posts);
}
```

#### 쿠키

- `next/header` 의 `cookies`로 쿠키를 읽거나 설정할 수 있다.
- 또한 [`Set-Cookie`](https://developer.mozilla.org/ko/docs/Web/HTTP/Headers/Set-Cookie) 헤더를 사용해서 새 `Response`를 반환할 수도 있다

```ts
import { cookies } from "next/headers";

export async function GET(request: Request) {
  const cookieStore = await cookies();
  const token = cookieStore.get("token");

  return new Response("Hello, Next.js!", {
    status: 200,
    headers: { "Set-Cookie": `token=${token.value}` },
  });
}
```

- 기본 웹 API를 사영하여 요청에서 쿠키를 읽을 수도 있다.

```ts
import { type NextRequest } from "next/server";

export async function GET(request: NextRequest) {
  const token = request.cookies.get("token");
}
```

## Middleware

- 요청이 완료되기 전에 코드를 실행할 수 있다.
- 그 다음 들어오는 요청에 따라 rewriting, redirecting, request/response header 수정 등을 수행할 수 있다.
- 미들웨어는 캐시된 콘텐츠와 경로가 일치하기 전에 실행

### 유즈케이스

- 인증 및 권한 부여: 특정 페이지 또는 API 경로에 대한 액세스 권한을 부여하기 전에 사용자 신원을 확인하고 세션 쿠키를 확인한다.
- 서버 사이드 리다이렉트: 특정 조건(user role, locale 등)에 따라 서버 수준에서 사용자를 리디렉션
- path rewriting: 요청 속성에 따라 API 경로 또는 페이지의 경로를 동적으로 다시 작성하여 A/B 테스트, 기능 롤아웃(?) 또는 레거시 경로를 지원
- 봇 탐지: 봇 트래픽을 감지하고 차단하여 리소스 보호
- 로깅 및 분삭: 페이지 또는 APi로 처리하기 전에 요청 데이터를 캡쳐하고 분석하여 인사이트를 확보할 수 있음
- 기능 플래그 지정: 원활한 기능 출시 또는 테스트를 위해 동적으로 기능을 활성화/비활성화

### 미들웨어가 부적합한 케이스

- 복잡한 데이터 페칭 및 조작: 미들웨어는 직접적인 데이터 페칭이나 조작을 위해 설계되지 않음 -> route handler 또는 서버사이드 유틸리티 내에서 수행
- 무거운 계산 작업: 미들웨어는 가볍고 빠르게 응답해야 함. 그렇지 않으면 페이지 로드가 지연될 수 있다. -> 무거운 계산 작업이나 장기간 실행되는 프로세스는 전용 라우트 핸들러 내에서 수행해야 한다.
- 광범위한 세션 관리: 미들웨어는 기본적인 세션 작업을 관리할 수 있지만, 광범위한 세션 관리는 전용 인증 서비스 또는 라우트 핸들러 내에서 관리해야 한다.
- 데이터 베이스 직접적인 조작: 미들웨어 내에서 직접 데이터베이스 작업을 수행하는 것은 권장되지 않음 --> 라우터 핸들러, 서버 사이드 유틸 내에서 수행

### 컨벤션

> `middleware.ts` 파일에 정의

- 프로젝트 당 하나의 `middleware.ts` 파일만 지원되지만
- 미들웨어 로직을 모듈식으로 구성할 수 있다.
- 미들웨어 기능을 별도의 `.ts` 파일로 분리하여 main `middleware.ts` 파일에서 import하여 사용할 수 있다.

### 경로 매칭

- 미들웨어는 프로젝트의 모든 경로에 대해 호출됨
- 따라서 특정 경로를 정확하게 타겟팅하거나 제외하려면 matcher를 사용
- 실행 순서
  1. `next.config.js`의 `headers`
  2. `next.config.js`의 `redirects`
  3. **Middleware**
  4. `next.config.js`의 `beforeFiles`(rewrites)
  5. 파일시스템 Routes
  6. `next.config.js`의 `afterFiles`(rewrites)
  7. Dynamic Routes
  8. `next.config.js`의 `fallback`(rewrites)

#### Matcher

- `matcher`를 사용하여 특정 경로에서 실행되도록 미들웨어를 필터링
- 단일 경로/여러 경로(배열로) 매치시킬 수 있다.
- 정규식 허용
- `missing` 또는 `has` 배열을 조합하여 특정 요청에 대해 미들웨어를 우회할 수 있다.

```ts
export const config = {
  matcher: ["/about/:path*", "/dashboard/:path*"],
};
```

#### Conditional Statements

```ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  if (request.nextUrl.pathname.startsWith("/about")) {
    return NextResponse.rewrite(new URL("/about-2", request.url));
  }

  if (request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.rewrite(new URL("/dashboard/user", request.url));
  }
}
```

### NextResponse

- `redirect`: 들어오는 요청을 다른 URL로 리디렉션
- `rewrite`: 들어오는 요청을 주어진 URL을 표시하여 rewrite
- API Routes, getSeverSidePorps, rewrite 대상에 대한 요청 헤더 설정
- 응답 쿠키 설정
- 응답 헤더 설정

---

- 미들웨어에서 응답을 생성하려면..
  - 응답을 생성하는 경로(페이지 또는 라우트 핸들러)로 rewrite
  - NextResponse를 직접 반환

### 쿠키 사용

- 쿠키는 일반 헤더이다.
- 요청 시에는 `Cookie` 헤더에 저장됨
- 응딥 시에는 `Set-Cookie` 헤더에 저장됨
- `NextRequest`, `NextResponse`에서 쿠키를 읽고 쓸 수 있다.
- request
  - cookies의 메서드: `get`, `set`, `delete`, `getAll`, `has`, `clear`
- respose
  - cookies의 메서드: `get`, `getAll`, `set`, `delete`

### 헤더 설정

- `NextResponse` API를 사용하여 요청 및 응답 헤더를 설정할 수 있다.(Next 13 부터)

```ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  // Clone the request headers and set a new header `x-hello-from-middleware1`
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-hello-from-middleware1", "hello");

  // You can also set request headers in NextResponse.next
  const response = NextResponse.next({
    request: {
      // New request headers
      headers: requestHeaders,
    },
  });

  // Set a new response header `x-hello-from-middleware2`
  response.headers.set("x-hello-from-middleware2", "hello");
  return response;
}
```

### CORS

- 미들웨어에서 CORS 헤더를 설정하여 `simple`, `preflight` 요청을 포함한 Cross-origin 요청을 허용할 수 있다.
- Route handler에서 개별 경로에 대한 CORS 헤더를 구성할 수 있다.

```ts
import { NextRequest, NextResponse } from "next/server";

const allowedOrigins = ["https://acme.com", "https://my-app.org"];

const corsOptions = {
  "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type, Authorization",
};

export function middleware(request: NextRequest) {
  // Check the origin from the request
  const origin = request.headers.get("origin") ?? "";
  const isAllowedOrigin = allowedOrigins.includes(origin);

  // Handle preflighted requests
  const isPreflight = request.method === "OPTIONS";

  if (isPreflight) {
    const preflightHeaders = {
      ...(isAllowedOrigin && { "Access-Control-Allow-Origin": origin }),
      ...corsOptions,
    };
    return NextResponse.json({}, { headers: preflightHeaders });
  }

  // Handle simple requests
  const response = NextResponse.next();

  if (isAllowedOrigin) {
    response.headers.set("Access-Control-Allow-Origin", origin);
  }

  Object.entries(corsOptions).forEach(([key, value]) => {
    response.headers.set(key, value);
  });

  return response;
}

export const config = {
  matcher: "/api/:path*",
};
```

### Response 생성

- 미들웨어에서 `Response`/`NextResponse`를 반환하여 직접 응답할 수 있다.
- Next 13부터 가능

```ts
import type { NextRequest } from "next/server";
import { isAuthenticated } from "@lib/auth";

// Limit the middleware to paths starting with `/api/`
export const config = {
  matcher: "/api/:function*",
};

export function middleware(request: NextRequest) {
  // Call our authentication function to check the request
  if (!isAuthenticated(request)) {
    // Respond with JSON indicating an error message
    return Response.json(
      { success: false, message: "authentication failed" },
      { status: 401 }
    );
  }
}
```

#### `waitUntil`, `NextFetchEvent`

- `NextFetchEvent`
  - 네이티브 `FetchEvent`를 확장
  - `waitUntil` 메서드를 포함
    - 프로미스를 인수로 받아 프로미스가 settle될 때까지 미들웨어의 수명을 연장
    - 이 작업은 백그라운드에서 작업을 수행할 때 유용

```ts
import { NextResponse } from "next/server";
import type { NextFetchEvent, NextRequest } from "next/server";

export function middleware(req: NextRequest, event: NextFetchEvent) {
  event.waitUntil(
    fetch("https://my-analytics-platform.com", {
      method: "POST",
      body: JSON.stringify({ pathname: req.nextUrl.pathname }),
    })
  );

  return NextResponse.next();
}
```

### 고급 미들웨어 플래그

```js
// next.config.js
module.exports = {
  skipMiddlewareUrlNormalize: true,
  skipTrailingSlashRedirect: true,
};
```

- `skipMiddlewareUrlNormalize` (13.1부터)
  - URL 정규화를 비활성화
  - 이렇게 하면 직접 방문과, client transtition을 동일하게 처리할 수 있다.
- `skipTrailingSlashRedirect` (13.1부터)
  - 후행 슬래시를 추가하거나 제거하기 위한 리디렉션을 비활성화
  - 이렇게 하면 미들웨어 내부에서 사용자 커스텀 처리를 통해 일부 경로에는 후행 슬래시를 유지하지만 다른 경로에는 유지하지 않도록 할 수 있으므로 점진적 마이그레이션이 더 쉬워진다.

### 유닛 테스팅(experimental Next 15.1~)

- `next/experimental/testing/server` 패키지에 미들웨어 파일을 유닛 테스트하는 데 도움이 되는 유틸리티가 포함
- 유닛테스트 미들웨어는 코드가 프로덕션 환경에 도달하기 전에 원하는 경로에서만 실행되고 사용자 커스텀 라우팅 로직이 의도대로 작동하는지 확인하는데 도움이 됨.
- `unstable_doesMiddlewareMatch` 함수를 사용하여 제공된 URL, 헤더 및 쿠키에 대해 미들웨어가 실행될지 여부를 확인할 수 있다.

```ts
import { unstable_doesMiddlewareMatch } from "next/experimental/testing/server";

expect(
  unstable_doesMiddlewareMatch({
    config,
    nextConfig,
    url: "/test",
  })
).toEqual(false);
```

- 전체 미들웨어 함수도 테스트할 수 있다.

```ts
import { isRewrite, getRewrittenUrl } from "next/experimental/testing/server";

const request = new NextRequest("https://nextjs.org/docs");
const response = await middleware(request);
expect(isRewrite(response)).toEqual(true);
expect(getRewrittenUrl(response)).toEqual("https://other-domain.com/docs");
// getRedirectUrl could also be used if the response were a redirect
```

### 런타임

- 미들웨어는 현재 **Edge 런타임**과 호환되는 API만 지원
  - 보다 제한된 API 집합을 포함
  - 모든 Node.js의 API를 지원하지 않는다.
  - Edge Runtime은 ISR을 지원하지 않는다.
- Node.js 전용 API는 지원되지 않습니다.
  - 모든 Node.js API 및 에코시스템의 호환 패키지에 엑세스힐 수 있는 런타임

# Caching

### Overview

| 메커니즘            | 무엇              | 어디       | 목적                                         | 기간                      |
| ------------------- | ----------------- | ---------- | -------------------------------------------- | ------------------------- |
| Request Memoization | 함수 리턴값       | 서버       | 리액트 컴포넌트 트리에서 데이터를 재사용     | request 라이프사이클 동안 |
| Data Cache          | 데이터            | 서버       | 유저 request 및 배포 전반에 걸쳐 데이터 저장 | 영구적(재검증 가능)       |
| Full Route Cache    | HTML, RSC payload | 서버       | 렌더링 비용 절감, 성능 향상                  | 영구적(재검증 가능)       |
| Router Cache        | RSC payload       | 클라이언트 | navigation 시 서버 요청 감소                 | 유저 세션 or Time-based   |

기본적으로 넥스트는 성능을 개선하고 비용을 절감하기 위해 가능한 한 많이 캐시한다. 즉 사용자가 옵트 아웃하지 않는 한 경로가 정적으로 렌더링되고 데이터 요청이 캐시된다.
아래 다이어그램은 기본 캐싱 동작을 보여준다:

![image](https://github.com/user-attachments/assets/e36cb964-4c38-44b4-8193-34aa06d011ed)


- 빌드 타임에 경로가 정적으로 렌더링되는 경우
- 정적 경로가 처음 방문 경우

캐싱 동작은 '경로가 정적으로 렌더링되는지', '동적으로 렌더링되는지', '데이터가 캐시되지 않는지', '요청이 초기 방문의 일부인지 또는 후속 탐색의 일부인지'에 따라 달라진다.
유즈케이스에 따라 개별 경로 및 데이터 요청에 대한 캐싱 동작을 구성할 수 있다.
