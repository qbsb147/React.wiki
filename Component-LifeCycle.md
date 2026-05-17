# 클래스 컴포넌트 vs 함수형 컴포넌트

## 클래스 컴포넌트(Class Component)
클래스 컴포넌트는 자바스크립트의 클래스를 사용하여 작성된 컴포넌트입니다.  
클래스 컴포넌트에서는 React.Component를 상속받고, 필수적으로 `render()` 메서드를 구현해야 합니다.  
클래스 컴포넌트는 상태(state)와 생명주기 메서드를 사용할 수 있다는 장점이 있습니다.  

```javascript
import React, { Component } from "react";

class MyComponent extends Component {
    constructor(props){
        super(props);
        this.state = {
            count: 0
        }
    }

    increment = () => {
        this.setState({ count: this.state.count + 1 });
    };

    render(){
        return(
            <div>
                <p>Count: {this.state.count}</p>
                <button onClick={this.increment}>increment</button>
            </div>
        )
    }
}

export default MyComponent;
```

### 클래스 컴포넌트 예시 설명
- constructor(props): 클래스 컴포넌트는 생성자(constructor) 메서드를 사용하여 초기 상태(state)를 설정합니다.  
`super(props)`는 부모 클래스인 `React.Component`의 생성자를 호출하여 `props`를 상속받습니다.

- state: 컴포넌트의 상태를 `this.state`로 관리합니다. `state`는 컴포넌트의 데이터를 저장하고, 상태가 변경될 때마다 UI가 업데이트됩니다.

- setState(): 상태를 업데이트하는 메서드입니다. `this.setState()`를 호출하면 상태가 변경되고, 컴포넌트는 다시 렌더링됩니다.

- render(): `render()` 메서드는 JSX를 반환하며, 컴포넌트의 UI를 구성합니다. 이 메서든ㄴ 항상 필요하며, 상태나 props에 따라 동적으로 UI를 반환합니다.

### 클래스 컴포넌트 특징
1. 상태 관리
- 클래스 컴포넌트에서는 `this.state`로 상태를 정의하고, `this.setState()`로 상태를 업데이트합니다.  
  상태가 변경되면 컴포넌트가 다시 렌더링됩니다.

2. 생명주기 메서드
- 클래스 컴포넌트는 컴포넌트의 생명주기를 다룰 수 있는 여러 메서드를 제공합니다. 
   - componentDidMount() : 컴포넌트가 마운트 된 후
   - shouldComponentUpdate() : 업데이트 여부 확인
   - componentDidUpdate() : 업데이트 후 실행

3. 구조
- 클래스 컴포넌트는 `class`문법을 사용하며, 반드시 `render()` 메서드를 구현해야 합니다.  
`render()` 메서드는 JSX를 반환하여 UI를 구성합니다.

4. 복잡한 로직 처리
- 클래스 컴포넌트는 생명주기 메서드를 통해 컴포넌트의 다양한 상태를 관리하고, 복잡한 로직을 처리하는데 유리합니다.

## React Life Cycle이란?
모든 리액트 컴포넌트는 생명주기가 존재한다.
컴포넌트는 생성(Mouning) -> 업데이트(Updating) -> 제거(Unmounting)의 생명주기를 가진다.
클래스 컴포넌트는 라이프 사이클 메서드를 활용하고 함수 컴포넌트는 Hook을 사용한다.

출처 : https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/
<img width="933" height="531" alt="image" src="https://github.com/user-attachments/assets/947ddf04-059c-47c8-b626-8b2aa804f0ce" />

### 마운트 시 호출되는 메서드 순서
컴포넌트의 인스턴스가 생성되어 DOM 상에 삽입될 때에 순서대로 호출
1. [onstructor()](https://ko.legacy.reactjs.org/docs/react-component.html#constructor) : state 초기화에 사용됨
2. [static getDerivedStateFromProps()](https://ko.legacy.reactjs.org/docs/react-component.html#static-getderivedstatefromprops) : props 변경 시 state를 동기화할 때 사용
3. [render()](https://ko.legacy.reactjs.org/docs/react-component.html#render) : UI를 그리는 함수
4. [componentDidMount()](https://ko.legacy.reactjs.org/docs/react-component.html#componentdidmount) : 화면에 처음 렌더링된 후 실행

### 업데이트 시 호출되는 메서드 순서
props 또는 state가 변경되면 갱신이 발생합니다. 아래 메서드들은 컴포넌트가 다시 렌더링될 때 순서대로 호출됩니다.
1. [static getDerivedStateFromProps()](https://ko.legacy.reactjs.org/docs/react-component.html#static-- - getderivedstatefromprops) : props 변경 시 state를 동기화하기 위해 렌더 전에 호출
2. [shouldComponentUpdate()](https://ko.legacy.reactjs.org/docs/react-component.html#shouldcomponentupdate) : 리렌더링 여부를 결정 (true면 render 실행)
3. [render()](https://ko.legacy.reactjs.org/docs/react-component.html#render) : UI를 그리는 함수 (JSX 반환)
4. [getSnapshotBeforeUpdate()](https://ko.legacy.reactjs.org/docs/react-component.html#getsnapshotbeforeupdate) : DOM 업데이트 직전에 호출되어 이전 상태를 캡처
5. [componentDidUpdate()](https://ko.legacy.reactjs.org/docs/react-component.html#componentdidupdate) : 업데이트 후 호출되어 변경 결과 기반 로직 처리

### 마운트 해제
컴포넌트가 DOM 상에서 제거될 때 호출됩니다.
- [componentWillUnmount()](https://ko.legacy.reactjs.org/docs/react-component.html#componentwillunmount) : 이벤트 리스너 등 정리(cleanup)에 사용됨

<img width="1180" height="692" alt="image" src="https://github.com/user-attachments/assets/4e5e6c7e-2a46-4c40-ac3a-18adb7c92ff3" />

React의 Lifecycle Methods는 컴포넌트가 생성되고, 업데이트되며, 제거되는 과정에서 발생하는 다양한 단계에 대해 정의된 메서드입니다. 클래스 컴포넌트에서만 사용할 수 있으며, 각 생명주기 단계마다 호출되는 특정 메서드들이 있습니다. 이 메서드들은 컴포넌트의 생명주기 동안 특정 작업을 실행할 수 있도록 도와줍니다.

### React 생명주기 (Lifecycle) 단계

React 컴포넌트는 크게 3단계로 나눌 수 있습니다:

1. **마운팅(Mounting)**: 컴포넌트가 처음 DOM에 추가될 때
2. **업데이트(Updating)**: 컴포넌트의 상태나 속성(props)이 변경될 때
3. **언마운팅(Unmounting)**: 컴포넌트가 DOM에서 제거될 때

그리고 각 단계마다 호출되는 메서드들이 있습니다. 해당 메서드들을 통해 상태변경시 원하는 동작을 하도록 코드를 작성할 수 있습니다.

### 1. 마운팅(Mounting) 단계
### `constructor(props)`

- 컴포넌트가 생성될 때 호출됩니다. 이 메서드는 초기 상태를 설정하거나, props를 기반으로 상태를 설정하는 데 사용됩니다.
- `super(props)`는 부모 클래스의 생성자를 호출하며, 여기서 `this`를 사용할 수 있게 됩니다.

```jsx
constructor(props) {
  super(props);
  this.state = {
    count: 0
  };
}
```

### `static getDerivedStateFromProps(nextProps, nextState)`

- 컴포넌트가 새로운 props를 받기 전에 호출됩니다.
- 컴포넌트의 state를 props에 맞게 업데이트할 수 있습니다.
- 이 메서드는 렌더링 직전에 호출되며, 리턴값은 새로운 상태 객체나 `null`이 될 수 있습니다.
- **주의**: `getDerivedStateFromProps`는 렌더링 중에 호출되므로 성능에 영향을 미칠 수 있습니다.

```jsx
static getDerivedStateFromProps(nextProps, nextState) {
  if (nextProps.value !== nextState.value) {
    return {
      value: nextProps.value
    };
  }
  return null;
}
```
### **`componentDidMount()`**

- 컴포넌트가 마운트(렌더링)된 직후 호출됩니다. 여기서 외부 API 호출, 데이터 페칭, 이벤트 리스너 추가 등을 수행할 수 있습니다.
- **주요 용도**: 서버에서 데이터를 가져오거나, 컴포넌트가 DOM에 렌더링된 후 실행해야 하는 작업을 처리합니다.

```jsx
componentDidMount() {
  console.log('컴포넌트가 마운트되었습니다.');
}
```

### 2. 업데이트(Updating) 단계

업데이트는 컴포넌트의 상태(state)나 속성(props)이 변경될 때 발생합니다.

### `static getDerivedStateFromProps(nextProps, nextState)`

- 위에서 설명한 대로, 이 메서드는 컴포넌트가 새로운 props를 받을 때마다 호출됩니다. 상태를 props와 동기화해야 할 때 유용합니다.

### `shouldComponentUpdate(nextProps, nextState)`

- 컴포넌트가 리렌더링할 필요가 있는지 여부를 결정합니다. `true`를 리턴하면 컴포넌트가 리렌더링되고, `false`를 리턴하면 리렌더링을 방지합니다.
- **최적화**: `shouldComponentUpdate`는 성능 최적화에 유용하게 사용될 수 있습니다. 불필요한 렌더링을 방지할 수 있습니다.

```jsx
shouldComponentUpdate(nextProps, nextState) {
  return nextState.count !== this.state.count;  // 상태가 다를 때만 리렌더링
}
```

### `getSnapshotBeforeUpdate(prevProps, prevState)`

- 컴포넌트가 DOM을 업데이트하기 직전에 호출됩니다. 이 메서드는 `render()`가 호출되고 나서, DOM이 변경되기 전에 어떤 정보를 캡처할 필요가 있을 때 사용합니다.
- 이 메서드는 `componentDidUpdate`에 전달되는 세 번째 인자로 캡처된 정보를 반환합니다.
```jsx
getSnapshotBeforeUpdate(prevProps, prevState) {
  if (prevState.count !== this.state.count) {
    return 'Some data to capture before update';
  }
  return null;
}
```

### `componentDidUpdate(prevProps, prevState, snapshot)`

- 컴포넌트가 업데이트된 후 호출됩니다. 이 메서드에서는 이전 props와 state, `getSnapshotBeforeUpdate`에서 반환된 snapshot 값을 사용할 수 있습니다.
- **주요 용도**: DOM에 대한 직접적인 조작이나, 새로운 데이터 요청을 처리하는 데 유용합니다.

```jsx
componentDidUpdate(prevProps, prevState, snapshot) {
  console.log('컴포넌트가 업데이트되었습니다.');
}
```

### 3. 언마운팅(Unmounting) 단계
언마운팅은 컴포넌트가 DOM에서 제거될 때 발생합니다.

### `componentWillUnmount()`

- 컴포넌트가 언마운트되기 직전에 호출됩니다. 이 메서드에서는 이벤트 리스너를 제거하거나, 타이머를 클리어하는 등의 정리 작업을 할 수 있습니다.

```jsx
componentWillUnmount() {
  console.log('컴포넌트가 언마운트됩니다.');
}
```

### 4. 에러 처리 (Error Handling)

에러 경계를 사용하여 자식 컴포넌트에서 발생한 오류를 잡고, UI에 에러 메시지를 표시할 수 있습니다.

### `static getDerivedStateFromError(error)`

- 자식 컴포넌트에서 오류가 발생할 때 호출됩니다. 이 메서드는 컴포넌트의 상태를 업데이트하여 에러 메시지를 표시하거나, 에러 상태를 처리할 수 있습니다.

### `componentDidCatch(error, info)`

- 컴포넌트에서 자식 컴포넌트의 에러를 처리할 수 있는 메서드입니다. 에러를 로깅하거나, 에러를 사용자에게 알리는 등의 작업을 할 수 있습니다.

## 클래스 컴포넌트를 현재 많이 사용하지 않는 이유

1. 함수형 컴포넌트와 React Hooks:
    - React 16.8에서 도입된 **React Hooks**는 함수형 컴포넌트에서도 상태 관리(`useState`)와 생명주기 기능(`useEffect`)을 사용할 수 있게 해주었습니다. 이는 함수형 컴포넌트가 클래스 컴포넌트의 기능을 대체할 수 있게 만든 중요한 변화입니다.
2. 코드의 간결성:
    - 함수형 컴포넌트는 클래스 컴포넌트에 비해 코드가 간결하고 읽기 쉽습니다. 클래스 컴포넌트는 `this` 키워드를 사용해야 하는데, 이는 코드의 가독성을 떨어뜨리고 실수를 유발할 수 있습니다.
3. 보다 나은 성능:
    - 함수형 컴포넌트는 간단하고 가벼운 구조로, React의 최적화 기능을 더 잘 활용할 수 있습니다. React가 리렌더링 최적화 작업을 더 잘 처리할 수 있도록 돕습니다.
4. 배우기 쉬운 API:
    - React Hooks API는 클래스 컴포넌트보다 직관적이고 사용하기 쉬운 API를 제공합니다. 함수형 컴포넌트는 코드가 짧고, 상태와 생명주기를 훅으로 간편하게 관리할 수 있습니다.
5. 지속적인 진화:
    - React 팀은 함수형 컴포넌트와 Hooks를 중심으로 개발을 계속하고 있습니다. 많은 새로운 기능들이 함수형 컴포넌트와 훅을 지원하도록 구현되고 있어, 향후 유지보수나 코드 작성 시 더 많은 장점을 제공합니다.
