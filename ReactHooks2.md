# ReactHooks

## useMemo: 계산 결과 캐싱
`useMemo`는 React에서 계산 비용이 큰 작업의 결과를 캐싱하여, 불필요한 재계산을 막고 성능을 최적화하는 훅이다.  

### 언제 사용하는가?
- 무거운 연산을 랜더링마다 반복하고 싶지 않을 때
- 동일한 값을 계쏙 계싼할 필요 없이, 의존성 값이 바뀔 때만 재계산하고 싶을 때
- 컴포넌트가 불필요하게 다시 렌더링되면서 계산이 반복될 때

### 기본 문법
```javascript
const memoizedValue = useMemo(() => {
  // 복잡한 계산
  return result;
}, [dependency]);
```
- `dependency` 값이 변경되었을 때만 계산이 다시 수행됨
- 그렇지 않으면 이전 결과(memoizedValue)를 그대로 재사용함

### 주의할 점
- `useMemo(() => expensiveCalc(), [])`는 초기 마운트 시 한 번만 계산
- 의존성 배열을 정확히 관리하지 않으면 버그 유발 가능하다
- 너무 자주 사용하면 오히려 코드 복잡도만 높아진다.

useCallback: 함수 캐싱
`useCallback`은 함수를 메모이제이션해서, 컴포넌트가 리렌더링될 때 동일한 함수 객체를 재사용할 수 있도록 해주는 React 훅이다. -> 컴포넌트가 다시 렌더링되더라도, 의존성 배열에 변화가 없다면 함수를 새로 만들지 않고 기존 함수를 재사용한다.

### 언제 사용하나?
- 자식 컴포넌트에 콜백 함수를 props로 전달할 때
- 컴포넌트가 불필요하게 리렌더링되는 것을 방지하고 싶을 때
- 이벤트 핸들러나 콜백 함수가 불필요하게 매번 새로 만들어지는 것을 막고 싶을 때

### 기본 문법
```javascript
const memoizedFn = useCallback(() => {
  // 실행할 함수 내용
}, [의존성]);
```
- 의존성이 변경될 때만 새로운 함수를 생성한다.
- 그렇지 않으면 이전에 만든 함수 객체를 재사용한다.

### 주의할 점
- 모든 함수에 `useCallback`을 쓰는 건 오히려 비효율.
- 리렌더가 자주 일어나지 않거나, 전달되는 함수가 단순한 경우에는 그냥 함수 선언이 더 나음
- "props로 전달 + React.memo"조합일 때만 유의해서 사용


### `useMemo` vs `useCallback` 차이점

항목 | useMemo | useCallback
-- | -- | --
목적 | 계산된 값(value)을 캐싱 | 함수(function)를 캐싱
반환값 | 메모이제이션된 값 | 메모이제이션된 함수
사용 예시 | 복잡한 계산 결과, 정렬, 필터링 등 | 자식 컴포넌트에 함수 props로 전달할 때
주로 함께 쓰는 것 | 컴포넌트 내부 계산식 | React.memo와 함께 자식 리렌더 방지용
계산 실행 시점 | 의존성 값이 바뀔 때만 계산 재실행 | 의존성 값이 바뀔 때만 함수 재생성
리렌더링 발생 여부 | ❌ 발생시키지 않음 (단순히 값/함수 기억용) | ❌ 동일
예시 | useMemo(() => 무거운계산, [값]) | useCallback(() => 핸들러함수, [값])


## useEffect: 사이드 이펙트 처리

useEffect 는 React에서 컴포넌트가 렌더링된 이후 실행되어야 하는 작업(=사이드 이펙트)을 처리할 때 사용하는 훅

비동기 API 호출, 이벤트 등록/해제, 타이머 설정, DOM 접근 등의 작업은 화면에 바로 나타나는 UI 변경 외의 부가 작업이므로 useEffect내부에서 처리해야 한다.

```jsx
useEffect(() => {
  // Mount, Update시 실행할 작업 (effect)
  return () => {
    // UnMount시 실행할 작업
  };
}, [의존성]);
```

### 기본 개념

- `useEffect`는 컴포넌트가 마운트(처음 렌더)되거나, 업데이트(의존성 값 변경)될 때 실행된다.
- 의존성 배열(`[]`)을 통해 언제 실행할지 조건을 지정할 수 있다.
- 리턴되는 함수는 컴포넌트 언마운트 시 또는 다음 effect 실행 직전에 실행된다.

### 주요 용도

1. 데이터 요청 (API 호출)
2. 이벤트 리스너 등록/제거
3. setTimeout / setInterval 같은 타이머 설정
4. 로컬 스토리지 접근, 외부 라이브러리 사용
5. 컴포넌트 생명주기 대체 (componentDidMount / componentDidUpdate / componentWillUnmount)

### 사용 예시

### 1. 마운트 시 한 번만 실행 (`componentDidMount` 역할)

```jsx
useEffect(() => {
  console.log("컴포넌트가 처음 마운트됨");
}, []);
```

### 2. 특정 값이 변경될 때만 실행 (`componentDidUpdate` 역할)

```jsx
useEffect(() => {
  console.log("count가 변경됨:", count);
}, [count]);
```

### 3. 정리(clean-up) 로직 추가 (`componentWillUnmount` 역할)

```jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log("1초마다 실행");
  }, 1000);

  return () => {
    clearInterval(timer); // 언마운트 시 타이머 제거
    console.log("타이머 정리");
  };
}, []);
```

### 주의 사항

- 의존성 배열을 빠뜨리면 불필요한 재실행 발생 → 성능 문제 유발 가능