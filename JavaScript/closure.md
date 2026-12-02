# JavaScript - Closure(클로저)

## 1. Closure란?

**클로저(Closure)는 함수가 자신이 선언된 렉시컬 환경(Lexical Environment)을 기억하여, 함수가 선언된 이후에도 해당 환경의 변수에 접근할 수 있는 현상**을 의미한다.

쉽게 말하면, 함수가 자신이 생성될 당시의 주변 환경(변수)을 기억하고 있다가 나중에 실행될 때도 해당 변수에 접근할 수 있는 것이다.

JavaScript에서는 함수가 선언된 위치를 기준으로 스코프(Scope)가 결정된다. 이러한 특성을 활용하면 외부 함수의 실행이 종료된 이후에도 내부 함수가 외부 함수의 변수에 접근할 수 있다.

## 2. Lexical Scoping (렉시컬 스코프)

렉시컬 스코프란 **함수가 선언된 위치에 따라 해당 함수가 접근할 수 있는 변수의 범위가 결정되는 것**을 의미한다.

- 내부 스코프에서는 외부 스코프의 변수에 접근할 수 있다.
- 외부 스코프에서는 내부 스코프의 변수에 접근할 수 없다.
- 함수의 호출 위치가 아닌 선언 위치를 기준으로 스코프가 결정된다.

### 예제

```javascript
const outerVariable = "outer";

function outerFunction() {
  const innerVariable = "inner";

  function innerFunction() {
    console.log(outerVariable); // outer
    console.log(innerVariable); // inner
  }

  innerFunction();
}

outerFunction();
```

`innerFunction`은 `outerFunction` 내부에서 선언되었기 때문에 자신의 스코프뿐만 아니라 외부 함수의 스코프에도 접근할 수 있다.

반대로 `outerFunction`에서는 `innerFunction` 내부의 변수에 접근할 수 없다.

## 3. Closure의 동작 원리

클로저는 내부 함수가 외부 함수의 변수를 참조하고, 외부 함수의 실행이 종료된 이후에도 내부 함수가 외부 함수의 렉시컬 환경에 접근할 수 있을 때 나타난다.

### 예제

```javascript
function outerFunction(outerVariable) {
  return function innerFunction(innerVariable) {
    console.log("Outer Variable: " + outerVariable);
    console.log("Inner Variable: " + innerVariable);
  };
}

const newFunction = outerFunction("outside");

newFunction("inside");
```

**실행 결과**

```javascript
Outer Variable: outside
Inner Variable: inside
```

**동작 과정**

1. `outerFunction('outside')`가 호출된다.
2. 내부 함수 `innerFunction`이 반환된다.
3. `outerFunction`의 실행이 종료된다.
4. 반환된 `innerFunction`을 `newFunction`에 저장한다.
5. `newFunction('inside')`를 호출한다.
6. `innerFunction`은 외부 함수의 매개변수인 `outerVariable`에 접근할 수 있다.

일반적으로 함수의 실행이 종료되면 실행 컨텍스트는 제거되지만, 내부 함수가 외부 함수의 변수를 참조하고 있다면 해당 변수는 클로저를 통해 계속 접근할 수 있다.

즉, **클로저는 함수가 선언될 당시의 렉시컬 환경에 대한 참조를 유지하는 것**이다.

## 4. Closure의 활용

클로저는 주로 변수의 접근 범위를 제어하거나 특정 데이터와 상태를 유지하기 위해 사용된다.

### 1) 데이터 은닉 (Data Encapsulation)

클로저를 활용하면 외부에서 직접 접근할 수 없는 비공개 변수를 만들 수 있다.

외부에는 데이터를 조작할 수 있는 함수만 공개하여 데이터의 무분별한 변경을 방지할 수 있다.

```javascript
function createCounter() {
  let count = 0;

  return {
    increment() {
      count++;
      return count;
    },
    getCount() {
      return count;
    },
  };
}

const counter = createCounter();

console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.getCount()); // 2

console.log(counter.count); // undefined
```

`count`는 `createCounter` 내부에서 선언된 지역 변수이므로 외부에서 직접 접근할 수 없다.

대신 `increment()`와 `getCount()`를 통해서만 값을 변경하거나 확인할 수 있다.

### 2) 비동기 작업 (Asynchronous)

클로저는 비동기 작업에서 외부 함수의 변수를 유지하고 참조할 때 활용할 수 있다.

```javascript
function delayedMessage(message) {
  setTimeout(() => {
    console.log(message);
  }, 1000);
}

delayedMessage("Hello, Closure!");
```

`setTimeout`의 콜백 함수는 1초 후에 실행되지만, 외부 함수의 매개변수인 `message`에 접근할 수 있다.

이는 콜백 함수가 선언된 렉시컬 환경을 기억하고 있기 때문이다.

### 3) 모듈 패턴 (Module Pattern)

클로저를 활용하면 관련 데이터와 함수를 하나로 묶고, 외부에 필요한 기능만 공개할 수 있다.

```javascript
const counterModule = (function () {
  let count = 0;

  return {
    increment() {
      count++;
      return count;
    },
    decrement() {
      count--;
      return count;
    },
    getCount() {
      return count;
    },
  };
})();

console.log(counterModule.increment()); // 1
console.log(counterModule.increment()); // 2
console.log(counterModule.decrement()); // 1
console.log(counterModule.getCount()); // 1
```

`count` 변수는 외부에서 직접 접근할 수 없으며, 반환된 메서드를 통해서만 조작할 수 있다.

이처럼 클로저를 활용하면 데이터와 관련 기능을 캡슐화하여 코드의 응집도와 유지보수성을 높일 수 있다.
