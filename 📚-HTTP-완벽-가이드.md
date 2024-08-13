# 1. HTTP 개관

## 1.2. 웹 클라이언트와 서버

- HTTP 서버와 HTTP 클라이언트는 월드 와이드 웹의 기본 요소다.

## 1.3 리소스

- 웹 서버는 웹 리소스를 관리하고 제공한다.
- 웹 리소스는 웹 콘텐츠의 원천이다.
- 정적 파일
  - 텍스트 파일
  - HTML 파일
  - 워드 파일
  - PDF
  - 이미지, 동영상 파일 등
- 요청에 따라 콘텐츠를 생산하는 프로그램이 될 수도 있다.
- 어떤 종류의 콘텐츠 소스도 리소스가 될 수 있다.

### 1.3.1 미디어 타입 (MIME 타입; Multipurpose Internet Mail Extensions)

- 원래 각기 다른 전자메일 시스템 사이에서 메시지가 오갈 때 겪는 문제점을 해결하기 위해 설계됨
- 이메일에서 MIME 타입이 잘 동작했기 떄문에 --> HTTP에서도 채택
- 웹 서버는 모든 HTTP 객체 데이터에 MIME 타입을 붙인다.

**MIME 타입 구성**

- `주 타입/부 타입`이 사선(/)으로 구분된다.
- 예)
  - `text/html`
  - `text/plain`
  - `image/jpeg`
  - `image/gif`
  - `application/json`
  - `application/xml`
  - `video/quciktime`
  - `application/vnd.ms-powerpoint`

### 1.3.2 URI (통합 자원 식별자;Uniform Resource Identifier)

- 서버 리소스 이름
- 인터넷의 우편물 주소 같은 것
- 정보 리소스를 고유하게 식별하고 위치를 지정할 수 있다.
- **URL**과 **URN**으로 구성
- 프로토코르, 서버, 리소스를 명시

### 1.3.3 URL (통합 자원 지시자; Uniform Resource Locator)

- 리소스 식별자의 가장 흔한 형태
- 특정 서버의 한 리소스에 대한 구체적인 위치를 서술
- 리소스가 정확히 어디에 있고 어떻게 접근할 수 있는지 분명히 알려줌
- 대부분의 URL은 세 부분으로 이루어진 표준 포맷을 따른다.
  - > `http://www.joes-hardware.com/specials/saw-blade.gif`
  - `http://` : 프로토콜
  - `www.joes-hardware.com` : 서버의 인터넷 주소
  - `/specials/saw-blade.gif` : 웹 서버의 리소스
- 오늘날 대부분의 URI는 URL이다.

### 1.3.4 URN (통합 자원 이름; Uniform Resource Name)

- 콘텐츠를 이루는 한 리소스에 대해, 그 리소스의 위치에 영향을 받지 않는 유일한 이름 역할
- 리소스를 여기저기로 옮기더라도 문제 없이 동작
- 리소스가 그 이름을 변하지 않게 유지하는 한, 여러 종류의 네트워크 접속 프로토콜로 접근해도 문제 없다.
- 여전히 실험 중인 상태고 아직 널리 채택되지 않음
