# CSS Selector

## 1. 전체 **선택자 (Universal Selector)**

- 문서 전체에 공통적으로 값을 지정
- 전체 선택자는 `*` (에스터리스크)을 사용

```css
* {
  margin: 0 auto;
}
```

## 2. 타입 **선택자 (Type Selector)**

- 태그 이름 지정
- 모든 해당 태그에 속성을 적용합니다.

```css
p {
  color: red;
}
```

## 3. 아이디 선택자 (ID Selector)

- **id 속성**
  - 문서 내에서 유일 → 해당 요소를 유일하게 식별할 때 사용
  - 한 요소에서 id를 중복해서 사용할 수 없음
    ```html
    <!-- id는 불가 -->
    <div id="one two three">
      <!--class는 가능-->
      <div class="one two three"></div>
    </div>
    ```
- id 이름 컨벤션
  - ‘`_`’ (언더바), ‘`-`’(하이픈)으로 시작
  - css에서 캐멀케이스는 쓰지 않음
- id 선택자
  - `#`
    ```css
    #blue {
      color: blue;
    }
    ```
- id 속성을 이용하면 **해쉬 링크**를 만들 수 있다.
  - `<a href="#id>`
  - 다른 페이지로 이동하는 링크가 아닌 현재 페이지에서 이동

## 4. 클래스 선택자 (Class Selector)

- id 속성과 마찬가지로 해당 요소를 식별할 때 사용
  | id 속성             | class 속성                 |
  | ------------------- | -------------------------- |
  | 한 페이지에 하나만  | 한 페이지에 여러개 가능    |
  | 한 태그에 한 아이디 | 한 태그에 여러 클래스 가능 |
- class 명 컨벤션
  - 알파벳 또는 `_` (언더바), `-`(하이픈)으로 시작
  - 직관적, 간단명료

```css
.red {
	color: blue;
}

/* 클래스 중복 가능 */
<p class="one two three">
```

## 5. 선택자 목록 (**[Selector list](https://developer.mozilla.org/en-US/docs/Web/CSS/Selector_list)**)

- 여러 선택자 같이 스타일 지정
- 콤마 `,` 로 선택자를 연결

```css
h1 {
  color: red;
}
h2 {
  color: red;
}
h3 {
  color: red;
}

h1,
h2,
h3 {
  color: red;
}
```

---

# 선택자 우선순위

**선택자 우선순위의 3가지 원칙**

1. 후자 우선의 원칙
2. 구체성의 원칙
3. 중요성의 원칙

## 1. 후자 우선의 원칙

- 동일한 선택자가 연속으로 사용되었을 경우 후자가 우선합니다.

```html
<!DOCTYPE html>
<html lang="ko">
  <head>
    <style>
      p {
        color: red;
        font-size: 20px;
      }

      p {
        color: green;
      }
    </style>
  </head>

  <body>
    <p>
      Lorem ipsum dolor, sit amet consectetur adipisicing elit. Qui, dolor
      voluptatem inventore deleniti eligendi omnis corporis iste adipisci
      consectetur ad officia quasi, doloribus fuga? Expedita error ad sunt
      reiciendis sapiente.
    </p>
  </body>
</html>
```

- p의 color가 green으로 덮어씌워짐

## 2. 구체성(Specificity)의 원칙

- Specificity → 특이성/명시도/구체성
- 더 구체적으로 작성된 선택자가 우선한다.

```html
<head>
  <style>
    p.color-red {
      color: red;
      font-size: 20px;
    }

    p {
      color: green;
    }
  </style>
</head>

<body>
  <p class="color-red">
    Lorem, ipsum dolor sit amet consectetur adipisicing elit. Praesentium, dolor
    repudiandae tempora consequatur maxime animi ad! Quibusdam beatae laudantium
    itaque eos, cupiditate vero reiciendis assumenda natus reprehenderit eveniet
    at enim?
  </p>
</body>
```

→ `p` < `p.color-red` 더 구체적이므로 우선됨!

### 2.1 가중치

- 구체적인 정도를 판단하는 수치

**⚠️ 가중치 비교**

> id > class > 타입

### 2.2 우선 순위 계산

- 가중치 점수가 있어 이를 기반으로 우선순위를 계산

| 선택자                        | 가중치 점수 |
| ----------------------------- | ----------- |
| inline-style                  | 1000점      |
| id 선택자                     | 100점       |
| class, 가상클래스, 속성선택자 | 10점        |
| 타입, 가상요소 선택자         | 1점         |
| 전체선택자 ( \* )             | 0점         |

- 같은 점수 일때?
  - 클래스 선택자가 아무리 많더라고 하더라도 아이디 선택자를 넘어가지 못함
    - class 10개 < id 1개
    - class 100개 < id 1개
- 가중치 계산 사이트
  [Specificity Calculator](https://specificity.keegan.st/)

## 3. 중요성의 원칙

- `!important`
  - 절대적인 우선순위.
  - 가중치 점수를 무시하고 무조건적인 우선 순위
  - 사용 자제
  - inline css 보다 우선!

```css
.one {
  color: red !important;
}
```

---

# CSS Box Model

# 1. 박스 모델

![Untitled](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/Untitled.png)

- **콘텐츠(content) 박스**
  - 요소의 콘텐츠가 표시되는 영역
  - [width](https://developer.mozilla.org/ko/docs/Web/CSS/width) , [height](https://developer.mozilla.org/ko/docs/Web/CSS/height) 속성을 사용해서 크기 제어
- **패딩(padding) 박스**
  - content와 border 사이의 공간
  - [padding](https://developer.mozilla.org/ko/docs/Web/CSS/padding)과 관련 속성을 사용해 패딩 크기 제어
- **보더(border) 박스**
  - content와 padding을 둘러싸는 테두리
  - [border](https://developer.mozilla.org/ko/docs/Web/CSS/border)와 관련 속성을 사용하여 보더의 크기, 스타일 제어
- **마진(margin) 박스**
  - border 바깥 쪽 영역
  - 요소와 요소 사이의 공백 역할
  - [margin](https://developer.mozilla.org/ko/docs/Web/CSS/margin)과 관련 속성을 사용하여 마진 크기 제어

---

# 2. 박스의 유형

![튜토리얼로 배우는 HTML&CSS](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/Untitled%201.png)

## 2.1 블록 박스

- 사용 가능한 공간 양 옆으로 100% 사용
- 사용하지 못하는 공간은 마진 영역으로 채운다. 상위 콘테이너에서 사용 가능한 공간을 채웁니다.
- `width` , `height` 를 사용하여 스타일을 컨트롤
- `padding` ,`margin`, `border` 속성을 사용하여 스타일을 컨트롤

## 2.2 인라인 박스

- 기본적으로 컨텐츠 박스만큼의 크기만 사용
- 개행되지 않음
- `width` , `height` 속성을 사용할 수 X
- `padding` , `border` 속성을 사용할 수 O
- `margin` 속성은 좌우만 조절할 수 O. 해당 속성들의 상하 값(top, bottom)들은 다른 요소들을 밀어내지 않습니다.

## 2.3 박스의 유형을 결정하는 속성 : `display`

- 박스의 성질을 지정하여 다른 박스들과 어떤 방식으로 위치가 배치 될지 결정
- display 속성 분류
  - 외부 디스플레이 타입
    - 외부의 다른 형제, 부모 박스들과의 배치에 영향을 미침
  - 내부 디스플레이 타입
    - 내부 자식 박스들의 배치에 영향을 미침

### 2.3.1 **외부 디스플레이 타입**

![위니브](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/2-fin.png)

- `inline` : 인라인 박스로 박스의 유형을 결정합니다.

  ```css
  div {
    display: inline;
  }
  ```

- `block`

  - 블록 박스로 박스의 유형을 결정합니다.
  - inital value

  ```css
  div {
    display: block;
  }
  ```

- `inline-block`
  - inline 처럼 한 줄에 여러 요소가 존재할수 있다.
  - block 처럼 width, height, margin, padding 등 모든 값을 지정할 수 O
  - inline 속성의 특징 + block 속성의 특징이 함께 존재하는 박스
  ```css
  div {
    display: inline-block;
  }
  ```

### 2.3.2 **내부 디스플레이 타입**

- `flex`
  - 내부 자식 요소들의 위치를 부모 컨테이너 요소안에서 X축 혹은 Y축의 단방향으로 설정하는 속성입니다.
  - 한 줄에 편성할 때 많이 사용
- `grid` : 내부 자식 요소들의 위치를 부모 컨테이너 요소안에서 X축과 Y축을 모두 이용해 배치하는 속성입니다.

- flex & grid 연습
  - [flexngrid](https://flexngrid.com/)
  - [Flexbox Froggy](https://flexboxfroggy.com/#ko)

---

# 3. 표준 CSS 박스 모델 (Standard CSS Box Model)

⚠️ **요소의 전체적인 크기**

> 컨텐츠박스 + 보더박스 + 패딩박스의 너비와 높이 값

## 3.1 width, height

- width
  - 넓이
- height
  - 높이

## 3.2 border

- border의 property
  - `border-width` 선의 두께
  - `border-style` 선의 모양
  - `border-color` 선의 색깔

```css
button {
  border-width: 1px;
  border-style: solid;
  border-color: red;
}

/* 축약형 */
button {
  border: 1px solid red;
}
```

### 3.2.1 **border-width**

- `길이 지정` px과 같은 단위로 직접 지정
- `medium` 중간 굵기
- `thin` 얇은 실선
- `thick` 굵은 선

### 3.2.2 **border-style**

- `none` 선이 없음
- `solid` 직선
- `dotted` 점선

    <img src="7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-03-18_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_12.03.33.png" width='150px'/>


- `dashed` 바느질선

    <img src="7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-03-18_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_12.03.54.png" width='150px'/>


- `double` 이중선

    <img src="7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/double.png" width='150px'/>

- `groove` 테두리가 오목하게 안쪽으로 파인 선

  ![groove.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/groove.png)

- `ridge` 테두리가 볼록하게 나온 입체감이 있는 선. groove의 반대

  ![ridge.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/ridge.png)

- `inset` 전체적으로 안으로 들어가 보이는 형태

  ![스크린샷 2022-03-18 오후 1.57.00.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-03-18_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_1.57.00.png)

- `outset` 요소가 튀어나온 것처럼 보이는 형태 inset의 반대
  ![스크린샷 2022-03-18 오후 1.57.17.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-03-18_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_1.57.17.png)

### 3.2.3 **border-color**

```css
border-color: red;

border-color: red green; /*(top bottom), (left right)*/

border-color: red green blue; /*top, (left right), bottom */

border-color: red green blue yellow; /*top, right, bottom, left*/
```

### 3.2.4 **radius**

- radius 속성은 테두리의 꼭짓점을 둥글게

![radius 값을 반지름으로 하는 원을 박스의 꼭짓점에서 그려 둥근 테두리를 그리는 원리](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-03-18_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.33.06.png)

radius 값을 반지름으로 하는 원을 박스의 꼭짓점에서 그려 둥근 테두리를 그리는 원리

- 원 그리기
  - 요소 넓이의 절반만큼 반지름을 가지는 원
  ```css
  border-radius: 50%;
  ```
- 한 꼭짓점만 설정할 수 있다.
  ![Untitled](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/Untitled%202.png)
  ```css
  border-top-left-radius: 50px; /* 상단 왼쪽 모서리 */
  border-top-right-radius: 50px; /* 상단 오른쪽 모서리 */
  border-bottom-left-radius: 50px; /* 하단 왼쪽 모서리 */
  border-bottom-right-radius: 50px; /* 하단 오른쪽 모서리 */
  ```

## 3.3 padding, margin

### 3.3.1 padding

![스크린샷 2022-03-18 오후 4.47.13.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-03-18_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_4.47.13.png)

```css
padding: 10px 15px 20px 25px; /* top, right, bottom, left */
padding: 10px 20px; /* (top,bottom), (left, right) */
padding: 10px 20px 15px; /* top, (left,right), bottom */
```

### 3.3.2 margin

![스크린샷 2022-03-19 오후 12.40.06.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-03-19_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_12.40.06.png)

```css
margin: 10px 15px 20px 25px; /* top, right, bottom, left */
margin: 10px 20px; /* (top,bottom), (left, right) */
margin: 10px 20px 15px; /* top, (left,right), bottom */
margin: 10px auto; /* (top,bottom), (left,right) */
```

- `margin: auto`
  - 마진 속성에는 auto값이 존재합니다.
  - 요소의 크기를 제외한 나머지 마진영역을 반으로 나눠 left와 right에 골고루 분배합니다.
  - top, bottom 에는 auto 값을 적용할 수 없습니다.
  → 요소 가운데 정렬에 `margin: 0 auto;`가 많이 사용됨

> **마진 겹침 현상 (margin collapsing)**

마진 겹침 현상이란?

- 디자인적으로 보기 좋으라고 의도한 것
- 대부분의 경우 문제로 여겨지지 않고 해결하지 않아도 되는 파트!

1. 블럭요소와 블럭요소의 사이에 마진이 겹칠 때 더 높은 값의 마진 값만 적용되는 현상

```html
<div class="first"></div>
<div class="second"></div>
```

```css
div {
  width: 100px;
  height: 100px;
  border: 1px solid black;
}

.first {
  margin-bottom: 30px;
}

.second {
  margin-top: 60px;
}

/* 마진 값이 높은 쪽의 마진만 적용됩니다. */
```

1. 부모 요소와 자식 요소가 존재할 때, 자식 요소의 마진 탑 혹은 마진 바텀 값이 부모의 높이에 영향을 미치지 않는 현상

```html
<div class="parent">
  <div class="child"></div>
</div>
```

```css
.parent {
  background-color: yellow;
}
.child {
  width: 100px;
  height: 100px;
  margin-top: 50px;
  background-color: red;
}

/* 부모의 높이를 따로 지정하지 않으면 자식의 높이만큼 부모의 높이가 지정됩니다.
하지만 위와 같은 경우 자식의 마진 탑, 바텀 값이 부모의 높이에 영향을 미치지 않게 됩니다. */
```

아래 그림처럼 .child 요소의 마진 값이 부모 영역을 넘어서고 있는 모습을 확인할 수 있습니다. 이런 현상을 해결하지 않는다면 여러분의 생각과 다른 UI가 구성될 가능성이 있습니다. 예를 들어 부모와 자식요소 모두에게 마진탑을 주고 싶은 경우 낮은 값의 마진 탑 값이 상쇄되어 버립니다.

![스크린샷 2021-11-01 오전 10.40.54.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-11-01_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_10.40.54.png)

<aside>
✅ **마진 겹침 현상 해결 방법**

1. 부모 요소에 overflow 속성 값을 적용해줍니다.

   ```bash
   overflow: hidden;
   ```

2. 부모 요소에 display: inline-block 값을 적용해줍니다.
3. 부모 요소에 border 값을 적용해줍니다.
4. 부모 요소에 display: flow-root (IE지원 불가)
</aside>

---

# 4. box-sizing

![Untitled](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/Untitled%203.png)

- content-box
  ```css
  box-sizing: content-box;
  ```
  - initial value
  - 요소의 너비를 100 픽셀로 설정하면 콘텐츠 영역이 100 픽셀 너비를 가지고, 테두리와 안쪽 여백은 이에 더해집니다.
- border-box
  ```css
  box-sizing: border-box;
  ```
  - 두리와 안쪽 여백의 크기도 요소의 크기로 고려
  - 너비를 100 픽셀로 설정하고 테두리와 안쪽 여백을 추가하면, 콘텐츠 영역이 줄어들어 총 너비 100 픽셀을 유지합니다.
  - 대부분의 경우 이 편이 크기를 조절할 때 쉽습니다.

---

# CSS declarations

# 1. 단위 (Units)

**단위의 분류**

- 절대 길이 단위 : cm, mm, px 등
- 상대 길이 단위 : em, rem, vw, vh, % 등

[CSS 값 과 단위 - Web 개발 학습하기 | MDN](https://developer.mozilla.org/ko/docs/Learn/CSS/Building_blocks/Values_and_units)

<aside>
⚠️ **고정 단위로 주면 좋은 것**: 패딩, 마진, 모니터 크기에 따라 상관없이 보일 것들, 반응형을 고려하지 않아도 될 때, 글씨와 관련없는 것들, 계산하기 쉬워야 하는 것들
**가변 단위로 주면 좋은 것**:  이미지, **폰트**

</aside>

## 1. 절대 길이 단위 (px, cm, ..)

### `px`

- Pixel(Picture + Element), 화소
- 디바이스 화면에서 이미지를 표현하는 가장 작은 단위
- px**은** 절대 길이 단위**로 CSS에서 많이 쓰이는 기본 단위**입니다.
- 상대 길이 단위와는 달리, 사용자가 선언한 고정된 크기 그대로를 화면에 그리기 때문에 직관적으로 쉽게 사용할 수 있습니다.
- 요소의 넓이나 높이, 패딩, 마진, 보더 값, 폰트 사이즈 등 값의 단위로 사용됩니다.
- 대부분의 브라우저에서 폰트의 초기 기본 px의 크기는 16px입니다.

## 2. 상대 길이 단위 (**em, rm, %, ..**)

| 단위                                                                          | 설명                                                      |
| ----------------------------------------------------------------------------- | --------------------------------------------------------- |
| em                                                                            | 배수 단위. 부모 요소의 글자 크기를 기준점으로 합니다      |
| 2em 이면 부모가 가진 폰트 사이즈의 2배                                        |
| %                                                                             | 부모 요소를 기준으로 하는 백분율 단위                     |
| rem                                                                           | root em.                                                  |
| 최상위 요소(<html>)의 글자 크기(기본 16px)를 기준점으로 하는 배수 단위입니다. |
| vw                                                                            | 화면 넓이를 기준으로 하는 백분율 단위                     |
| 예) 화면의 절반: width: 50vw;                                                 |
| vh                                                                            | 화면 높이를 기준으로 하는 백분율 단위                     |
| vmin                                                                          | 화면의 넓이와 높이 중 작은 값을 기준으로 하는 백분율 단위 |
| vmax                                                                          | 화면의 넓이와 높이 중 큰 값을 기준으로 하는 백분율 단위   |
| ex                                                                            | 현재 폰트의 x-height 값.                                  |
| 즉 현재 폰트의 소문자 x의 높이 값을 기준으로 한 백분율 단위                   |

### `em`

- 상대 길이 단위로 배수를 나타내는 단위
- 부모의 font-size를 기준으로 한다.
- 기본적으로 rem을 많이 쓰고 버튼(large, medium, small) 등에 텍스트의 비율에 따라 달라져야 할 경우 em을 씁니다!

```css
body {
  font-size: 20px;
}
div {
  font-size: 0.5em;
}
p {
  font-size: 1.2em;
}
```

```html
<body>
  hello, world
  <!-- 20px -->
  <div>
    hello, world
    <!-- 20px * 0.5 = 10px -->
    <p>
      hello, world
      <!-- 10px * 1.2 = 12px -->
    </p>
  </div>
</body>

<body>
  <p>hello, world</p>
  <!-- 20px * 1.2 = 24px -->
</body>
```

<aside>
💡 (부모의 크기값 * 자식의 em 값) = 자식이 가지게 될 크기 값

</aside>

### `%`

- 가변 크기 단위로써 백분율을 나타내는 단위
- %도 기본 설정된 크기에서 상대적으로 크기를 지정합니다.
- 초기 설정된 크기는 100%입니다.
- 부모 요소의 콘텐츠 크기 대한 비율
  - 콘텐츠 영역 O (마진,패딩 포함 X)
  - 부모 요소의 크기가 auto인 경우 작동하지 않습니다.

```css
body {
  font-size: 20px;
}
div {
  font-size: 50%;
}
p {
  font-size: 120%;
}
```

```html
<body>
  hello, world
  <!-- 20px -->
  <div>
    hello, world
    <!-- 20px * 0.5 = 10px -->
    <p>
      hello, world
      <!-- 10px * 1.2 = 12px -->
    </p>
  </div>
</body>

<body>
  <p>hello, world</p>
  <!-- 20px * 1.2 = 24px -->
</body>
```

<aside>
💡 부모의 크기 X (자식의 %값/100) = 자식이 가지게 될 px 값

</aside>

### `rem`

- root em.
- 최상위 요소(`<html>`)의 글자 크기(기본 16px)를 기준점으로 하는 배수 단위입니다.

### `vw` , `vh`

- vw : viewport height
- vh: viewport height
- 현재 실행중인 스크린 크기에 맞춰서 상대적 크기를 반환
- 전체 화면: 100vw, 100vh

<aside>
✅ 현재 스크린 크기:  width = 1000px, height = 800px이라면
1vw = 10px  /  1vh = 8px 이 될것이고,
`height: 50vh;` `width: 25vw;`로 설정한다면
height = 500px / width = 200px

</aside>

### `vmin` , `vmax`

- 화면의 짧은 쪽을 100으로 나눈것이 vmin, 긴 쪽을 100으로 나눈것이 vmax
  ```css
  div {
    width: 50vmin;
    height: 50vmin;
  }
  ```

---

# 2.overflow

- 요소의 콘텐츠가 너무 커다랄 경우 요소를 어떻게 처리할지 지정
- `overflow-x`, `overflow-y` 축 별로 값을 설정할 수 있습니다.
    <aside>
    ✅ overflow: `overflow-x` `overflow-y`
    
    - 하나만 사용하면 지정한 값을 양 축 모두에 적용하는 축약형
    </aside>
    
    ```css
    overflow: hidden visible; /* x축은 숨기고, y축은 숨기지만 스크롤을 제공 */
    overflow: visible hidden; /* x축은 숨기지만 스크롤을 제공, y축은 숨김 */
    ```


## overflow 중요 속성

### **`visible`**

- initial value
- 콘텐츠를 자르지 않음

### **`hidden`**

- 원하는 크기 만큼 잘라내고, 나머지 부분은 숨김
- 스크롤바 제공 X

<aside>
💡 float나 magin 합침 현상 등에서 자식 요소의 넓이나 높이를 포함시키기 위해서도 많이 사용합니다. 이는 float에서 설명합니다.

관련 포털 검색 키워드 : overflow hidden을 사용한 자식선택자

</aside>

### **`scroll`**

- 원하는 크기 만큼 잘라내고, 나머지 부분을 확인 할 수 있도록 스크롤 바를 제공합니다.

---

# 3. background-image

## background-image

- url을 이용해 이미지의 주소나 경로 지정

```css
background-image: url(../img/logo.png);
background-image: url(https://www.google.com/images/branding/googlelogo/2x/googlelogo_light_color_272x92dp.png);
```

## background-color

- 요소의 배경 색을 지정

```css
background-color: #ffffff;
```

## background-repeat

- 배경이미지를 어떻게 반복할것인지 지정
  - `repeat`: 반복(initial value)
  - `no-repeat`: 반복 없음
  - `repeat-x`: x축만 반복
  - `repeat-y`: y축만 반복
  - `round`: 이미지가 짤리지 않게, 이미지 크기 변화를 줘서 간격 없이 반복
  - `space`: 이미지가 짤리지 않게, 이미지 크기는 유지한채로 간격을 줘서 반복

```css
background-image: url(../img/bg.png);
background-repeat: no-repeat;
```

## background-position

- 배경이미지의 위치를 지정

```css
/* Keyword values */
background-position: top;
background-position: bottom;
background-position: left;
background-position: right;
background-position: center;

/* <percentage> values */
background-position: 25% 75%;

/* <length> values */
background-position: 0 0;
background-position: 1cm 2cm;
background-position: 10ch 8em;

/* Multiple images */
background-position: 0 0, center;

/* Edge offsets values */
background-position: bottom 10px right 20px;
background-position: right 3em bottom 10px;
background-position: bottom 10px right;
background-position: top right 10px;

/* Global values */
background-position: inherit;
background-position: initial;
background-position: revert;
background-position: revert-layer;
background-position: unset;
```

## background-size

- `background-size: auto`
  - 이미지의 기본 사이즈, 디폴드 값
- `background-size: cover`
  - 이미지를 넓이와 높이에 맞게 잘라냅니다.
  - 전체 넓이를 맞춤, 이미지가 찌그러지지 않는 한도내에서 제일 크게(잘릴 수도 있음)
- `background-size: contain`
  - 이미지 넓이나 높이에 맞춰 자신의 이미지를 모두 다 넣고 반복
  - 이미지가 잘리거나 찌그러지지 않는 한도내에서 가장 크게 설정
- `background-size: 100%`
  - 이미지를 width와 height에 맞게 압축합니다.
- `background-size: 픽셀값;`
  - background-size: 100px 200px;(가로 세로)

<aside>
⚠️ 많이 사용
`background-repeat: no-repeat;
 background-size: cover;
 background-position: center;`

```css
.home-header {
  background-image: url("apple.jpg");
  background-size: cover;
  background-position: 50% 50%;
  background-repeat: no-repeat;
}
```

</aside>

<aside>
💡 어느 곳에서 img 태그를, 어느곳에서 background-image를 사용해야 하나요?

- 주로 백엔드 개발자와 협업해야 하는 공간에는 img 태그, FE 혼자 작업하는 공간에는 background-image를 사용합니다.
- 스크린리더가 읽지 않아야 하는 곳에서 사용하기도 합니다.

</aside>

---

# 4. font

## 1. font-size

- 글꼴 크기 지정
  - `medium` : initial vlaue
  - `xx-small`, `x-small`, `small`, `large`, `x-large`, `xx-large` : 키워드
  - `smaller`, `larger` : 부모 요소의 font-size를 기준으로 하는 상대적 글자 크기입니다.
  - `length` : px, cm 등 고정된 길이와 %, em, rem 와 같은 가변 길이를 사용할 수 있습니다.
  - `initial` : 기본값
  - `inherit` : 부모 요소의 속성값을 상속

## 2. font-family

```css
font-family: "Apple SD Gothic Neo", sans-serif;
```

- 글꼴 이름
  - 해당 글꼴이 없다면 브라우저 기본값으로 표시
- initial : 부모의 속성을 상속받지 않고, 기본값으로 초기화
- inherit : 부모의 속성을 상속

### web font 사용하기

사용자의 컴퓨터에 설치되어 있지 않은 글꼴을 사용할 수 있다.

```html
// 사용예시1 : href 참고
<head>
  <link
    href="http://fonts.googleapis.com/css?family=Open+Sans:400.300"
    rel="stylesheet"
    type="text/css"
  />
  <style type="text/css">
    h1 {
      font-family: "Open Sans", sans-serif;
    }
  </style>
</head>
```

```html
// 사용예시2 : url 참고
<style type="text/css">
  @import url(http://fonts.googleapis.com/css?family=Open+Sans:400.300);
  h1 {
    font-family: "Open Sans", sans-serif;
  }
</style>
```

### @font-face

브라우저 사용자의 컴퓨터에 특정 폰트가 설치되어 있지 않아도 @font-face 속성을 통해 폰트를 설치하여 사용하도록 할 수 있습니다.

```css
@font-face {
  font-family: "Bitstream Vera Serif Bold";
  src: url("https://developer.mozilla.org/@api/deki/files/2934/=VeraSeBd.ttf");
}
```

### font format

브라우저 별 지원 포맷이 다름

- eot : 마이크로소프트가 웹에서 사용하기 위해 제안한 글꼴 포맷입니다. IE 에서만 지원 가능합니다.
- woff : 여러 회사들의 협업으로 제안된 포맷이며 가장 널리 사용되는 웹 글꼴 포맷입니다.
- otf : 어도비와 마이크로소프트가 협력해서 만든 TTF의 개선판입니다.
- ttf : 애플과 마이크로소프트가 고안한 벡터 글꼴 포맷입니다. 대부분의 웹 브라우저에서 웹 글꼴로 TTF를 지원합니다.
- svg : 벡터 데이터를 저장하는 SVG를 활용한 글꼴 표현입니다.
- woff2 : WOFF 포맷을 개선해 30% 정도 더 작은 글꼴 파일로 압축할 수 있도록 했습니다. 폰트의 용량을 줄이는데 효과적입니다.

| Name           | eot  | woff | ttf/otf | svg  | woff2 |
| -------------- | ---- | ---- | ------- | ---- | ----- |
| 크롬 36+       | X    | 지원 | 지원    | X    | 지원  |
| 파이어폭스 39+ | X    | 지원 | 지원    | X    | 지원  |
| IE 9+          | 지원 | 지원 | 지원    | X    | X     |
| 사파리 10+     | X    | 지원 | 지원    | 지원 | 지원  |
| iOS 10+        | X    | 지원 | 지원    | 지원 | 지원  |

## 3. font-weight

- 글자 굵기를 설정
  - `normal` 기본값, 보통 굵기
  - `bold` 굵은 굵기
  - `bolder` 상속된 값보다 굵은 굵기
  - `lighter` 상속된 값보다 얇은 굵기
  - `number` 숫자로 굵기를 지정 ex) 100,200,300,400
  - `initial` 기본값으로 설정
  - `inherit` 부모 요소의 속성값을 상속

## 4. text-transform

| uppercase  | 모든 문자를 대문자로 변환하는 키워드                                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| lowercase  | 모든 문자를 소문자로 변환하는 키워드                                                                                                                   |
| none       | 모든 문자의 대소문자가 바뀌지 않도록 하는 키워드                                                                                                       |
| full-width | 정사각형 안에 문자(주로 표의 문자 및 라틴 문자)를 강제로 작성하여 일반적인 동아시아 문자(예: 중국어 또는 일본어)로 정렬할 수 있도록 하는 키워드입니다. |

## 5. font-style

| normal           | 글꼴 패밀리의 일반 버전                           |
| ---------------- | ------------------------------------------------- |
| italic           | 기울임꼴                                          |
| oblique          | 인위적인 경사 버전                                |
| oblique 각도     | oblique하고 텍스트의 기울기 각도를 추가로 지정    |
| oblique 각도범위 | 스트의 기울기에 대한 허용 각도 범위를 추가로 지정 |

```css
font-style: normal;
font-style: italic;
font-style: oblique;
font-style: oblique 30deg;
font-style: oblique 30deg 50deg;
```

## 6. text-align

| left    | 왼쪽 정렬                                                                                                                      |
| ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| center  | 가운데 정렬                                                                                                                    |
| right   | 오른쪽 정렬                                                                                                                    |
| justify | 텍스트는 마지막 줄을 제외하고 왼쪽 및 오른쪽 가장자리가 줄 상자의 왼쪽 및 오른쪽 가장자리에 정렬되도록 간격을 유지해야 합니다. |

## 7. text-decoration

[text-decoration - CSS: Cascading Style Sheets | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/text-decoration)

---

# 5. opacity

- 투명도 조절
- 0.0~1 사이의 숫자
  - 예) 0.5 → 투명도는 50%
  - 0 완전 투명 <—> 1 완전 불투명

```css
opacity: 0.9;
opacity: 90%;
```

---

# 6. color

### 1. 색상 이름(color keyword)

- 140 가지 색상 이름 지원
- 예시
  | 키워드  | RGB hex value |
  | ------- | ------------- |
  | black   | #000000       |
  | silver  | #c0c0c0       |
  | gray    | #808080       |
  | white   | #ffffff       |
  | maroon  | #800000       |
  | red     | #ff0000       |
  | purple  | #800080       |
  | fuchsia | #ff00ff       |
  | green   | #008000       |
  | lime    | #00ff00       |
  | olive   | #808000       |
  | yellow  | #ffff00       |
  | navy    | #000080       |
  | blue    | #0000ff       |
  | teal    | #008080       |
  | aqua    | #00ffff       |

[https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color_keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color_keywords)

### 2. RGB, RGBA값

- 빛의 3원색인 빨간색(Red), 초록색(Green), 파란색(Blue)를 혼합하여 색을 나타내는 방식.
- RGB 값은 0 ~ 255의 범위
- RGBA는 투명도까지!

![8%20CSS%20declarations%209ce7dcdb4b874a46a94ed15fefe18bc5/intersection-154782_640.png](8%20CSS%20declarations%209ce7dcdb4b874a46a94ed15fefe18bc5/intersection-154782_640.png)

```css
color: RGB(255, 255, 0);
color: rgba(255, 255, 255, 0.5); /* white with 50% opacity */
```

### 3. HEX 값(16진수)

- 16진수 6자리 코드로 색상을 표현
  - #000000 ~ #ffffff

<aside>
⚠️ HEX 값 구성

> #RRGGBB

6자리 코드는 각각 2자리씩 빨간색(R), 녹색(G), 파란색(B)에 대한 값을 표현합니다. 예를 들어 빨간색은 #FF0000, 보라색은 #800080으로 표현됩니다.

</aside>

- 단축할 수 있다
  - #ff0000 → f00

```css
color: #ff0000;
```

### 4. HSL, HSLA

- HSL 색상 모델은 색상(hue), 채도(saturation : 선명도), 명도(lightness : 밝기)를 통해 색상을 표현
- 선택사항으로 RGBA처럼 색의 투명도를 알파 채널로 표현할 수 있습니다.
- [HSL COLOR PICKER](https://hslpicker.com/)

```css
p {
  color: hsl(0, 100%, 50%);
  color: hsla(0, 100%, 50%, 0.5);
}
```

<aside>
💡 hue(색상) vs color(색)
색상(hue)은 색의 주요 속성인 색상, 채도, 명도 중의 하나로 채도와 명도를 제외한 순수한 색 자체를 가르키는 표현으로 봅니다.
예를 들어 빨강(Red) 계열의 hue 값은 wine, crimson, magenta 등이 있습니다.

</aside>
