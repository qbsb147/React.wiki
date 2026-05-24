# ReactHooks

## useContext : 전역처럼 데이터 공유하기 
`useContext`는 리액트의 컨텍스트(Context) 시스템에서 데이터를 꺼내 쓰기 위한 훅이다.  
복잡한 컴포넌트 구조에서, props를 여러 단계에 걸쳐 전달하는 대신, 원하는 컴포넌트에서 바로 데이터를 사용할 수 있게 도와준다.  

```javascript 
// 1. context 생성
const MyContext = createContext();
//React가 사용할 Context 객체 생성

// 2. Context Provider로 값 공급
<MyContext.Provider value={공유할_값}>
   {/* 이 내부의 컴포넌트들은 모두 useContext로 값 접근 가능 */}
<MyContext.Provider>
```

// 3. 하위 컴포넌트에서 값 소비
const value = useContext(MyContext);
// MyContext: createContext() 생성한 컨텍스트 객체
// value: Provider에서 전달한 value를 가져옴

### 기본 개념
- Context는 전역처럼 데이터를 공유할 수 있는 메커니즘으로 특정 Context 객체에서 제공하는 값을 가져옵니다.
- Context Provider로 감싸진 컴포넌트 트리 안에서만 사용할 수 있다.
- React 내부적으로 props 없이도 데이터를 주고받을 수 있게 만들어준다.

### 작동 원리
1. Context 생성: `createContext()`를 사용해 Context를 생성한다.
2. Provider로 값 전달: 최상위에서 `<Context.Provider value={...}'로 값을 공급한다.
3. useContext로 값 소비: 하위 컴포넌트에서 `useContext(Context)`를 호출해 값을 가져온다.

### 상태 "공유하기"
여러 컴포넌트에서 동일한 값을 사용해야 할 때, 이 값을 상위 컴포넌트에서 Context로 감싸고 하위에서 `useContext`로 호출하면 된다.

Context를 사용하는 이유
- props drilling 제거: 
   - 상위에서 하위로 props를 일일이 전달하지 않아도 됨
- 데이터 접근 단순화:
   - 원하는 컴포넌트에서 바로 데이터 접근 가능
- 글로벌 설정 관리 용이: 
   - 로그인 정보, 테마, 다국어 설정, 사용자 설정 등 전역 상태 관리에 유용

전달되는 값의 변경에 따른 영향
- Context의 `value`가 변경되면, 해당 Context를 사용 중인 모든 하위 컴포넌트가 자동으로 리렌더링 된다.
- 따라서, 자주 바뀌는 값이라면 불필요한 렌더링을 피하기 위한 최적화(useMemo, 분리 렌더링 등)이 필요할 수 있다.

> 분리 렌더링은 다음과 같이 나누는 것을 얘기한다.

```javascript
const value = { user, theme };

<MyContext.Provider value={value}>
  <A />  // user만 사용
  <B />  // theme만 사용
</MyContext.Provider>
```
> 상태가 이렇게 되어있어 하나만 바꿔도 2개의 컴포넌트가 리렌더링 된다.
> 하지만 이렇게 Context 자체를 분리한다면
```javascript
<UserContext.Provider value={user}>
  <ThemeContext.Provider value={theme}>
    <A />  // user만 구독
    <B />  // theme만 구독
  </ThemeContext.Provider>
</UserContext.Provider>
```
> theme 변경 시 A는 영향이 없다.

```javascript
function Parent() {
  const { user, theme } = useContext(MyContext);

  return (
    <>
      <UserView user={user} />
      <ThemeView theme={theme} />
    </>
  );
}
```

### 주의사항
- 모든 상태를 Context를 담는 것은 비효율적일 수 있다. 값이 자주 바뀌거나 컴포넌트 수가 많아지면 성능 문제가 생길 수 있기 때문이다, Context는 자주 바뀌지 않는 전역적인 값(예: 테마, 사용자 정보 등)에 사용하는 것이 좋다.

## CustomHook: 나만의 훅 만들기
`Custom Hook`은 React의 기본 훅(useState, useEffect 등)을 조합하여 재사용 가능한 로직을 추출한 함수이다.
컴포넌트 간에 반복되는 로직(입력 상태 관리, API 호출, 이벤트 등록 등)을 커스텀 훅으로 분리하면 코드를 더 깔끔하고 유지보수하기 쉽게 만들 수 있다.

```javascript
// 파일: useInput.js
import { useState } from "react";

function useInput(initialValue) {
  const [value, setValue] = useState(initialValue);

  const onChange = (e) => {
    setValue(e.target.value);
  };

  return { value, onChange };
}

export default useInput;
```

```javascript
// 사용 예시
const name = useInput("");
<input value={name.value} onChange={name.onChange} />;
```

기본 개념
- 이름은 반드시 `use`로 시작해야 함 -> React가 이 함수를 훅으로 인식함 
- 컴포넌트가 아닌 일반 함수지만 내부에 `useState`, `useEffect`등의 훅을 사용할 수 있다.
- 상태와 로직을 캡슐화하고 재사용 가능하다

Custom Hook의 장점
1. 코드 재사용
- 반복되는 훅 로직(예: 입력값 관리, API 호출 등)을 추출해서 재사용 가능
- 여러 컴포넌트에서 같은 커스텀 훅을 불러와 동일한 기능 구현

2. 관심사 분리(Separation of Concerns)
- UI와 로직을 깔끔하게 나눌 수 있어서 유지보수 및 테스트가 쉬워짐
- 컴포넌트으 UI에 집중, 훅은 동작과 상태 처리에 집중

3. 가독성 향상
- useState, useEffect, useRef 등 여러 훅이 섞인 로직을 하나의 함수로 캡슐화
- 컴포넌트가 더 간결하고 읽기 쉬워짐

4. 독립적인 상태 관리
- 커스텀 훅은 호출될 때마다 자체적인 state와 effect를 가짐
- 동일한 커스텀 훅을 여러 곳에서 호출해도 서로 간섭하지 않음

Custom Hook 사용 시 주의 사항
1. 훅의 규칙을 그대로 따라야 함
- 이름이 `use`로 시작하지 않으면 React가 훅으로 인식하지 못함
- 조건문, 반복문, 중첩 함수 안에서 호출 X
- 반드시 컴포넌트 또는 다른 커스텀 훅의 최상단에서만 호출

2. 상태는 공유되지 않음
- 커스텀 훅은 로직을 공유하는 것이며, 내부 상태는 각각 독립적임
- 여러 곳에서 호출해도 각각 별개로 동작함

3. 남발은 피해야 함
- 단순하거나 짧은 로직까지 전부 커스텀 훅으로 만들면 코드가 지나치게 분리되어 오히려 가독성 저하