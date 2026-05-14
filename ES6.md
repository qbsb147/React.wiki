## ES6란?

2015년에 발표된 자바스크립트의 6번째 버전이며 공식 명칭은 ECMAScript 2015이다
- 이전까지의 자바스크립트는 일관성이 부족하고 문법이 불편했다.
- ES6는 가장 큰 변화를 가져왔으며 사용성과 생산성을 크게 향상시켰다.
- 이는 현대 자바스크립트의 기반이 되는 버전이다.
- React 코드 대부분이 ES6 문법으로 작성되어있다. React 공식 문서, 예제, 컴포넌트 작성 방식 대부분이 const, let, 화살표 함수, 구조 분해, 스프레드, 클래스, import/export 등 ES6 기반으로 되어 있어서, 이 문법을 모르고 React를 배우면 React를 이해하기 어려워진다.

### 1. `const`, `let` 선언
- ES6 이전에는 변수 선언 시 `var`를 사용했는데, `var`은 함수 내에서만 지역 변수로 유지된다.
- ES6 이후에는 `let`, `const`의 경우 함수가 아닌 블록 단위에서 지역변수로 선언된다.
- 이는 블록 스코프이다.
  - 블록 스코프는 블록({})내부에서 선언된 변수는 해당 블록에서만 접근 가능한 걸 말한다.

* `var`
```javascript
function hello() {
  for (var i=0; i<12; i++) {
    ...
  }
  console.log(i)   //접근가능
}

hello();  //12
```
* `let`
```javascript
function hello() {
  for (let i=0; i<12; i++) {
    ...
  }
  console.log(i)   //접근 불가
}
hello();  //ReferenceError: i is not defined
```

### 1. 화살표 함수
- 문법이 간결해진다.
- 