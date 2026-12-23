# 실행 컨텍스트, 호이스팅, 스코프 체이닝 (JavaScript)

## 1. 실행 컨텍스트 (Execution Context)

코드를 실행하는 데 필요한 정보를 담은 환경.
전역 코드가 시작될 때 전역 컨텍스트가 만들어지고, 함수를 호출할 때마다 새 컨텍스트가 **콜 스택**에 쌓인다.

### 구성 요소

- **환경 레코드**: 변수, 함수, 매개변수를 기록
- **외부 환경 참조**: 바깥 스코프의 환경을 가리킴
- **this 바인딩**: 해당 실행에서 `this`가 가리키는 값

### 처리 단계

1. **생성 단계**: 선언을 먼저 환경 레코드에 등록
2. **실행 단계**: 코드를 한 줄씩 실행하며 값 할당

## 2. 호이스팅 (Hoisting)

생성 단계에서 선언이 먼저 등록되어, 선언이 스코프 맨 위로 끌어올려진 것처럼 동작하는 현상.
실제로 코드가 이동하는 것은 아니다.

```js
console.log(a); // undefined
var a = 1;

foo(); // "foo"
function foo() {
  console.log("foo");
}

bar(); // TypeError: bar is not a function
var bar = function () {};
```

```js
console.log(b); // ReferenceError
let b = 2;
```

| 선언 방식               | 생성 단계의 상태         | 선언 전 접근     |
| ----------------------- | ------------------------ | ---------------- |
| `var`                   | `undefined`로 초기화     | `undefined`      |
| `let`, `const`, `class` | 등록만 되고 초기화 안 됨 | `ReferenceError` |
| 함수 선언문             | 함수 전체가 준비됨       | 정상 호출        |

**TDZ(Temporal Dead Zone)**: `let`, `const`, `class`도 호이스팅되지만, 초기화 전까지는 접근할 수 없다.

## 3. 스코프 체이닝 (Scope Chaining)

현재 스코프에 변수가 없으면 외부 환경 참조를 따라 바깥으로 찾아가는 과정.
끝까지 없으면 `ReferenceError`가 발생한다.

```js
const x = "전역";

function outer() {
  const x = "outer";
  function inner() {
    console.log(x);
  }
  return inner;
}

const fn = outer();
fn(); // "outer"
```

- **렉시컬 스코프**: 바깥 스코프는 함수를 _호출한_ 위치가 아니라 _정의한_ 위치로 결정된다.
- **클로저**: `outer` 실행이 끝난 뒤에도 `inner`는 `outer`의 변수에 접근할 수 있다.

## 정리

실행 컨텍스트가 만들어질 때 선언이 먼저 등록되어 **호이스팅**이 나타나고, 외부 환경 참조를 따라 변수를 찾는 것이 **스코프 체이닝**이다.
