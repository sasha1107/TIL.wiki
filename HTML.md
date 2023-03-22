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