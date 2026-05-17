# 리액트의 기초문법과 구성

## 직관적인 리액트의 JSX문법

### JSX(JavaScript XML)
JavaScript 안에 있는 HTML 코드, 리액트(React)에서 컴포넌트를 정의하고 UI를 생성하는데 사용되는 JavaScript의 확장 문법
JSX는 HTML과 비슷한 문법을 사용하지만, 실제로는 JavaScript 코드로 변환되어 실행된다.

### JSX의 특징
1. HTML과 비슷한 문법
JSX는 HTML과 매우 유사한 문법을 사용하여 UI를 정의합니다. 하지만 이는 JavaScript로 변환되기 때문에, HTML이 아니라 JavaScript 코드입니다. 

2. JavaScript 표현식 삽입
JSX에서는 중괄호 {}를 사용하여 JavaScript 표현식을 삽입할 수 있습니다.
이를 통해 동적으로 값을 바인딩하거나 계산된 값을 표시할 수 있습니다.

```javascript
const name = "John";
const element = <h1>Hello, {name}!</h1>;
```

3. 속성 사용
JSX에서 HTML 속성을 camelCase로 작성해야 합니다. 예를 들어, HTML에서 `class` 속성은 JSX에서 `className`으로 사용됩니다.
```javascript
const element = <div className="my-class">Hello, world!</div>;
```

4. 반환하는 요소는 하나여야 한다.
JSX는 여러 요소를 한 번에 반환할 수 없기 때문에, 하나의 부모 요소로 묶어야 합니다. 예를 들어, 여러 `<div>`를 반환하려면 하나의 부모 요소로 감싸야 합니다.

```javascript
const element = (
  <div>
    <h1>Hello, world!</h1>
    <p>This is a JSX example.</p>
  </div>
);
```
5. 주석 처리
JSX에서 JavaScript 주석은 `{/* comment */}` 형식으로 작성해야 합니다.
```javascript
const element = <div>{/* This is a comment */}</div>;
```

### JSX 변환
JSX는 브라우저에서 직접 실행되지 않기 때문에 웹 애플리케이션에서는 Babel(Vite에서는 ESBuild)과 같은 트랜스파일러를 사용해 JSX 코드를 일반적인 JavaScript 코드로 변환해야 합니다. 이 변환 과정에서 JSX는 React.createElement() 함수 호출로 변환됩니다.
예를 들어, 아래와 같은 JSX코드:
```javascript
const element = <h1>Hello, world!</h1>;
```
Babel을 통해 다음과 같은 JavaScript 코드로 변환됩니다.
```javascript
const element = React.createElement('h1', null, 'Hello, world!');
```
이 변환된 코드가 실제로 DOM에 렌더링됩니다.

### JSX의 장점
- **가독성**: HTML과 비슷한 문법을 사용하여 UI를 선언적으로 작성할 수 있기 때문에, 코드가 직관적이고 이해하기 쉽습니다.
- **동적 콘텐츠**: JavaScript를 직접 삽입하여 동적으로 콘텐츠를 렌더링할 수 있습니다.
- **컴포넌트 기반**: JSX는 리액트의 **컴포넌트 기반 아키텍처**와 잘 맞아, 재사용 가능한 UI를 만들 수 있습니다.

## 컴포넌트란?
컴포넌트(Component)는 리액트에서 **UI의 독립적이고 재사용 가능한 부분**을 정의하는 **구성 요소(스스로 상태를 관리하는 캡슐화된 코드 조각)**입니다. 컴포넌트를 사용하면 UI를 **작고 관리 가능한 단위로 나누어** 더 효율적이고 유지보수가 용이한 애플리케이션을 만들 수 있습니다.

재사용성 : 코드를 반복해서 쓰지 말아라
관심사 분리 : 하나의 컴포넌트에 너무 많은 걸 담지 마라

### 컴포넌트의 특징
1. 재사용 가능 : 컴포넌트는 한 번 작성한 후 여러 곳에서 재사용할 수 있습니다.
2. 독립적 : 컴포넌트는 자신만의 상태(state)와 속성(props)을 가질 수 있으며, 독립적으로 렌더링됩니다.
이를 통해 다른 컴포넌트에 영향을 미치지 않고 동작할 수 있습니다.
3. 컴포지션 : 여러 개의 작은 컴포넌트를 결합하여 더 큰 컴포넌트를 만들 수 있습니다.
4. UI와 로직 분리 : 컴포넌트는 UI와 관련된 코드를 하나로 묶을 수 있으며, 뷰(View)와 로직(Logic)을 분리하여 코드의 가독성과 유지보수성을 높일 수 있습니다.

### 주의사항

- 컴포넌트의 이름은 `PascalCase`로 작성
- 의미 단위로 쪼개어 파일을 분리할 것
- 최상위 컴포넌트의 이름은 일반적으로 `App`이다.

## 모듈시스템
모듈 시스템은 기본적으로 ES6 모듈을 사용하며, 두 가지 주요 방식인 `export`와 `import`를 통해 코드를 여러 파일로 나누고 각 파일을 독립적인 단위로 관리할 수 있습니다.
export: 특정 파일에서 변수, 함수, 클래스 등을 외부로 노출시켜 다른 파일에서 사용할 수 있게 만듭니다.
import: 다른 파일에서 내보낸 변수나 함수를 가져옵니다.

import 안의 세부 로직
`import View from './components/View';`
1. View라는 변수를 선언
2. /components/Views.jsx 에서 default export를 찾음
3. 2에서 찾은 default export를 View에 할당

## 컴포넌트 간에 데이터를 전달하는 방법: props

- **부모 -> 자식으로 데이터 전달**
    부모 컴포넌트에서 자식 컴포넌트로 데이터를 전달할 때 `props`를 사용합니다. 자식 컴포넌트는 부모가 전달한 `props`를 사용하여 UI를 렌더링합니다.
    
- **읽기 전용**
    `props`는 자식 컴포넌트에서 **읽기 전용**으로만 사용할 수 있으며, 자식 컴포넌트에서 값을 변경할 수 없습니다. 값이 변경되면 부모 컴포넌트가 변경된 값을 `props`로 다시 전달해주어야 합니다.
    
- **컴포넌트 재사용성 증가**
    `props`를 사용하면 동일한 컴포넌트를 여러 번 재사용할 수 있으며, 각 인스턴스에 다른 데이터를 전달할 수 있어 효율적인 코드 작성이 가능합니다.
    
- **props.children**
컴포넌트 태그 사이에 포함된 자식 요소들을 나타내며 컴포넌트 내부에서 특정 위치에 자식 요소를 렌더링할 수 있다.

```javascript
function Card({ children }) {
  return <div className='card'>{children}</div>;
}

으로 컴포넌트 작성후

<Card>
  <h1>제목</h1>
  <p>내용</p>
</Card>;

컴포넌트를 사용하여 렌더링 결과

html : 
<div class="card">
  <h1>제목</h1>
  <p>내용</p>
</div>
```

### props 데이터 구조 분해 할당 사용하기
구조분해할당이란 객체나 배열의 값을 간단하게 변수로 추출하는 자바스크립트의 문법입니다.
```javascript
const person = {
  name: 'Alice',
  age: 30,
  location: 'New York'
};

const { name, age, location } = person;

console.log(name);     // Alice
console.log(age);      // 30
console.log(location); // New York
```
```javascript
import React from 'react';

// Greeting 컴포넌트에서 props를 구조분해할당을 사용하여 직접 받음
function Greeting({ name, age, location }) {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Age: {age}</p>
      <p>Location: {location}</p>
    </div>
  );
}

// 부모 컴포넌트에서 Greeting 컴포넌트를 호출하고, props를 전달
function App() {
  return (
    <div>
      <Greeting name="Alice" age={30} location="New York" />
    </div>
  );
}

export default App;
```