# 1. HTML의 기초

- Hyper Text Markup Language의 약자
    - **Hyper Text**(하이퍼텍스트)는 링크로 연결된 텍스트
    - **Markup Language**(마크업 언어)

<aside>
🔏 **마크업과 마크다운**

- **마크업**: 태그(</>)와 같은 기호를 이용해서 문서를 작성하도록 도와주는 언어
    - <h1>대제목</h1>
- **마크다운**:  [README.md](http://readme.md/), 노션
    - #대제목
</aside>

# 2. HTML Living Standard

## 2.1 HTML 표준

- HTML Living Standard([html.spec.whatwg.org](http://html.spec.whatwg.org/)) 참고
- MDN 문서도 추천

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ea5794c5-b39b-45e4-911c-fc7d289b3e72/Untitled.png)

## 2.2 HTML 문법

- 보통 여는 태그 & 닫는 태그 한 쌍
- 일부 요소는 여는 태그로(void elements)만 구성
- 속성은 항상 여는 태그에 삽입
- 시멘틱한 HTML
    - 대부분의 요소에는 고유한 의미가 있습니다. 이 의미는 사람에게 필요로 하기보다는 기계가 이해할 수 있는 언어로 HTML을 코딩한다는데 그 목적이 있습니다.  브라우저가 우리의 문서를 이해할 수 있게 되는 것입니다. 이를 통해 SEO, 접근성 등에 도움을 줄 수 있습니다.

## 2.3 전체 태그 중 주의깊게 볼 만한 태그

[[HTML Study | Advanced Web Ranking](https://www.advancedwebranking.com/seo/html-study/)](https://www.advancedwebranking.com/seo/html-study/)

### The document element - html

### Document metadata

- head
- title - meta
- link
- style

### Sections - body - article - section

- nav
- aside - h1, h2, h3, h4, h5, h6
- hgroup
- header - footer - address

### Grouping content - p

- blockquote - ol - ul - menu
- li - dl - dt - dd
- figure - figcaption
- main
- div

### Text-level semantics - a

- em
- strong
- cite - q
- dfn
- abbr
- code - var - span
- br - wbr

### Embedded content - img

- picture - source - iframe - video
- audio
- track
- Tabular data
- table - caption
- colgroup
- col - tbody - thead
- tfoot - tr - td
- th

### Forms - form

- fieldset - legend
- label - input - button
- textarea
- select - option
- Interactive elements - details - summary - dialog

# 3. Section

![Untitled](3%20Section%20309f67ae863f4f98999ef24472383a4c/Untitled.png)

![Untitled](3%20Section%20309f67ae863f4f98999ef24472383a4c/Untitled%201.png)

### 시멘틱 태그란?

> 의미에 맞게 태그를 작성하는 것
> 
> 
> ![Untitled](3%20Section%20309f67ae863f4f98999ef24472383a4c/Untitled%202.png)
> 

### 논시멘틱 태그

> 어떻게 사용하든 상관이 없는 태그 (ex. `<div>`, `<span>`)
> 

### 시멘틱 마크업

### semantic

> 1. 의미의   2. 의미론의   3. 어의의
> 

### 왜 시멘틱한 마크업을 해야할까요?

웹 에이전트 : 서치 엔진의 데이터 베이스를 구축하기 위해 인간을 대신하여 정보 자원을 수집 검색하고 추론하여 다른 에어전트와 상호 정보 교환 등의 일을 수행하는 지능형 에이전트 .

지능형 에이전트는 시멘틱 웹 시간 응용 서비스의 핵심요소

→인터넷에 떠다니는 정보들을 컴퓨터가 이해할 수 있고 그 정보를 가공할 수 있도록 하는 것이 모거적

또한 시멘틱 마크업은 웹 접근성을 향상시켜 정보 격차를 해소하는데 도움을 준다. (보이스 오버 cmd + F5)

![Untitled](3%20Section%20309f67ae863f4f98999ef24472383a4c/Untitled%203.png)

## `<body>`

실제 사용자에게 보여지는 문서의 컨텐츠를 나타내는 요소입니다. 

## `<article>`

독립적으로 구분하거나 재사용할 수 있는 구획을 나타냅니다.

아래 이미지처럼 어떤 페이지에 붙여도 독립적으로 사용 가능하다면 article 요소를 고려해 보세요.

- 위젯도 article 요소를 사용함

![스크린샷 2022-01-07 오후 1.06.42.png](3%20Section%20309f67ae863f4f98999ef24472383a4c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-01-07_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_1.06.42.png)

## `<section>`

일반적으로 연관성 있는 문서의 구획을 나누고자 할 때 사용하는 요소입니다.

<aside>
💡 section vs article

* article 요소는 독립적 콘텐츠(다른 서비스에 가져다 놔도 이상하지 않음)
* section 요소는 사이트 내 연관 콘텐츠(다른 서비스에 가져다 놓으면 이상함)
* article과 section 요소는 heading 요소(h1~h6)와 함께 사용하는 것을 권장(높이 없이 비워두기도 함)

</aside>

## `<header>`

특정한 컨텐츠의 시작 부분을 나타내는 요소입니다. 일반적으로 구역의 제목을 포함합니다.

## **`<h1> … <h6>`**

- heading
- 제목을 지정하기 위해 사용
- `<h1>내용</h1> ~ <h6>내용</h6>`까지 중요도에 따라 사용되며 단순히 글자를 크게하거나 굵게 하기 위해 사용하지는 않습니다.
- `<h1>` 요소는 페이지당 한 번만 사용할 것을 권장합니다.
- ⭐ 카테고리의 크기 별로 h1 → h2 → h3 → …..(갑자기 건너뛰지 X)
- heading 요소를 사용하면 익명 영역(anonymous section)을 생성합니다. living standard에 sections에 해당 태그가 들어가 있으나, 이해를 돕기 위해 글자 태그로 그룹핑 했습니다.
    - 익명 영역: 마치 section 태그를 써서 감싸준 것 처럼 다음 heading 태그가 나오기 전까지 하나의 주제를 가진 임의의 영역으로 본다.

![Untitled](3%20Section%20309f67ae863f4f98999ef24472383a4c/Untitled%204.png)

```html
<h1>hello world</h1>
<h2>hello world</h2>
<h3>hello world</h3>
<h4>hello world</h4>
<h5>hello world</h5>
<h6>hello world</h6>
```

- 다음과 같이 `hgroup`으로 대제목과 소제목을 나눌 수 있습니다.

```html
<section>
  <hgroup>
    <h1>제목</h1>
    <h2>소제목</h2>
  </hgroup>
  <p>풀밭에 같지 전인 노년에게서 청춘의 방지하는 수 봄바람을 품고 칼이다. 전인 열락의 풀이 것이 기쁘며, 끝에 그들은 설레는 그리하였는가? 앞이 낙원을 수 얼음이 더운지라 있다. 꽃이 얼마나 붙잡아 열락의 바이며, 청춘이 끝에 말이다. 위하여서 인도하겠다는 싶이 바이며, 못할 심장은 얼마나 피다. 있는 긴지라 그들의 거친 피부가 웅대한 것은 가치를 같지 것이다. 거선의 가치를 천지는 그들은 뜨거운지라, 싸인 끓는 이 것이다. 보배를 만천하의 전인 노래하며 영원히 하는 현저하게 있는가? 굳세게 피에 노년에게서 과실이 약동하다. 청춘을 대중을 거친 것이다.

소리다.이것은 이상의 가는 뼈 천자만홍이 찾아 불어 있으랴? 그들은 싹이 눈이 말이다. 낙원을 가진 만물은 봄바람이다. 발휘하기 되려니와, 얼마나 청춘 인생에 뼈 뜨거운지라, 곳이 인간은 있으랴? 인생을 인간의 공자는 같은 붙잡아 아니한 소금이라 부패뿐이다. 아니한 안고, 청춘의 얼음이 교향악이다. 길을 이것을 없는 공자는 되려니와, 대한 것이다. 일월과 천지는 싶이 지혜는 따뜻한 석가는 위하여 밥을 듣는다. 관현악이며, 착목한는 고동을 품었기 소담스러운 무엇을 튼튼하며, 칼이다. 풀이 붙잡아 인도하겠다는 창공에 위하여 있음으로써 따뜻한 살았으며, 피다. 오직 못하다 대한 끓는 운다.</p>
</section>
```

- 또한, heading 요소들은 아래와 같이 사용자로 하여금 페이지의 계층구조를 쉽게 파악할 수 있도록 합니다.
    - 그렇기 때문에 특별한 이유 없이 heading 레벨을 갑자기 몇 단계 뛰어넘도록 작성하는 것은 지양해야 합니다.

![스크린샷 2022-01-07 오후 12.44.49.png](3%20Section%20309f67ae863f4f98999ef24472383a4c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-01-07_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_12.44.49.png)

-출처 : [https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements) -

## `<nav>`

- nav(네비게이션, 탐색) 요소는 현재 페이지 내, 또는 다른 페이지로의 링크를 보여주는 구획을 나타냅니다. 보통 메뉴에 사용됩니다.
- 링크들의 목록(화면이 전환될 때)

```html
<nav>
    <a href="https://paullab.co.kr">바울랩</a>
    <a href="https://naver.com">네이버</a>
    <a href="https://google.com">구글</a>
</nav>
```

## `<aside>`

- 문서의 주요 흐름을 따라가지 않는, 간접적으로 관련있는 별개의 구획을 만들 때 사용합니다.
- 보통 **각주(보충 설명)** 혹은 **광고 영역**으로 활용합니다.
    - ex) 나무위키 각주 같은거
- 이 밖에도 양쪽 사이드에 위치해야 하는 요소를 그룹 지을 때 사용합니다.
    
    ![갈색: <section>, 초록색: <aside>](3%20Section%20309f67ae863f4f98999ef24472383a4c/Untitled%205.png)
    
    갈색: <section>, 초록색: <aside>
    

```html
<!DOCTYPE html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
		<style>
          html,
          body {
            padding: 0;
            margin: 0;
          }
          section,
          aside {
            float: left;
            padding: 10px;
            height: 500px;
          }
          section {
            width: 60%;
            background: goldenrod;
          }
          aside {
            width: 30%;
            background: greenyellow;
          }
     </style>
  </head>
  <body>
        <section>
          <h1>바울랩</h1>
          <p>
            바울랩은 제주코딩베이스캠프, 주식회사 위니브, 바울랩(학원, 연구원,
            출판사)로 이뤄져 있으며 기술교육의 보편화에 힘쓰고 있습니다.
          </p>
	      </section>
        <aside>
          사이트 구경오세요. <br />
          <ul>
            <li>
              <a href="http://paullab.co.kr" target="_blank"> 홈페이지 </a>
            </li>
            <li>
              <a
                href="https://www.inflearn.com/users/@jejucoding"
                target="_blank"
              >
                강의
              </a>
            </li>
            <li>
              <a
                href="https://www.youtube.com/channel/UC4GnvNKtuJ4cqWsYjxNxAEQ"
                target="_blank"
              >
                유튜브
              </a>
            </li>
            <li>
              <a
                href="https://www.instagram.com/weniv_official/?hl=ko"
                target="_blank"
              >
                인스타
              </a>
            </li>
          </ul>
        </aside>
      </body>
    </html> 
```

## `<footer>`

footer 요소가 속한 가장 가까운 구획의 작성자 정보, 저작권, 관련된 링크 등의 내용을 담는 구획 요소입니다.

- 회사소개 / 고객센터 / 카피라이트 등

## `<address>`

- 가장 가까운 부모 `article` 이나 `body` 요소의 연락처 정보를 나타냅니다.
    - 연락처 정보에는 전화번호, 메일 주소, 우편 주소 등
- 만약 가장 가까운 부모 요소가 `body` 라면 문서 전체의 연락처 정보를 의미합니다.
- 보통 footer 태그 안에 많이 사용

```html
<address>
	<a href="[http://www.somedomain.com/contact](http://www.somedomain.com/contact)">
	홈페이지</a>.<br>
	<a [href="mailto:webmaster@somedomain.com](mailto:href=%22mailto:webmaster@somedomain.com)">
	메일 주소</a>.<br>
	오시는 길:<br>
	제주특별자치도 제주시 동광로 137
</address>
```

# 4. Grouping Content

## `<ol>, <ul>, <li>`

- `<ol>`은 ordered list의 약자로 순서가 있는 목록
    - 오름차순
    - `<ol reversed></ol>`
        - 내림차순
    - <ol start=”10”>
        - 10부터 시작
- `<ul>`이란 unordered list의 약자로 순서가 없는 목록
- `<li>`는 각 항목들을 나열하는 태그로 list item을 뜻합니다.

<aside>
⚠️ 주의할 점은 `<li>` 요소는 `<ol>` 혹은 `<ul>` 요소 안에서만 사용되어야 하며, `<ol>`, `<ul>` 의 직계 자식 요소로는 `<li>` 요소만 사용되어야 합니다.

</aside>

```html
<h1>분야별 공부 분야 추천</h1>
<h2>Front-End</h2>
<ol type="A">
    <li>HTML</li>
    <li>CSS</li>
    <li>Javacript</li>
    <li>Jquery</li>
    <li>Bootsrap</li>
</ol>
<h2>Back-End</h2>
<ul>
    <li>Python</li>
    <li>Django</li>
</ul>
```

## `<dl>, <dt>, <dd>`

<ol>, <ul>, <li>가 목록을 정의할 때 쓰였듯이 <dl>, <dt>, <dd> 도 목록을 정의할 때 쓰입니다.

차이점이 있다면 <dl>, <dt>, <dd>는 사전처럼 어떠한 것을 정의할 때 쓰이는 목록입니다.

- `<dl>`은 **정의 목록**(definition list)
- `<dt>`는 **정의할 용어**(definition term)
- `<dd>`는 **용어를 설명**(definition description)할 때 쓰입니다.
- DB 입력에서 key와 value로 사용될 수 있다.

```html
<dl>
    <dt>HTML</dt>
    <dd>마크업 언어입니다.</dd>
		<dt>CSS</dt>
    <dd>스타일 언어입니다.</dd>
</dl>
```

## `<div>`

<div>는 레이아웃을 나눌 때 사용하는 태그입니다. 

- 디자인적인 니즈가 있을 때 여러 요소를 묶어 스타일을 변경시킬 수 있습니다.
- 아무 의미는 없음
- 그냥 감싸기 위해 존재

<aside>
⚠️ 섹셔닝 요소들(<article>, <section>, <header>, <nav>)는 기본적으로 <div>와 같은 역할을 합니다. 차이점이 있다면  태그에 의미를 부여한 것입니다. div는 의미가 없다/
예를 들어 내용이 하나의 독립된 컨텐츠라면 <div>대신 <article>을 사용합니다. 
**→ <article>, <section>, <header>, <nav> 모두 <div>로 대신 사용할 수 있다면 사용하고, 보다 적합한 요소를 찾은 후 대용할 태그가 없을 경우 사용하기**

</aside>

```html
<div>hello</div>
```

### 소스코드

```html
<!DOCTYPE html>
<html>
<head>
    <title> Document </title>
</head>
<body>
    <h1>분야별 공부 분야 추천</h1>
    <h2>Front-End</h2>
    <ol type="A">
        <li>HTML</li>
        <li>CSS</li>
        <li>Javacript</li>
        <li>Jquery</li>
        <li>Bootsrap</li>
    </ol>
    <h2>Back-End</h2>
    <ul>
        <li>Python</li>
        <li>Django</li>
    </ul>
    <dl>
        <dt>HTML</dt>
        <dd>마크업 언어입니다.</dd>
    </dl>
    <hr>
    <!-- 둘 다 꾸며줄 다른 태그가 없을 경우 사용 -->
    <div>hello</div>
    <!-- lorem10 -->
    <p>Lorem <span>ipsum</span> dolor sit amet consectetur adipisicing elit. Fuga, consectetur.</p>
</body>
</html>
```

## `<figure>, <figcaption>`

![스크린샷 2021-10-30 오후 7.15.01.png](4%20Grouping%20Content%20c4fb0a416cd74040b0bb0ac44bce6b9e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-10-30_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_7.15.01.png)

- `<figure>` 요소
    - 이미지와 캡션을 연결하기 위해 사용
        - `<figurecaption>`은 `<figure>`없이는 사용 불가

```html
<figure>
	<img src="images/baby.jpg" alt="엄마 코끼리와 아기 코끼리">
	<figcaption>
		관심 받고싶어하는 아기
	</figcaption>
</figure>
```

## `<p>`

- 단락을 표시하는 태그
- 박스(box) 성질
- 문자이 완결될 때 사용

<aside>
⚠️ 하나의 완결된 문단을 의미하기 때문에 <p> 태그 안에 자식으로 <p>를 또 사용하지 않으며(문단 안에 문단이 있는 것이 됨), 줄바꿈의 용도로 사용해서도 **안됩니다**.

</aside>

```html
<h1>hello world</h1>
<p>hello world</p>
```

## `<pre>`

- HTML에 작성한 내용 그대로 화면에 표현합니다.
- 주로 컴퓨터 코드를 표현할 때 사용합니다.

```html
<pre>
  <code>
    let val= 1;
    function myFunc(value){
      return value;
    }
    myFunc(val);
  </code>
</pre>
```

## `<blockquote>`

- `<blockquote>`
    - 인용 블록(여러 줄)입니다.
- `<q>`
    - 인용구(1줄) 입니다. 주로 문장 안에서 사용됩니다.
- `<cite>`
    - 책이나 음악, 영화, 예술작품 등과 같은 창작물의 제목을 정의할 때 사용

```html
<blockquote>
    <p>제발 그만해.. 이러다가 다~~ 죽어!</p>
    <cite>영화 오징어게임중에서. 오일남</cite>
</blockquote>

<p><q>제발 그만해.. 이러다 다~~ 죽어!</q>라고 오일남이 소리쳤습니다.<p>
```

[- HTML: Hypertext Markup Language | MDN](https://developer.mozilla.org/ko/docs/Web/HTML/Element/cite)

blockquote, q, cite

## `<main>`

- 문서의 주요 콘텐츠를 나타냅니다.
    - 주요 콘텐츠 영역이란 문서의 핵심 주제나 웹어플리케이션의 핵심 기능에 직접적으로 연결되어 있는 부분을 뜻합니다.
    - main의 영역은 엄청 큼
- 메인 요소안에 들어가는 내용은 문서의 유일한 내용이어야 합니다.
- 다른 페이지나 섹션에서 반복적으로 표시 될수 있는 정보, 예를 들어 사이트 로고, 검색 폼, 저작권 정보 등은 들어가지 않습니다.

<aside>
⚠️ IE 에서는 지원하지 않는 비교적 최근에 등장한 요소임으로 **사용에 주의가 필요**합니다.
(생각보다 IE 많이 사용하므로

</aside>

** main 요소안에 사이트의 메인 컨텐츠를 모두 담아두고 있는 에어비엔비 사이트 예시 (누르면 커집니다.) ** 

![스크린샷 2021-10-31 오전 12.34.16.png](4%20Grouping%20Content%20c4fb0a416cd74040b0bb0ac44bce6b9e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-10-31_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.34.16.png)

## `<hr>`

- <hr> 태그는 원래는 가로줄을 표현하기 위해 사용했으나 HTML5에 오면서 의미가 생긴 요소\
- 이야기에서의 장면 전환 혹은 문단 안에서 주제가 변경되었을 때 그 구별을 위해 사용
- 단락을 구분할 때 사용
    - → <p>태그 내 사용은 웹 표준에 어긋납니다.

```html
<p>
근대란 그렇듯 각자의 능력이 타고난 신분의 제약에서 벗어나 인생역전의 기회를 갖게 해주는 시대를 가리킨다. 그렇다면 쥘리앵의 인생역전은 어디까지 가능했던가.
</p>

<hr>

<p>
포괄적으로 ‘근대’라고 적었지만 &#60;적과 흑&#62;의 시대적 배경은 프랑스의 왕정복고기다. 1789년 대혁명 이후 구체제가 붕괴되었지만 1815년 워털루 전투에서 패배한 나폴레옹이 완전히 몰락한 이후에 프랑스...
</p>
```

## Entity (이스케이프)

<aside>
💡 엔티티는 `&로 시작해서 ;로 끝나는` 문자열입니다. 보통 HTML 안에서 예약어로 사용되고 있는 문자를 대체하기 위한 용도로 사용합니다. 

* 가장 많이 사용되는 예약어 목록 *

1. `&`

```
&amp;
```

1. `<`

```
&lt;
```

1. `>`

```
&gt;
```

1. `"`

```
&quot;
```

이 외에도 엔티티의 종류는 상당히 많습니다 : [https://html.spec.whatwg.org/multipage/named-characters.html#named-character-references](https://html.spec.whatwg.org/multipage/named-characters.html#named-character-references)

</aside>

# 5. Text-level Semantics

## 텍스트 레벨 요소 특징

- 컨텐츠의 크기 만큼만 영역 점유
- 자식으로 Sections, Grouping Contents를 배치할 수 없다.

## `<br>`

- 줄바꿈 태그

## `<wbr>`

- 텍스트 박스에서 한 줄로 모두 표시가 안될 때에만 줄바꿈이 일어나는 역할
- 문장이 너무 길어서 문장을 감싸는 부모 영역보다 길 때 줄바꿈이 일어나게 하는 역할

## `<a href=”경로”>`

- 하이퍼텍스트 → 링크를 만들 때 사용
- `href` 속성
    
    > hyper reference
    > 
    - 경로를 지정할 수 있음
    - href 속성을 사용하지 않고 자바스크립트로 경로를 지정할 수도 있다.
        - 하지만 웹 접근성에 위배되므로 href 속성 사용 권장
            - 웹 에이전트가 javascript를 읽지 않음(HTML 만 읽음)
        - 웹 표준에도 위배
            - 기본적으로 href 가 없으면 문법 에러
- 텍스트 레벨 요소이지만 예외적으로 sections, grouping content 요소를 자식으로 하는것을 허용
- <a> 요소안의 자식으로는 `<a>` 요소나 `<button>` 과 같이 사용자와 인터렉션이 가능한 요소를 자식으로 두지 않음

```html
<a href="https://www.naver.com">click</a>

<!-- 새 탭으로 열기 -->
<a href="https://www.naver.com" target="_blank">click</a>

<!-- 현재 디렉토리 안에서 index.html을 열기 -->
<a href="./index.html">click</a>

<!-- 해쉬 링크(페이지 안에서 이동하고 싶을 때 사용(id만 가능, 클래스 불가) 예.페이지 상단이동, 목차 이동) --> 
<a href="#three">click</a>

<!-- 다운로드 -->
<a href="./index.html" download>click</a>

<!-- 해당 경로에 파일이 있다면 브라우저에서 파일 오픈 -->
<a href="./hello.hwp">hwp click</a>
<a href="./hello.pdf">pdf click</a>
이런거는 경로에 해당 파일이 존재하면 브라우저에서 파일이 열리나요?

<!-- 파일명을 "a.hwp/a.pdf"로 다운로드 하겠다 -->
<a href="./hello.hwp" download="a.hwp">hwp download click</a>
<a href="./hello.pdf" download="a.pdf">pdf download click</a>

<!-- 전화 걸기 -->
<a href="tel:+82027777777">(02)777-7777</a>

<!-- 메일 -->
<a href="mailto:hello@gmail.com">hello@gmail.com</a>
```

<aside>
❌ IE에서는 `download` 속성 지원 X

</aside>

## `~~<b>~~` - 사용 권장 X

- bold
- 텍스트를 굵게 표시
- 의미가 없음 → 시멘틱하지 않음(시멘틱 태그 나오기 전 있던 태그)
- 더 이상 사용하지 X

## `<strong>`

- 굵은 글꼴 + 중요도 → 강조
- 중요도를 더 강조하고 싶을 때 strong을 중첩하여 사용하기도 함
- h1~h6 쓰기 애매한 경우 제목을 지정할 때 사용하기도 함.

## `<i>`

- italic
- 기울임 글꼴
- HTML5에서 의미가 생김
    - 전문용어
    - 문단에서 주언어와 다른 언어로 표현된 부분
        - 주 언어가 한글이지만 영어로 표기되었을 경우
    - 어떤 이유로 주위와 구분해야 하는 부분 등
        - 예) 소설 속 등장인물의 생각

## `<em>`

- emphasize
- <i>와 같은 기울임 글꼴
- 강조의 의미 (`<strong>` 보다는 약한 강조)

## `<dfn>`

- define
- 용어 정의
    - 문서에서 최초로 나타났을 때 사용합니다. (1번)
- `<dl>` + `<dt>` 사용하고 싶지만 목록이 아닌 경우(1~2개)
- dfn의 가장 가까운 부모가 <p> 혹은 <dt><dd> 쌍, <section> 요소일 경우 그 컨텐츠를 dfn의 정의에 대한 설명으로 간주합니다.

## `<abbr>`

- 준말, 약자
- 보통 홀로 쓰이고 dfn 태그로 감싸주기도 함
- title 속성
    - 요소에 대한 제목을 붙여주고 싶을 때

```html
<dl>
	<dt>WWW</dt>
	<dd>
	    <dfn><abbr title="World Wide Web">WWW</abbr></dfn>는 
			인터넷에 연결된 컴퓨터를 통해 사람들이 정보를 공유할 수 있는 전 세계적인 정보 공간을 말한다.
	    - 위키백과
	</dd>
</dl>
```

## `<sup>`, `<sub>`

- `<sup>`
    - 윗첨자
- `<sub>`
    - 아랫첨자
- 화학 기호나 수학 공식 등 첨자 기호에 사용

```html
<p>H<sub>2</sub>0</p>
<p>x<sup>2</sup>=4</p>
```

## `<span>`

- 별다른 의미가 없음
- 보통 줄바꿈없이 영역을 묶는 용도로 사용
    - div와 목적이 동일
    - div(블록 레벨)는 줄바꿈 되고, span(텍스트 레벨)은 되지 않는다.
    - 둘 다 최후 수단으로 사용하기!
- 여러 요소를 묶어 컨트롤하기 위한 영역으로 id class를 사용하기도 함

```html
...중략...
<style>
#명언 {
    color:red;
}
</style>
...중략...
<p><span id="명언">제발 그만해.. 이러다 다~~ 죽어!</span>라고 오일남이 소리쳤습니다.<p>
```

# 6. Embedded Content

## `img`

- 이미지 삽입
- 옵션
    - `src`
        - 필수 속성
        - 파일 경로
        - 큰 따옴표 안에 들어가는 경로는 **절대경로**이거나 **상대경로**
        
        <aside>
        📁 절대경로와 상대 경로
        **절대경로** : 현재 파일 위치와 관련없이 열 수 있는 경로
        **상대경로** : 나(지금 열려있는 파일) 기준
        
        </aside>
        
        ```html
        <!-- 스크린리더가 읽지 않습니다. -->
        <img src="a.jpg" alt="">
        
        <!-- 스크린 리더가 'a'를 읽습니다. -->
        <img src="a.jpg">
        
        <!-- 스크린 리더가 '이미지'를 읽습니다. -->
        <img src="a.jpg" alt="이미지">
        ```
        
    - `alt`
        - alternative text
        - 이미지가 보이지 않을 때 보여줌
        - 스크린리더에 정보를 제공하기 위한 용도로 사용
        - 브라우저 이미지에 대한 정보를 전달함으로써 SEO에 도움을 주기도 함
    - `srcset`
        - 여러 해상도에 대응하여 브라우저가 최상의 이미지를 로딩하는데 도움을 줌
        - 다양한 크기를 가지는 동일한 이미지를 최소 2개 이상 사용할 때
            - 브라우저에게 이미지의 선택권을 위임
        - **x서술자, w서술자, sizes 속성**
            - x서술자는 화소의 밀도(pixel density)를 나타냅니다. 디바이스의 화소 밀도에 따른 이미지를 로딩하도록 브라우저에 알려줍니다.
            
            ```html
            <img
            width="200px"
            srcset="img/logo_1.png 2x,
                    img/logo_2.png 3x"
            src="a.png"
            alt="test">
            ```
            
            <aside>
            💡 Pixel density : 동일한 면적에 들어가는 화소의 수를 의미합니다. 화소의 갯수가 많을수록 더 높은 해상도의 기기임을 알 수 있습니다. 
            여러분이 보고있는 화면의 화소 밀도를 알고 싶으시다면 브라우저 api를 이용해서 보실 수 있습니다. 개발자 화면의 콘솔창에서 `window.devicePixelRatio` 명령어를 입력해보세요.
            
            </aside>
            
            - w서술자는 원본 이미지의 넓이가 차례대로 300px, 600px, 700px 임을 브라우저에게 알려줍니다. px이 아닌 w로 표기하는것에 주의하세요.
            
            ```html
            <img
            width="200px"
            srcset="img/logo_3.png 700w,
                    img/logo_2.png 600w,
            				img/logo_1.png 300w"
            src="a.png"
            alt="test">
            ```
            
            <aside>
            💡 w서술자와 x서술자는 동시에 사용할 수 없습니다. 또한 `src` 속성을 유지하는 것은 필수입니다. `srcset` 을 사용할 수 없는 브라우저(Internet Explorer)를 대비해 사용하는 이미지입니다.
            
            </aside>
            
            - `sizes` 속성은 뷰포트의 조건에 따라 이미지가 UI안에서 차지하게 될 사이즈를 브라우저에 알려줍니다.
            
            ```html
            <img
            srcset="img/logo_3.png 700w,
                    img/logo_2.png 600w,
            				img/logo_1.png 300w"
            sizes="(min-width: 960px) 250px,
            			 (min-width: 620px) 150px,
            			 300px"
            src="a.png"
            alt="test">
            ```
            
            브라우저는 우리가 제공한 이미지의 원본 사이즈와 뷰포트에 따른 이미지의 사이즈 정보를 통합해 가장 적절한 이미지를 로딩하게됩니다.
            
            물론 `srcset` 속성은 `sizes` 속성이 없다고 해도 잘 동작하겠지만, 웹표준을 준수하기 위해서는 `srcset` 속성을 사용하면 그에 맞는 `sizes` 속성도 반드시 명시되어야 합니다.
            
            <aside>
            💡 `sizes` 속성을 사용할 때 주의할 점은 CSS를 통한 이미지의 사이즈를 컨트롤 하는 방법과 충돌 할 수 있다는 점 입니다. (CSS 스타일이 `sizes` 속성에 우선합니다.) 협업할 때는 사전에 반드시 동료들에게 어떠한 방법으로 반응형 이미지를 처리했는지 공유합시다.
            
            </aside>
            

## `<picture>`

- `<source>` 요소와 `<img>` 요소를 통해 각기 다른 디스플레이 혹은 디바이스에 따라 조건에 맞는 이미지를 보여주는 요소
- `<img>` 요소의 `srcset` 이 화면에 따른 이미지의 크기를 조절한다면 `<picture>` 요소는 이미지 포맷 자체를 변경 할 수 있습니다.
    
    ```html
    <picture>
    		<!-- 960이상 -->
        <source srcset="babies_large.jpeg" media="(min-width:960px)">
    		<!-- 620<=해상도<=960 -->
        <source srcset="babies.jpeg" media="(min-width:620px)">
    		<!-- 620미만 -->
        <img src="babies_small.jpeg" alt="귀여운 아기 팽귄들">
    </picture>
    ```
    
    - **media 속성**
        
        `<picture>` 요소는 `media` 속성의 값을 통해 조건에 알맞는 이미지를 찾게 됩니다.  조건에 맞는 `<source>` 요소 안의 `srcset` 속성 값을 찾아 `<img>` 태그의 `src` 에 넣어 화면에 보여주게됩니다. 
        
    - **type 속성**
        - 이미지의 포맷 타입을 브라우저에게 알려줌
            
            ```html
            <picture>
                <source srcset="babies.webp" type="image/webp">
                <source srcset="babies.avif" type="image/avif">
                <img src="babies.jpeg" alt="귀여운 아기 팽귄들">
            </picture>
            ```
            
            - 위에서부터 차례대로 브라우저가 지원하는 포맷인지 탐색하며 만약 지원하지 않는 포매맷이라고 판단되면 다음 <source>요소로 넘어감
            - 이러한 방식의 크로스브라우징 기법을 **‘점진적 향상기법’**이라고 합니다.
                
                <aside>
                💡 **점진적 향상기법**
                기본적으로 예전 기술 환경에서 동작할 수 있는 기능을 구현해두고, 최신 기술을 사용할 수 있는 환경에서는 최신 기술을 제공하여 더 나은 사용자 경험을 제공할 수 있는 방법입니다.
                
                </aside>
                
                - 크로스브라우징 : 모든 브라우저에 다른 기종의 운용체계나 HTML 렌더링 기술로 웹페이지를 제작하는 방법론
                다양한 컴퓨터 환경이나 브라우저에서 정보를 동일하게 표현하기 위해 필요하다
                
                <aside>
                💡 **이미지 포맷의 종류**  
                **GIF**(Graphics Interchange Format) : 
                256색의 컬러만 표현 가능하기 때문에 선명하진 않지만 용량이 적게 듭니다. 투명은 표현 가능하지만 그 정도를 조절하는건 불가능하며, 때문에 그림자 표현도 불가능합니다. 애니메이션 처리가 가능합니다.
                
                **JPG/JPEG** (Joint Photographic Expert Group image): 
                매우 화소가 높고, 용량도 적지만 투명처리가 불가능합니다.
                
                **PNG** (Portable Network Graphics) : 
                왠만한 컬러는 모두 표현 가능하여 투명 영역을 처리 가능하지만 용량이 큽니다.
                
                **SVG** (Scalable Vector Graphics) : 
                SVG 형식의 벡터 이미지는 손실이나 품질 저하 없이 모든 크기에서 렌더링이 가능합니다.
                
                **WebP** (Web Picture Format) : 
                압축률이 좋다고 소문난 JPEG 이미지에 비해 무려 용량은 70% 수준으로 낮지만 더 뛰어난 색상을 지원하는 포맷입니다. 그럼에도 불구하고 PNG 처럼 투명도 표현 가능하며, GIF 처럼 애니메이션 표현도 가능한 만능 포맷입니다.
                
                **AVIF** (AV1 Image File Format) : WebP 처럼 뛰어난 색상표현, 애니메이션 지원, 투명도 표현 모두 가능하며 JPEG 이미지의 50% 수준인 용량을 자랑하는 차세대 이미지 포맷입니다. 아직 지원하지 않는 브라우저가 많음에 주의해야합니다.
                
                </aside>
                

## `<iframe>`

- 현재 HTML 페이지에서 또 다른 HTML 페이지를 보여주고 싶을 때 사용
- width, height 속성으로 크기 조절
    - width, height initial value
        - `height: 150px`, `width: 300px`

```html
<iframe src="링크"></iframe>
```

- 유튜브 영상을 불러올 때 많이 사용
    - 유튜브 영상 우클릭 → 소스코드 복사하면 <iframe>형태로 복사됨
        
        ```html
        <iframe width="1280" height="720" src="https://www.youtube.com/embed/-iuX3r8PSzU" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen>
        </iframe>
        ```
        
- 속성값
    - `~~frameborder~~` : 테두리를 그려줄지 결정합니다. 0 혹은 1의 값을 가집니다. 이제 더는 사용하지 않는 값이며 CSS의 border 속성을 대체되었습니다.
    - `allow` : iframe 에서 허용할 기능들을 지정합니다.
    - `allowfullscreen` : 전체화면을 지원합니다.
- 해킹 공격에 이용될 수 있어 사용에 주의

<aside>
💡 autoplay 속성은 브라우저 정책 상 일부 모바일 브라우저에 작동하지 않을 수 있으며, 항상 mute 속성과 함께 사용되어야 합니다.
이는 모바일 환경에서 autoplay 기능으로 인한 의도하지 않은 트래픽 유발을 방지하고 접근성 측면에서 좋지 않기 때문입니다.
이러한 특징은 `<iframe>`, `<audio>`, `<video>` 요소 모두 동일하게 적용됩니다.
* 참고 : [https://developer.mozilla.org/ko/docs/Web/Media/Autoplay_guide](https://developer.mozilla.org/ko/docs/Web/Media/Autoplay_guide)
* 나쁜 예 : [https://codingparty.goorm.io/codinghero](https://codingparty.goorm.io/codinghero)

</aside>

[YouTube 내장 플레이어 및 플레이어 매개변수 | YouTube IFrame Player API | Google Developers](https://developers.google.com/youtube/player_parameters?hl=ko)

YouTube 지원 매개변수

## `<audio>`

- 음악 재생

```html
<audio src="폴더/파일명" controls autoplay loop ></audio>
```

- `controls` :  재생 컨트롤러를 불러옴
- `autoplay` : 자동 재생
    - (Chrome에서 정책상 autoplay가 안됩니다. 간혹 되는 경우도 있으나 정책상 안되는 것이 맞습니다. 그래서 js로 컨트롤합니다.)
- `loop` : 음악을 반복

```html
<audio controls>
    <source src="flow.ogg" type="audio/ogg">
    <source src="flow.mp3" type="audio/mpeg">
</audio>
```

- `<audio>` 요소 역시 `<source>` 요소를 자식으로 사용할 수 있습니다. 다른 요소와 마찬가지로 크로스 브라우징을 위해 여러 포맷의 파일을 지원할 수 있습니다.

## `<video>`

- 동영상 재생

```html
<video src="batman.mp4" controls autoplay loop width="450" height="300"></video>
```

- `src` : 파일 경로
- `controls` : 재생 컨트롤러를 불러옴
- `autoplay` : 로딩이 완료되면 자동 재생
- `loop` : 영상이 종료되면 다시 반복

다음과 같은 코드를 사용하면 크로스브라우징과, 좀 더 사용자 친화적인 비디오를 구현 할 수 있습니다.

```html
<video controls poster="batman.jpeg" preload="auto" width="450" height="300">
	<source src="batman.mp4" type="video/mp4">
	<source src="batman.ogv" type="video/ogg">
	<source src="batman.webm" type="video/webm">
	<track kind="subtitles" src="foo.en.vtt" srclang="ko" label="batman">
</video>
```

- `preload` : 좋은 사용자 경험을 위해 고려해 볼 수 있는 속성입니다. (기본 값은 브라우저마다 다릅니다.)
    - `none` : 비디오 파일을 미리 로딩하지 않습니다. 서버가 최소한의 트래픽을 유지하며 페이지 로딩이 좀 더 빨라집니다.
    - `metadata` : 비디오 파일을 미리 로딩하지 않지만 파일의 메타데이터(예를 들어서 영상의 길이)를 미리 가져오도록 합니다.
    - `auto` : 비디오 파일을 미리 로딩하여 사용자가 바로 영상을 볼 수 있도록 준비합니다.
- `poster` : 영상이 로딩 중 일 때 대신해서 화면에 보여줄 이미지를 지정
- `<source>` : 다른 embedded 요소들과 마찬가지로 source 요소를 통해 브라우저가 지원하는 파일 포멧을 여러가지 지정할 수 있습니다.
- `<track>` : `<audio>` 혹은 `<video>` 요소의 자식으로 자막과 같은 시간 기반 텍스트 데이터(텍스트 트랙)를 보여주고자 할 때 사용합니다.
    - `kind` : 텍스트 트랙의 종류를 지정합니다. subtitles(자막), captions(설명) 등을 지정할 수 있습니다.
    - `srclang` : 텍스트 트랙의 언어를 지정합니다.
    - `label` : 텍스트 트랙의 제목을 정합니다.
- **비디오에 대한 다양한 정보**
    
    <aside>
    💡 WebVTT (Web Video Text Tracks)
    `<track>` 요소에서 사용할 자막 파일 포맷입니다. .vtt 로 표시합니다.
    * 자막 작성법 참고 : [https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API](https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API)
    
    </aside>
    
    <aside>
    💡 자막 (subtitles) VS 설명 (captions)
    자막 (subtitles) : 시청자가 이해할 수 없는 언어에 대한 번역을 제공합니다.
    설명 (captions) : 자막을 포함한 오디오 트랜스크립션을 제공합니다.  오디오 트랜스크립션이란 소리를 내는 주체, 음악이나 효과와 같은 비 언어적 소리를 포함한 모든 소리 데이터를 문자로 표현하는것을 말합니다. 주로 청각장애를 가진 사용자에게 적합합니다.
    
    </aside>
    
    <aside>
    💡 코덱(codec)과 포맷(format)
    웹에서 최적의 비디오 영상을 출력하는 것은 이미지 포맷을 선택하는것에 비해 복잡합니다.
    그 이유는 코덱과 포맷(확장자) 때문인데요.
    
    1. 코덱은 촬영을 통해 얻은 원본 영상을 편집하여 압축한 결과물을 의미하고 (H.246, ProRes 등등) 
    2. 포맷은 코덱을 담아 재생 가능한 플레이어에 전달되는 컨테이너의 역할을 합니다. (mp4, WebM 등등)
    
    결국 비디오 파일은 코덱과 포맷의 조합임을 알 수 있습니다. 
    
    사용한 코덱의 종류에 따라 영상의 퀄리티와 용량이 결정되고, 코덱에 따라 담을 수 있는 포맷도 다르며, 브라우저에 따라 지원하는 코덱과 포맷이 모두 다르기 때문에(^^;;) 사용하고자 하는 용도에 따라 신중하게 결정하도록 합니다.
    다행히 다음 페이지에서 브라우저에 따른 지원 코덱 그리고 케이스에 따른 최적의 코덱과 포맷을 참고할 수 있습니다.
    
    1. 코덱의 정보와 브라우저별 코덱 지원 현황
    [https://developer.mozilla.org/ko/docs/Web/Media/Formats/Video_codecs#코덱_세부사항](https://developer.mozilla.org/ko/docs/Web/Media/Formats/Video_codecs#%EC%BD%94%EB%8D%B1_%EC%84%B8%EB%B6%80%EC%82%AC%ED%95%AD)
    
    2. 케이스별 코덱과 컨테이너 조합
    [https://developer.mozilla.org/ko/docs/Web/Media/Formats/Video_codecs#코덱_선택하기](https://developer.mozilla.org/ko/docs/Web/Media/Formats/Video_codecs#%EC%BD%94%EB%8D%B1_%EC%84%A0%ED%83%9D%ED%95%98%EA%B8%B0)
    
    3. 비디오 파일의 제작 과정
    
    ![스크린샷 2022-02-16 오후 4.08.34.png](6%20Embedded%20Content%20bb0557d3bd6549868934521585055f24/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-02-16_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_4.08.34.png)
    
    </aside>