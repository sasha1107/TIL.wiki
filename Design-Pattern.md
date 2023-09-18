# Singleton Pattern (싱글톤 패턴)

> 전체 시스템에서 클래스의 인스턴스를 하나만 존재하도록 하는 패턴

- 객체 리터럴도 싱글톤 패턴이다.

  ```js
  const obj = {
    a: 'foo',
    b: function () {},
  };
  ```

- 객체는 단 하나만 만들어지며, 해당 객체를 공유함
- 이 단일 인스턴스는 애플리케이션 전체에서 공유할 수 있으므로 애플리케이션에서 전역 상태를 관리할 때 싱글톤을 유용하게 사용할 수 있다.
- es7

  ```js
  class Singleton {
    static instance; // static 프로퍼티

    constructor() {
      if (instance) return instance;
      this.name = 'heecheolman';
      this.age = 24;
      instance = this;
    }
  }

  var firstSingleton = new Singleton();
  var secondSingleton = new Singleton();

  console.log(firstSingleton === secondSingleton); // true
  console.log(instance === firstSingleton); // true
  ```

- 참고
  - [[Javascript] Singleton Pattern 싱글톤 패턴](https://heecheolman.tistory.com/40)
  - [Singleton Pattern](https://www.patterns.dev/posts/singleton-pattern)

# Factory Pattern (팩토리 패턴)

> 비슷한 객체를 반복적으로 생성해야 할 경우 사용하는 패턴

- 객체를 생산하는 공장(Factory)를 구현하는 방법
- 개발자가 컴파일 단계에서 어떤 객체를 생성해야 될지 모르고, 런타임 환경에서 동적으로 객체를 생성해야 할 때도 사용
- `new` 키워드를 사용하지 않고 객체를 반환하는 함수는 **팩토리함수**이다.

```js
const createUser = ({ firstName, lastName, email }) => ({
  firstName,
  lastName,
  email,
  fullName() {
    return `${this.firstName} ${this.lastName}`;
  },
});

const user1 = createUser({
  firstName: 'John',
  lastName: 'Doe',
  email: 'john@doe.com',
});

const user2 = createUser({
  firstName: 'Jane',
  lastName: 'Doe',
  email: 'jane@doe.com',
});

console.log(user1);
console.log(user2);
```

- 참고
  - [Factory Pattern](https://www.patterns.dev/posts/factory-pattern)

# 7.3 반복자

- [iterator helpers](https://github.com/tc39/proposal-iterator-helpers)
- `Iterator.from()`

# 7.4 장식자

- 클래스에 적용하는 형태로 구현됨
  - https://github.com/tc39/proposal-decorators

# 7.5 전략

# 7.6 퍼사드

# Proxy Pattern (프록시 패턴)

## Proxy

- `Proxy` 객체를 사용하면 한 객체에 대한 기본 작업을 가로채고 재정의하는 프록시를 만들 수 있다. ([-mdn](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Proxy))
- 대상 객체와 직접 상호작용하는 대신 프록시 객체와 상호작용한다.
- 프록시 객체는 일반적으로 속성 액세스를 기록하고, 입력의 유효성을 검사하고, 형식을 지정하거나, 삭제하는 데 사용된다.
- 두 매개변수를 사용하여 `Proxy` 생성

  - `target`: 프록시할 원본 객체
  - `handler`: 가로채는 작업과 가로채는 작업을 재정의하는 방법을 정의하는 객체입니다.

  ```js
  const target = {
    message1: 'hello',
    message2: 'everyone',
  };

  const handler2 = {
    get(target, prop, receiver) {
      return 'world';
    },
  };

  const proxy2 = new Proxy(target, handler2);

  console.log(proxy2.message1); // world
  console.log(proxy2.message2); // world
  ```

## Proxy Pattern

> 대상 객체에 대한 상호작용을 가로채고 제어

- 특정 객체와의 상호작용을 더 잘 제어할 수 있다.
- 프록시 객체는 값을 가져오거나 값을 설정할 때와 같이 객체와 상호작용할 때마다 동작을 결정할 수 있다.

## Reflect

- 자바스크립트에서는 프록시로 작업할 때 대상 객체를 더 쉽게 조작할 수 있도록 `Reflect`라는 빌트인 겍체를 제공한다. ([-mdn](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect))
- 이전에는 대괄호 표기법을 사용하여 값을 직접 가져오거나 설정하여 프록시 내에서 대상 객체의 프로퍼티를 수정하고 엑세스하려고 했다.

  |   ~~Previously~~    |     Reflect     |
  | :-----------------: | :-------------: |
  |     `obj[prop]`     | `Reflect.get()` |
  | `obj[prop] = value` | `Reflect.set()` |

```js
const personProxy = new Proxy(person, {
  get: (obj, prop) => {
    console.log(`The value of ${prop} is ${Reflect.get(obj, prop)}`);
  },
  set: (obj, prop, value) => {
    console.log(`Changed ${prop} from ${obj[prop]} to ${value}`);
    Reflect.set(obj, prop, value);
  },
});
```

- 참고
  - [메타 프로그래밍](https://meetup.nhncloud.com/posts/302)
  - [Proxy Pattern](https://www.patterns.dev/posts/proxy-pattern)

# Mediator/Middleware Pattern(중재자 패턴)

> 중앙 중개자 객체를 사용하여 컴포넌트 간의 통신을 처리한다.

- 컴포넌트가 서로 직접 대화하는 대신 중개자는 요청을 수신하고 이를 전달한다.
- 자바스크립트에서 중개자는 객체리터럴이나 함수에 불과한 경우가 많다.

|                                                                                          ~~컴포넌트가 서로 직접 대화~~                                                                                           |                                                                                                 **중재자 패턴**                                                                                                  |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| ![](https://www.patterns.dev/_next/image?url=https%3A%2F%2Fres.cloudinary.com%2Fddxwdqwkr%2Fimage%2Fupload%2Ff_auto%2Fv1609056523%2Fpatterns.dev%2FScreen_Shot_2020-12-23_at_11.20.28_PM_u12fsw.png&w=1920&q=75) | ![](https://www.patterns.dev/_next/image?url=https%3A%2F%2Fres.cloudinary.com%2Fddxwdqwkr%2Fimage%2Fupload%2Ff_auto%2Fv1609056523%2Fpatterns.dev%2FScreen_Shot_2020-12-23_at_11.23.32_PM_wjft0a.png&w=1920&q=75) |

```js
class ChatRoom {
  logMessage(user, message) {
    const sender = user.getName();
    console.log(`${new Date().toLocaleString()} [${sender}]: ${message}`);
  }
}

class User {
  constructor(name, chatroom) {
    this.name = name;
    this.chatroom = chatroom;
  }

  getName() {
    return this.name;
  }

  send(message) {
    this.chatroom.logMessage(this, message);
  }
}

const chatroom = new ChatRoom();

const user1 = new User('John Doe', chatroom);
const user2 = new User('Jane Doe', chatroom);

user1.send('Hi there!'); // 2023. 9. 18. 오전 11:18:18 [John Doe]: Hi there!
user2.send('Hey!'); // 2023. 9. 18. 오전 11:18:18 [Jane Doe]: Hey!
```

- 채팅방 내 user들은 서로 직접 대화하지 않는다.
- ChatRoom이 user 간의 중재자 역할을 한다.

# Observer Pattern (옵저버, 감시자 패턴)

> observables를 사용하여 이벤트 발생 시 구독자에게 알림 보내기

- 옵저버는 옵저버블을 구독
- 이벤트가 발생할 때마다 옵저버블은 모든 옵저버에게 알림을 보낸다,
- 옵저버 패턴을 사용하는 것은 관심사 분리와 단일책임원칙(Single-responsibility principle)을 적용하는 좋은 방법이다.

## Observable Object

- 일반적으로 3가지 중요한 부분으로 구성:
  - `observers`: 특정 이벤트가 발생할 때마다 알림을 받을 옵저버 배열
  - `subscribe()`: 옵저버 목록에 옵저버를 추가하는 메서드
  - `unsubscribe()`: 옵저버 목록에서 옵저버를 제거하는 메서드
  - `notify()`: 특정 이벤트가 발생할 때마다 모든 옵저거에게 알림을 보내는 메서드

> Observable.js

```js
class Observable {
  constructor() {
    this.observers = [];
  }

  subscribe(func) {
    this.observers.push(func);
  }

  unsubscribe(func) {
    this.observers = this.observers.filter((observer) => observer !== func);
  }

  notify(data) {
    this.observers.forEach((observer) => observer(data));
  }
}
```

> App.js

```jsx
import React from "react";
import { Button, Switch, FormControlLabel } from "@material-ui/core";
import { ToastContainer, toast } from "react-toastify";
import observable from "./Observable";

function handleClick() {
  observable.notify("User clicked button!");
}

function handleToggle() {
  observable.notify("User toggled switch!");
}

function logger(data) {
  console.log(`${Date.now()} ${data}`);
}

function toastify(data) {
  toast(data, {
    position: toast.POSITION.BOTTOM_RIGHT,
    closeButton: false,
    autoClose: 2000
  });
}

observable.subscribe(logger);
observable.subscribe(toastify);

export default function App() {
  return (
    <div className="App">
      <Button variant="contained" onClick={handleClick}>
        Click me!
      </Button>
      <FormControlLabel
        control={<Switch name="" onChange={handleToggle} />}
        label="Toggle me!"
      />
      <ToastContainer />
    </div>
```
