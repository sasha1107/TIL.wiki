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
        <div class="one two three"> 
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
    
    
    | id 속성 | class 속성 |
    | --- | --- |
    | 한 페이지에 하나만 | 한 페이지에 여러개 가능 |
    | 한 태그에 한 아이디 | 한 태그에 여러 클래스 가능 |
- class 명 컨벤션
    - 알파벳 또는 ‘_’ (언더바), ‘-’(하이픈)으로 시작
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
h1 {color: red;}
h2 {color: red;}
h3 {color: red;}

h1, h2, h3 {color: red;}
```

---
# 선택자 우선순위

## 선택자 우선순위의 3가지 원칙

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
            Lorem ipsum dolor, sit amet consectetur adipisicing elit. Qui, dolor voluptatem inventore deleniti eligendi omnis corporis iste adipisci consectetur ad officia quasi, doloribus fuga? Expedita error ad sunt reiciendis sapiente.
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
        Lorem, ipsum dolor sit amet consectetur adipisicing elit. Praesentium, dolor repudiandae tempora consequatur
        maxime animi ad! Quibusdam beatae laudantium itaque eos, cupiditate vero reiciendis assumenda natus
        reprehenderit eveniet at enim?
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

| 선택자 | 가중치 점수 |
| --- | --- |
| inline-style | 1000점 |
| id 선택자 | 100점 |
| class, 가상클래스, 속성선택자 | 10점 |
| 타입, 가상요소 선택자 | 1점 |
| 전체선택자 ( * ) | 0점 |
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

- - -

# CSS Box Model

# 1. 박스 모델

![Untitled](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/Untitled.png)

- **콘텐츠(content) 박스**
    - 요소의 콘텐츠가 표시되는 영역
    - `[width](https://developer.mozilla.org/ko/docs/Web/CSS/width)` , `[height](https://developer.mozilla.org/ko/docs/Web/CSS/height)` 속성을 사용해서 크기 제어
- **패딩(padding) 박스**
    - content와 border 사이의 공간
    - `[padding](https://developer.mozilla.org/ko/docs/Web/CSS/padding)`과 관련 속성을 사용해 패딩 크기 제어
- **보더(border) 박스**
    - content와 padding을 둘러싸는 테두리
    - `[border](https://developer.mozilla.org/ko/docs/Web/CSS/border)`와 관련 속성을 사용하여 보더의 크기, 스타일 제어
- **마진(margin) 박스**
    - border 바깥 쪽 영역
    - 요소와 요소 사이의 공백 역할
    - `[margin](https://developer.mozilla.org/ko/docs/Web/CSS/margin)`과 관련 속성을 사용하여 마진 크기 제어
    

---

# 2. 박스의 유형

![튜토리얼로 배우는 HTML&CSS](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/Untitled%201.png)

튜토리얼로 배우는 HTML&CSS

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

위니브

- `inline` : 인라인 박스로 박스의 유형을 결정합니다.
    
    ```css
    div{ display:inline }
    ```
    

- `block`
    - 블록 박스로 박스의 유형을 결정합니다.
    - inital value
    
    ```css
    div{ display:block }
    ```
    

- `inline-block`
    - inline 처럼 한 줄에 여러 요소가 존재할수 있다.
    - block 처럼 width, height, margin, padding 등 모든 값을 지정할 수 O
    - inline 속성의 특징 +  block 속성의 특징이 함께 존재하는 박스
    
    ```css
    div{ display:inline-block }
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
>  컨텐츠박스 + 보더박스 + 패딩박스의 너비와 높이 값


## 3.1 width, height

- width
    - 넓이
- height
    - 높이

## 3.2 border

- border의 property
    - `border-width` 선의 두께
    - `border-style`  선의 모양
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

- `길이 지정`  px과 같은 단위로 직접 지정
- `medium`  중간 굵기
- `thin`  얇은 실선
- `thick`  굵은 선

### 3.2.2 **border-style**

- `none` 선이 없음
- `solid` 직선
- `dotted` 점선.
    
    ![스크린샷 2022-03-18 오후 12.03.33.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-03-18_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_12.03.33.png)
    
- `dashed` 바느질선
    
    ![스크린샷 2022-03-18 오후 12.03.54.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-03-18_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_12.03.54.png)
    
- `double` 이중선
    
    ![double.png](7%20CSS%20Box%20Model%207f6e4eb3368f40399d54ffd78bb246e4/double.png)
    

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

border-color : red green blue; /*top, (left right), bottom */

border-color : red green blue yellow; /*top, right, bottom, left*/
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
    border-top-left-radius: 50px;      /* 상단 왼쪽 모서리 */
    border-top-right-radius: 50px;     /* 상단 오른쪽 모서리 */
    border-bottom-left-radius: 50px;   /* 하단 왼쪽 모서리 */
    border-bottom-right-radius: 50px;  /* 하단 오른쪽 모서리 */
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
> 

마진 겹침 현상이란?

- 디자인적으로 보기 좋으라고 의도한 것
- 대부분의 경우 문제로 여겨지지 않고 해결하지 않아도 되는 파트!
1. 블럭요소와 블럭요소의 사이에 마진이 겹칠 때 더 높은 값의 마진 값만 적용되는 현상

```html
<div class="first"></div>
<div class="second"></div>
```

```css
div{
  width:100px;
  height:100px;
  border:1px solid black;
}

.first{
   margin-bottom:30px; 
}

.second{
  margin-top:60px;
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
.parent{
  background-color:yellow;
}
.child{
  width:100px;
  height:100px;
  margin-top:50px;
  background-color:red;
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