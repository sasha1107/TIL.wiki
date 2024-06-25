# 변수 다루기

## var를 지양하자

- 변수의 중복 선언이 가능하다.
  - 이미 선언헀던 변수명을 모르고 또 사용할 경우, 기존에 있던 변수는 전혀 다른 값을 가지게 된다.
  - 이 경우 그 변수를 사용하는 다양한 로직들에 치명적인 문제가 생긴다.
- for 문에서의 문제점
  - var는 함수 스코프이기 때문에 for 문에서 for 문의 순회를 위해 i라는 변수를 var로 선언한 경우 for 문이 종료되어도 i 변수에 접근이 가능하다.
  - for 문에서 사용한 var 변수들은 전역변수로서의 역할을 하므로, 전역변수가 남발될 수 있다.

## let 보다는 const

- 변수 선언에는 기본적으로 `const`를 사용하고, 재할당이 필요한 경우에만 한정적으로 `let`을 사용하는 것이 좋다.
- const는 의도치 않은 재할당을 방지해주기 때문에 보다 안전하게 사용 가능하다.

## 전역 공간 사용 최소화

- 전역 공간이란?
  - 최상위 공간
  - window(브라우저) / global(노드)
- 파일을 나눈다고 스코프가 나뉘지 않는다.
- 전역 공간은 어디서나 접근이 가능하다. 런타임에서 전역 공간은 스코프 분리가 되어 있지 않아서 전역 변수 오염의 위험이 있다. - 예를 들어, html에서 두개의 js파일을 불러온다고 했을 때 한 개의 js파일에서 선언된 전역 변수를 다른 js 파일에서 접근할 수 있다. - 즉, 전역 변수의 사용은 스코프 분리가 제대로 되지 않는 위험성이 따른다.
  > - 전역 변수를 만들지 않는다
  > - 지역 변수만 만든다.
  > - window, global을 조작하지 않는다.
  > - const, let을 사용하기
  > - IIFE(즉시실행함수), Module, Closure로 스코프를 나누기

## 임시 변수 제거하기

**임시 변수란?**

> 특정 공간 scope 안에서 전역변수처럼 활용되는 변수

함수가 커지면 임시 변수도 전역 공간이나 다름없는 상황이 발생할 수 있다.

**임시 변수를 제거해야 하는 이유**

- 명령형으로 가득한 로직: 어디서 어떻게 잘못되었는지 디버깅이 힘듦
- 함수는 하나의 역할만 하게 해야 하는데 함수에서 추가적인 코드를 작성하고 싶은 유혹에 빠지기 쉽다 -> 유혹 당하면 코드 유지보수가 어렵다.

**해결책**

- 함수를 잘게 나누기 (하나의 함수는 하나의 명확한 역할만 하도록)
- 함수 안에서 변수를 만들지 않고 return 으로 바로 반환

  ```diff
  -function randomNum() {
  -    const num = Math.random();
  -    return num;
  -}

  +function randomNum() {
  +    return Math.random();
  +}
  ```

- 고차함수(map, filter, reduce)
- 선언형으로 작성

## 호이스팅 주의하기

> 문제: 함수 호이스팅으로 인해 예측하지 못한 실행 결과가 발생할 수 있다.

| 함수 선언문                                                                                           | 함수 표현식 (✅추천)                                                                                                                            |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 변수에 할당할 수 없고, 함수 이름을 생략할 수 없다.                                                    | 익명 함수를 하나 만들어 변수에 할당                                                                                                             |
| `function sum(a,b){ return a + b;}`                                                                   | `const sum = (a,b) => a + b`                                                                                                                    |
| 런타임에서 함수 선언문이 실행되기 이전에 함수를 참조할 수 있으며 호출할 수도 있다.<br>(함수 호이스팅) | - 함수 호이스팅이 발생하는 것이 아니라 변수 호이스팅이 발생. <br>- 함수 표현식으로 정의한 함수는 반드시 함수 표현식 이후에 참조, 호출해야 한다. |

---

# 타입 다루기

## 타입 검사

자바스크립트는 동적인 타입을 가진 언어이다. 그렇기 때문에 타입 검사가 어려움

```js
typeof undefined;
typeof "123";
Objcet.prototype.toString.call(검사할대상);
```

## undefined VS null

|            `undefined`             |                  `null`                   |
| :--------------------------------: | :---------------------------------------: |
| 아무것도 지정하지 않았을 때 기본값 | 없다라는 것을 명시적으로 표현, 숫자로는 0 |
|       `undefined + 10 = NaN`       |             `null + 10 = 10`              |
|  `typeof undefined === undefined`  |         `typeof null === object`          |

## eqeq(동등 연산자, `==`) 줄이기

> 엄격한 동등연산자(`===`)를 사용하자

- **동등연산자**를 사용하면 암묵적인 형변환이 일어난다

  - 위험하다.

  ```js
  "1" == 1; // true
  1 == true; // true
  ```

- **엄격한 동등연산자**를 사용하면 타입까지 비교한다.
  ```js
  "1" === 1; // false
  1 === true; // false
  ```
- 수동으로 형변환을 해서 비교하자.

## `parseInt` 사용 시 진법 명시

```js
parseInt("9.9999", 10); // 9
parseInt("1001", 2); // 9
```

`parseInt` 의 두번째 인자는 변환할 숫자의 진법을 전달할 수 있는데, 이를 명시해주는 것이 좋다.

보통은 10진수이기를 기대하는데 10진수로의 변환이 기본값은 아니기 때문이다

## 암묵적 형변환 vs 명시적 형변환

|              암묵적 형변환               |        명시적 형변환         |
| :--------------------------------------: | :--------------------------: |
| `11 + '문자와 결합' // '11 문자와 결합'` | `String(11 + '문자와 결합')` |
|           `!!'문자열' // true`           |     `Boolean('문자열')`      |
|             `!!'' // false`              |        `Boolean('')`         |
|                                          |   `parseInt('9.9999', 10)`   |

## isNaN

`is Not a Number`

```js
isNaN(123); // false(숫자가 숫자가 아니다.) => 숫자가 맞다
```

- 폴리필 ES2015 ~
- `isNaN`: 느슨한 검사
- `Number.isNaN` : 엄격한 검사

```js
Number.isNaN(123); // false
```

---

# 경계 다루기

## min - max

- 경계 포함 여부가 애매함
  - 이상, 초과 vs 이하, 미만
- 경계 포함에 대한 컨벤션을 정의해야 함
- 혹은 네이밍에 최소값과 최대값 포함여부를 포함한다.
  - ex) `MIN_IN_NUMBER`(이상), `MIN_NUMBER_LIMIT`(초과)

```js
const MAX_AGE = 20;

// 20살을 포함하는지 안하는지 여부가 필요함
function isAdult(age) {
  if (age >= 20) {
    return true;
  }
}
```

## begin - end

- 예) DatePicker

```js
function reservationDate(beginDate, endDate) {
  // some code
}

reservationDate("YYYY-MM-DD", "YYYY-MM-DD");
```

## first - last

- 포함된 양 끝을 의미한다.
- first 부터 last까지

## prefix(접두사) - suffix(접미사)

- 일종의 약속 -> 규칙을 만들자
- 예)
  - `$`: jQuery
  - `use`로 시작하는 리액트 훅
  - 폴더 네이밍 할 때: 여러 개를 관리하면 `-s` 접미사를 붙인다던지

## 매개변수의 순서가 경계다.

- 호출하는 함수의 네이밍과 인자의 순서의 연관성을 고려한다.
- 매개 변수는 2개가 넘지 않도록 만든다.
  - 많은 매개변수를 넘겨야 할때는 객체에 담아서 넘긴다.
- 규칙적이지 않은 매개변수가 들어온다 => arguments / rest parameter를 고려해보자
- 이미 만든 함수가 있다 => 랩핑하는 함수를 만든다.

---

# 분기 다루기

## 값식문

- 식은 값으로 귀결 될 수 있음(삼항연산자)
- 문(if 문)
- 즉시 실행 함수는 값을 리턴한다
- 리액트의 JSX 내부에는 값과 식만 들어갈 수 있다. (문은 X)

## 삼항연산자 다루기

- 숏코딩 < **일관성**이 더 중요하다.
- 삼항연산자는 3개의 피연산자를 취한다.
- `조건 ? 참(값/식) : 거짓(값/식)`
- 사람을 위해 코드를 작성하자.
- 삼항연산자는 무언가에 값을 만들고 변수로 담아낼 때 사용하는 것이 좋음, 혹은 함수 내부에서 반환값을 다르게 할때

  ```js
  // ...
  const isAdult = age >= 20 ? true : false;

  function alertMsg(isAdult) {
    return isAdult ? "입장이 가능합니다" : "입장이 불가능합니다";
  }
  ```

```js
function example() {
  return condition1
    ? value1
    : condition2
    ? value2
    : condition3
    ? value3
    : value4;
}

function example() {
  if (condition1) {
    return value1;
  } else if (condition2) {
    return value2;
  } else if (condition3) {
    return value3;
  } else {
    return value4;
  }
}

function example() {
  // ⭐️ 추천
  switch (condition) {
    case condition1:
      return value1;
      break;
    case condition2:
      return value2;
      break;
    case condition3:
      return value3;
      break;
    default:
      return value4;
      break;
  }
}
```

- 괄호와 개행 사용하기(가독성을 위해)
  ```js
  const example = condition1 ? (a === 0 ? "zero" : "positive") : "negative";
  ```

```js
const welcomeMessage = (isLogin) => {
  const name = isLogin ? getName() : "이름없음"; // nullable

  return `안녕하세요 ${name}`;
};
```

- 좋지 않은 케이스
  - 삼항연산자의 두번째, 세번째 인자에서 함수가 실행되고 있다. (값이나 식이 아닌 **문**)
  - alert 함수의 return 값은 void
  - 차라리 `if-else`를 사용하자.
  ```js
  function alertMessage(isAdult) {
    isAdult
      ? alert("입장이 가능합니다.") // undefined
      : alert("입장이 가능합니다."); // undefined
  }
  ```

## Truthy & Falsy

|                                                                  Truthy                                                                  |                                  Falsy                                   |
| :--------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------: |
|                                             불리언을 기대하는 문맥에서 `true`로 평가되는 값                                              |                   불리언 문맥에서 false로 평가되는 값                    |
|                                             Falsy로 정의된 값이 아니면 모두 Truthy로 평가됨                                              |                                                                          |
| `true`<br>`{}`<br>`[]`<br>`42`<br>`"0"`<br>`"false"`<br>`new Date()`<br>`-42`<br>`12n`<br>`3.14`<br>`-3.14`<br>`Infinity`<br>`-Infinity` | `false`<br>`null`<br>`undefined`<br>`0`<br>`-0`<br>`0n`<br>`NaN`<br>`""` |

```diff
function printName(name){
-    if (name === undefined || name === null){
-        return '사람이 없네요';
-    }
+    if (!name){
+        return '사람이 없네요';
+    }
}
// ✅ 이렇게 쓰면 간단
```

## 단축평가 (short-circuit evaluation)

```js
true && true && "도달 O"; // '도달 O'
true && false && "도달 X"; // false

false || false || "도달 O"; // '도달 O'
true || true || "도달 X"; // true => 첫번째 항이 참이니 그 뒤를 볼 필요가 없다.
```

**단축평가 사용**

- 1
  ```diff
  function fetchData() {
  -    if (state.data) {
  -        return state.data;
  -    }
  -    else {
  -        return 'Fetching...';
  -    }
  +    return state.data || 'Fetching...';
  }
  ```
- 2

  ```diff
  function favoriteDog(someDog){
  -    let favoriteDog;
  -
  -    if (someDog) {
  -        favoriteDog = someDog;
  -    } else {
  -        favoriteDog = '냐옹';
  -    }
  -    return favoriteDog + '입니다';
  +    return (someDog || '냐옹') + '입니다';
  }

  ```

- 3
  ```diff
  const getActiveUserName = (user, isLogin) => {
  -    if (isLogin) {
  -        if (user) {
  -            if (user.name) {
  -                return user.name;
  -            }
  -            else {
  -                return '이름없음';
  -            }
  -        }
  -    }
  +    if (isLogin && user) {
  +        return user.name || '이름없음';
  +    }
  }
  ```

## else if 피하기

> **else if 풀어보기**

```js
const x = 1;

if (x >= 0) {
  console.log("x는 0과 같거나 크다");
} else if (x > 0) {
  console.log("x는 0보다 크다");
}

// ↕️ 위 아래는 같은 코드

if (x >= 0) {
  console.log("x는 0과 같거나 크다");
} else {
  if (x > 0) {
    console.log("x는 0보다 크다");
  }
}
```

- 너무 많은 `else if` 보다는 `switch` 사용하자!
- `else if` 사용시엔 명확하게 조건을 분리하기

## else 피하기

- 대부분 단축 평가로 간단하게 표현할 수 있음
- 아니면 `if` 문만 사용해도 되는 경우에는 굳이 `else`까지 명시해줄 필요 없다.

## Early Return

- 함수를 미리 종료
- 사고하기 편하다. => 사람이 읽기 편하다.
- 흐름이 명확해진다.
- 하지만 수많은 early return 만드는 것도 좋은 방법은 아님.
- 하나의 의존성이 많은 로직을 갖고 있을 땐 Early Return 으로 분리하면 코드가 간단해진다.

### 예제 1) 로그인 로직

```mermaid
    graph TB;
    A[로그인 여부 확인 - isLogin] --> B[토큰 존재 확인 - checkToken];
    B --> C[기가입 유저 확인 - user.nickName];
    C --> D[가입 - registerUser];
    C --> E[로그인 성공];
```

```diff
function loginService(isLogin, user){
-    if (!isLogin){
-        if (checkToken()){
-            if (!user.nickName){
-                return registerUser(user);
-            }
-            else {
-                refreshToken();
-
-                return '로그인 성공';
-            }
-        } else {
-            throw new Error('No Token');
-        }
-    }
+    if (isLogin) {
+        return; // Early Return
+    }
+
+    if (!checkToken()){
+        throw new Error('No Token');
+    }
+
+    if (!user.nickName){
+        return registerUser(user);
+    }
+
+    refreshToken();
+
+    return '로그인 성공';
}
```

**한 단계 더 함수 추상화**

```diff
+function login() {
+    refreshToken();
+
+    return '로그인 성공';
+}

function loginService(isLogin, user){
    if (isLogin) {
        return; // Early Return
    }

    if (!checkToken()){
        throw new Error('No Token');
    }

    if (!user.nickName){
        return registerUser(user);
    }
-    refreshToken();

-    return '로그인 성공';
+    login();
}
```

### 예제 2) 실생활 예제

```diff
function 오늘하루(condition, weather, isJob) {
-    if (condition === 'GOOD'){
-        공부();
-        게임();
-        유튜브보기();
-
-        if (weather === 'GOOD'){
-            운동();
-            빨래();
-        }
-        if (isJob === 'GOOD'){
-            야간업무();
-            조기취침();
-        }
-    }
+    if (condition !== 'GOOD'){
+        return;
+    }
+    공부();
+    게임();
+    유튜브보기();
+
+    if (weather !== 'GOOD'){
+        return;
+    }
+    운동();
+    빨래();
+
+    if (isJob !== 'GOOD'){
+        return;
+    }
+        야간업무();
+        조기취침();
}
```

## 부정 조건문 지양하기

```js
if (!isNaN(3)) {
  console.log("숫자입니다");
}
```

- 생각을 여러 번 해야할 수 있다.
- 프로그래밍 언어 자체로 if문이 true부터 온다.
- 부정 조건문을 사용하는 경우
  - Early Return
  - Form validation
  - 보안 혹은 검사하는 로직

## Default Case(엣지케이스) 고려하기

- 안전하고 확장성 높은 코드 작성을 위해 필요함
- 사용자의 실수를 예방하자!
- default case를 고려하는 습관을 들이자.

```diff
function sum(x, y) {
+    x = x || 1
+    y = y || 1

    return x + y;
}
```

**`switch` 문에서 `default` 값**

```diff
function registerDay(userInputDay){
    switch (userInputDay){
        case '월요일':
        case '화요일':
        case '수요일':
        case '목요일':
        case '금요일':
        case '토요일':
        case '일요일':
+        default:
+            throw Error('입력값이 유효하지 않습니다.')
    }
}
```

리액트 라우터 `Switch`문에서도

```diff
const Root = () => {
    <Router history={browserHistory}>
        <Switch>
            <Route path='/' component={App} />
            <Route path='/welcome' component={Welcome} />
+            <Route component={NotFound} />
        </Switch>
    </Router>
}
```

## 명시적인 연산자 사용 지향하기

- 연산자 우선순위를 외우기보다는 괄호 사용하여 연산자 우선 순위를 지정
- 나중에 내가 보기에도 편리하도록
- 예측 가능하고 디버깅하기 쉬운 코드를 작성하자

```diff
- if (isLogin && token || user)
+ if ((isLogin && token) || user)
```

```diff
- number++;
+ number = number + 1'
```

## Nullish 병합 연산자 `??` (Nullish coalescing operator)

- 좌측 항이 `null`이거나 `undefined`일 때만 => 다음 truthy 값을 반환한다.
- `||` 는 좌측항이 falsy한 값일 때 => 다음 truthy 값을 반환한다.

```js
let height = 0;

alert(height || 100); // 100
// 0은 falsy 이므로 false

alert(height ?? 100); // 0
```

[**No chaining with AND or OR operators**](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing#no_chaining_with_and_or_or_operators)

```js
null || undefined ?? "foo"; // raises a SyntaxError ⚠️
true || undefined ?? "foo"; // raises a SyntaxError ⚠️
                            // Syntax Error: Logical expressions nd coalesce expressions cannot be mixed. Wrap either by parentheses.
(null || undefined) ?? "foo"; // ✅
(true || undefined) ?? "foo"; // ✅
```

사람들이 실수를 많이 한다는 이유로 문법적으로 제약시켜버려서 에러를 발생하도록 함

## 드모르간의 법칙

- 더 복잡해진다고 생각할 수도 있겠지만 뒤에 연산이 더 붙는다고 생각하면 드모르간의 법칙을 사용하는 것이 더 나을 수 있다.

```diff
const isValidUser = true; // 서버에서 받아옴
const isValidToken = true; // 서버에서 받아옴

if (isValidUser && isValidUser) {
    console.log('로그인 성공');
}
- if (!(isValidUser && isValidUser)) {
-     console.log('로그인 실패');
- }
+ if (!isValidUser || !isValidUser)) {
+     console.log('로그인 실패');
+ }
```

# 배열 다루기

## 자바스크립트의 배열은 객체다

```js
const arr = [1, 2, 3];
arr[3] = "test";
arr["property"] = "string value";
arr["obj"] = {};
arr[{}] = [1, 2, 3];
arr["func"] = function () {
  return "hello";
};
```

<img width="434" alt="image" src="https://github.com/sasha1107/TIL/assets/78977003/f26ae8c7-2f7d-4aa7-8ead-7b0ca720f1a0">

- 배열이 진짜 배열인지 확인하는 법

```js
const arr = [1, 2, 3];

Array.isArray(arr); // true
```

## Array.length

자바스크립트의 Array.length 절대 배열의 길이를 보장해주지 못한다.
배열의 길이보다 마지막 인덱스를 표출하는 것에 더 가깝다.

```js
const arr = [1, 2, 3];
console.log(arr.length); // 3

arr.length = 10;
console.log(arr.length); // 10
console.log(arr); // [1, 2, 3, empty × 7]
```

```js
const arr = [1, 2, 3];
arr[3] = 4;
console.log(arr.length); // 4
console.log(arr); // [1,2,3,4]

arr[9] = 10;
console.log(arr); // [1, 2, 3, 4, empty × 5, 10]
console.log(arr.length); // 10
```

## 배열 요소에 접근하기

- 배열 구조 분해 할당
- 암호에 접근하듯 [0], [1], .. 등등 인덱싱 사용 줄이기

```diff
function clickGroupButton() {
-    const confirmButton = document.getElementsByTagName('button')[0]
-    const cancelButton = document.getElementsByTagName('button')[1]
-    const resetButton = document.getElementsByTagName('button')[2]
+    const [confirmButton, cancelButton, resetButton] = document.getElementsByTagName('button')
}
```

## 유사 배열 객체

- [`arguments`객체도 유사 배열 객체에 해당](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/arguments)

```js
const arrayLikeOnject = {
  0: "HELLO",
  1: "WORLD",
  length: 2,
};

const arr = Array.from(arrayLikeOnject);
console.log(arr); // ['HELLO', 'WORLD']
console.log(arr.length); // 2
console.log(Array.isArray(arr)); // true
console.log(Array.isArray(arrayLikeOnject)); // false
```

## 불변성

1. 배열을 복사한다.
2. 새로운 배열을 반환하는 메서드들을 활용한다.

```js
const originArray = ["123", "456", "789"];

const newArray = originArray;

originArray.push(10);
originArray.push(11);
originArray.push(12);
originArray.unshift(0);

console.log(newArray); // [0, '123', '456', '789', 10, 11, 12]
```

```js
const originArray = ["123", "456", "789"];

const newArray = [...originArray];

originArray.push(10);
originArray.push(11);
originArray.push(12);
originArray.unshift(0);

console.log(originArray); // [0, '123', '456', '789', 10, 11, 12]
console.log(newArray); // ['123', '456', '789']
```

## for문 배열 고차함수로 리팩토링

```diff
const price = ['2000', '1000', '3000', '5000', '4000'];

function getWonPrice(priceList){
-    let temp = [];
-
-    for (let i = 0; i < priceList.length; i++){
-        temp.push(priceList[i] + '원');
-    }
-    return temp;
+    return priceList.map((price) => price + '원')
}
const result = getWonPrice(price) // ['2000원', '1000원', '3000원', '5000원', '4000원']
```

- 1000원 초과 리스트만 출력
  ```js
  function getWonPrice(priceList) {
    return priceList
      .filter((price) => price > 1000)
      .map((price) => price + "원");
  }
  ```
- 보다 명시적으로 표시

  ```js
  const suffixWon = (price) => price + '원'
  const isOverOneThousand = (price) => price > 1000

  fuction getWonPrice(priceList){
      const isOverList = priceList.filter(isOverOneThousand)
      return isOverList.map(suffixWon)
  }
  ```

- 가격 순 정렬

  ```diff
  const suffixWon = (price) => price + '원'
  const isOverOneThousand = (price) => price > 1000
  +const ascendingList = (a,b) => a - b

  fuction getWonPrice(priceList){
      const isOverList = priceList.filter(isOverOneThousand)
  +   const sortList = isOverList.sort(ascendingList)

  -   return isOverList.map(suffixWon)
  +   return sortList.map(suffixWon)
  }
  ```

## 배열 메서드 체이닝

이미 언어적인 스펙(자바스크립트)에서 정의된 내장 메서드가 표준이기 때문에 메서드를 사용하는 것이 명확하고 선언적일 수 있다.
메서드 체이닝을 사용하면 더 명확한 파이프라인처럼 보인다. (자료구조의 `큐` 처럼 보일 수 있다.)

```js
const suffixWon = (price) => price + "원";
const isOverOneThousand = (price) => price > 1000;
const ascendingList = (a, b) => a - b;

function getWonPrice(priceList) {
  return priceList.filter(isOverOneThousand).sort(ascendingList).map(suffixWon);
}
```

- 코드 포맷팅만 가독성 좋게 함

  ```diff
  const suffixWon = (price) => price + '원'
  const isOverOneThousand = (price) => price > 1000
  const ascendingList = (a,b) => a - b

  function getWonPrice(priceList) {
  -    return priceList.filter(isOverOneThousand).sort(ascendingList).map(suffixWon);
  +    return priceList
  +        .filter(isOverOneThousand)
  +        .sort(ascendingList)
  +        .map(suffixWon);
  }
  ```

## map vs forEach

|        |                              `map`                               |  `forEach`  |
| :----: | :--------------------------------------------------------------: | :---------: |
| 반환값 | 배열의 각 요소에 대해 실행한 callback의 결과를 모은 새로운 배열. | `undefined` |

## continue, break (배열의 흐름 조작하기)

> 조기에 반복문을 종료하고 싶을 때.

```js
const orders = ['first', 'second', 'third']

orders.forEach((order) => {
    if (order === 'second'){
        break; // Syntax Error ❌
    }
})
```

map, forEach, filter 등 **배열 메소드** 안에서 `continue` 나 `break` 문을 사용하면 `SyntaxError`가 발생한다.

- 다음 방법으로 조기에 반복을 종료할 수 있다.
  - 그냥 for 문 쓰기
  - for...of, for...in 문 사용
  - 배열 메서드를 잘 조작해서 흐름 제어하기
    - `Array.prototype.every()`
    - `Array.prototype.some()`
    - `Array.prototype.find()`
    - `Array.prototype.findIndex()`

# 객체 다루기

## Shorthand Properties & Concise Method

- ES2015+

```js
const person = {
  firstName: "Soohyun",
  lastName: "King",
  getFullName: function () {
    return this.firstName + " " + this.lastName;
  },
};
```

```js
const firstName = "Soohyun";
const lastName = "King";

const person = {
  firstName,
  lastName,
  getFullName() {
    return this.firstName + " " + this.lastName;
  },
};
```

## Computed Property Name

객체의 key로 계산된 값을 사용할 수 있다. => `[]` 대괄호 사용

```jsx
import { useState } from 'react'

function App () {
    const [value, setValue] = useState({
        id: '',
        password: ''
    })
    const handleChange = (e) => {
        setValue({
            [e.target.name]: e.target.vaue // ⬅️
        })
    }
    return (
    <>
        <input value={value.id} onChange={handleChange} name='id'>
        <input value={value.password} onChange={handleChange} name='password'>
    </>
    )
}
```

## Lookup table

key -- value 나열된 형태의 테이블

- 자바스크립트의 Computed Property Name을 활용
- 분기문을 줄일 수 있다.

```js
function getUserType(type) {
  if (type === "ADMIN") {
    return "관리자";
  } else if (type === "INSTRUCTOR") {
    return "강사";
  } else if (type === "STUDENT") {
    return "학생";
  } else {
    return "해당없음";
  }
}
```

- if 문의 분기가 너무 늘어날 경우 switch 문 작성

  - 하지만 케이스가 많아질 경우 케이스를 계속 추가해줘야 하는 것은 똑같다.

  ```js
  function getUserType(type) {
    switch (type) {
      case "ADMIN":
        return "관리자";
      case "INSTRUCTOR":
        return "강사";
      case "STUDENT":
        return "학생";
      default:
        return "해당없음";
    }
  }
  ```

- Object Lookup Table 사용하기

  ```js
  function getUserType(type){
      const USER_TYPE = {
          ADMIN : '관리자',
          INSTRUCTOR : '강사',
          STUDENT : '학생'
          UNDEFINED : '해당없음'
      }
      return USER_TYPE[type] || USER_TYPE[UNDEFINED];
  }
  ```

- 바로 객체 리턴하는 형식(팩토리 함수)으로 작성할 수도 있다.

  ```js
  function getUserType(type) {
    return (
      {
        ADMIN: "관리자",
        INSTRUCTOR: "강사",
        STUDENT: "학생",
      }[type] ?? "해당없음"
    );
  }
  ```

- 상수는 따로 관리해주는 것이 좋다.

  ```js
  import USER_TYPE from "./constants/..";

  function getUserType(type) {
    return USER_TYPE[type] || USER_TYPE[UNDEFINED];
  }
  ```

## 객체 구조 분해 할당

```diff
-function Person(name, age, location) {
+function Person({name, age, location}) {
    this.name = name;
    this.age = age;
    this.location = location;
}

-const sasha = new Person('sasha', 24, 'korea')
+const sasha = new Person({ name: 'sasha', age: 24, location: 'korea'})
+const sasha = new Person({  age: 24, name: 'sasha', location: 'korea'}) // 순서가 달라도 됨
```

- 필수 인자 지정

  ```js
  function Person(name, { age, location }) {
    this.name = name;
    this.age = age || "-";
    this.location = location | "-";
  }

  const sashaOptions = {
    age: 24,
    location: "korea",
  };
  const sasha = new Person("sasha", sashaOptions);
  ```

- 배열의 요소들 간단하게 분리할 수 있다.

  ```diff
  const orders = ['first', 'second', 'third']

  -const st = orders[0]
  -const rd = orders[2]
  +const { 0: st, 2: rd } = orders
  ```

## `Object.freeze()`

- 객체를 얼리다.
- 원본이 그대로 유지
- 프로퍼티를 수정하거나 새로운 프로퍼티를 추가할 수 없음

```js
const STATUS = Object.freeze({
  PENDING: "PENDING",
  SUCCESS: "SUCCESS",
  FAIL: "FAIL",
});

STATUS.PENDING = "P2";

console.log(STATUS); // { PENDING: 'PENDING', SUCCESS: 'SUCCESS', FAIL: 'FAIL' })
```

- 객체가 동결되었는지 확인 -> `Object.isFrozen()`

```js
Object.isFrozen(STATUS); // true
Object.isFrozen(STATUS.PENDING); // true
Object.isFrozen(STATUS.SUCCESS); // true
Object.isFrozen(STATUS.FAIL); // true
```

- 근데 이런 형태라면?

  - 깊은 복사를 하려면 중첩으로 deep freeze 해야 함

    1. lodash
    2. 직접 유틸함수 생성

       ```js
       // deepFreeze.js

       function deepFreeze(targetObj) {
           Object.keys(targetObj).forEach(key => {
               if (/*객체가 맞다면*/) {
                   deepFreeze(targetObj[key])
               }
           })
           return Object.freeze(targetObj)
       }
       ```

```js
const STATUS = Object.freeze({
  PENDING: "PENDING",
  SUCCESS: "SUCCESS",
  FAIL: "FAIL",
  OPTIONS: {
    GREEN: "GREEN",
    RED: "RED",
  },
});

Object.isFrozen(STATUS.OPTIONS); // false
Object.isFrozen(STATUS.OPTIONS.GREEN); // true

STATUS.OPTIONS.GREEN = "G";
STATUS.OPTIONS.YELLOW = "Y";

console.log(STATUS.OPTIONS); // { GREEN: 'G', RED: 'RED', YELLOW: 'Y' }
```

## Prototype 조작 지양하기

- 이미 JS에 존재하는 Prototype을 건드는 것은 위험하다
- 혼란
- 이유
  1. 이미 자바스크립트 발전 -> class
     - class 없을 땐 생성자 함수를 사용했어야 함
  2. JS 빌트인 객체를 건들지 말자
     - 몽키패칭 언어 -> 런타임에 동작되는 것들을 모조리 바꿀 수 있다. -> 위험
- 해결 방법
  - **직접 만들어서 모듈화** => 배포(선택)
    - 프로토타입에 의존하지 않아도 됨
- 생성자 함수

```js
function Car(name, brand) {
  this.name = name;
  this.brand = brand;
}

Car.prototype.sayName = function () {
  return this.brand + "-" + this.name;
};
```

- class

```js
class Car {
  constructor(name, brand) {
    this.name = name;
    this.brand = brand;
  }

  sayName() {
    return this.brand + "-" + this.name;
  }
}
const casper = new Car("캐스퍼", "현대");
```

## hasOwnProperty

- 객체가 특정 프로퍼티를 가졌느냐

```js
const person = {
  name: "soohuyun",
};
person.hasOwnProperty("name"); // true
person.hasOwnProperty("age"); // false
```

> 자바스크립트는 객체의 프로퍼티 명칭으로서 hasOwnProperty를 보호하지 않습니다. 그러므로, 이 명칭을 사용하는 프로퍼티를 가지는 객체가 존재하려면, 올바른 결과들을 얻기 위해서는 외부 hasOwnProperty 를 사용해야합니다.

```js
var foo = {
  hasOwnProperty: function () {
    return false;
  },
  bar: "Here be dragons",
};

foo.hasOwnProperty("bar"); // always returns false

// Use another Object's hasOwnProperty and call it with 'this' set to foo
({}).hasOwnProperty.call(foo, "bar"); // true

// It's also possible to use the hasOwnProperty property from the Object prototype for this purpose
Object.prototype.hasOwnProperty.call(foo, "bar"); // true
```

## 직접 접근 지양하기

```diff
const model = {
    isLogin: false,
    isValidToken: false
}

// model에 대신 접근
+function setLogin(bool) {
+    model.isLogin = bool
+}

// model에 대신 접근
+function setValidToken(bool) {
+    model.isValidToken = bool
+}

function login() {
-    model.isLogin = true; // 직접 접근
-    model.isValidToken: true; // 직접 접근
+    setLogin(true) // 직접 접근 X
+    setValidToken(true) // 직접 접근 X
}
function logout() {
-    model.isLogin = false; // 직접 접근
-    model.isValidToken: false; // 직접 접근
+   setLogin(false) // 직접 접근 X
+   setValidToken(false) // 직접 접근 X
}

someElement.addEventListener('click', login)
```

- model 직접 접근 지양
- model에 접근하는 것을 함수에 위임하고 추상화
- model이 어디서 어떻게 변하는지도 쉽게 추적
- 예측 가능한 코드를 작성해서 동작이 예측 가능한 앱 -> 디버깅을 빠르게 할 수 있다.
- flux 아키텍처
  - 리덕스
  - action => reducer => state 변화

## Optional Chaining

```js
const response = {
  data: {
    userList: [
      {
        name: "soohyun",
        info: {
          tel: "01012345678",
          email: "soohyun@naver.com",
        },
      },
    ],
  },
};
console.log(response.data.userList[0].info.tel); //  서버에서 데이터 가져올 때 userList 없으면 치명적인 에러
```

```js
function getUserEmailByIndex(userIndex) {
  if (response.data.userList) {
    return response.data.userList[userIndex].info.tel;
  }
}
```

- 그런데 response 에 data도 안 들어온다면?

```js
function getUserEmailByIndex(userIndex) {
  if (response.data) {
    if (response.data.userList) {
      if (response.data.userList[userIndex]) {
        return response.data.userList[userIndex].info.tel;
      }
    }
  }
}
```

- 1차 개선

```js
function getUserEmailByIndex(userIndex) {
  if (
    response.data &&
    response.data.userList &&
    response.data.userList[userIndex]
  ) {
    return response.data.userList[userIndex].info.tel;
  }
}
```

- Optional Chaining 으로 2차 개선

```js
function getUserEmailByIndex(userIndex) {
    if (response?.data?.userList?[userIndex]?.info?.email){
        return response.data.userList[userIndex].info.tel
    }
    return 'Error'
}
```

# 함수 다루기

## 함수, 메서드, 생성자

자바스크립트의 함수는 **1급 객체**

- 변수나, 데이터에 담길 수 있다.
- 매개 변수로 전달 가능 (콜백 함수)
- 함수가 함수를 반환 (고차 함수)

### 함수

```js
function func() {
  return this;
}
```

### 객체의 메서드

- 객체에 의존성이 있는 함수
- OOP 행동을 의미

```js
const obj = {
    method() {
        return this;
    }
    conciseMethod: function () {
        return this;
    }
}
```

### 생성자 함수 (Class)

- 인스턴스를 생성하는 역할

```js
function func() {
  return this;
}
```

## argument & parameter

### argument

- Actual Parameter
- 함수에 들어가는 real value
- 실제로 사용되는 인자

### parameter

- Formal Parameter
- 함수 정의 시 매개변수

## 복잡한 인자 관리하기

- 객체 구조 분해 할당
- 인자 순서 지킬 필요 없음
- 들어오지 않은 인자는 `undefined`

```diff
-function createCar(name, brand, color, type) {
+function createCar({ name, brand, color, type }) {
    return {
        name,
        brand,
        color,
        type
    }
}

-createCar('아이오닉5', '현대', 'red', '전기')
+createCar({
+    name : '아이오닉5',
+    brand : '현대',
+    color : 'red',
+    type : '전기'
+})
```

- 필수 값 지정하기

```diff
-function createCar({ name, brand, color, type }) {
+function createCar(name, { brand, color, type }) {
    return {
        name,
        brand,
        color,
        type
    }
}

+createCar('아이오닉5', {
+    type : '전기'
+    brand : '현대',
+    color : 'red',
+})
```
