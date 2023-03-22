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