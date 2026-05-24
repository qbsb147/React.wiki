# Zustand란?

- 리액트 프로젝트에서 전역 상태(전역 스토어)를 아주 간단하게 관리할 수 있는 경량 상태관리 라이브러리
- Redux나 MobX보다 훨씬 가볍고, 코드가 짧고 직관적임
- 함수 하나로 전역 상태를 선언하고, 어디서든 꺼내 쓸 수 있음
- 상태가 바뀌면 자동으로 연결된 컴포넌트가 리렌더링

## 기본 사용법

### 라이브러리 설치
```cmd
npm install zustand
```

## 스토어 생성
- Store란?
- 독일어로 "상태"라는 의미  
Zustand에서 "전역 상태"와 "상태 변경 함수(액션)"를 한 번에 담아두는 공간
- 상태(state): 실제로 저장/관리할 값 (예: count, user, 리스트 등)
- 액션(action): 상태를 바꾸는 함수 (예: increase, addUser 등)
- `create` 함수를 사용해 스토어(전역상태관리 훅)를 만든다.

```javascript
import { create } from "zustand";

const useCounterStore = create((set, get) => ({
  count: 0,
  // set의 콜백으로 상태를 바로 업데이트 (불변성 보장)
  increase: () => set((state) => ({ count: state.count + 1 })),
  // get()으로 현재 상태값을 직접 읽어서 업데이트
  decrease: () => set({ count: get().count - 1 }),
}));

export default useCounterStore;
```

> get() 방식은 set를 호출하기 직전에 `count`의 값을 읽고 가져오기 때문에 항상 최신 상태가 아닐 수 있다. 따라서 이는 과거값일 수도 있는 것이다. 그러나 콜백을 사용하면 `count`의 값을 set 실행 시점에 값을 읽고 바로 값을 변경하기 때문에 불변성이 유지될 수 있는 것이다.

### 스토어 값 사용
```javascript
function Counter() {
  // 필요한 상태와 함수만 골라서 사용
  const { count, increase, decrease } = useCounterStore();

  return (
    <div>
      <h2>카운트: {count}</h2>
      <button onClick={increase}>증가</button>
      <button onClick={decrease}>감소</button>
    </div>
  );
}
```

### 여러 컴포넌트에서 상태 공유
```
function Display() {
  const count = useCounterStore((state) => state.count);
  return <p>현재 카운트: {count}</p>;
}
```
- `useCounterStore` 훅을 여러 컴포넌트에서 불러와도 상태는 공유되고, 변경되면 해당 컴포넌트만 리렌더링된다.
- 컴포넌트가 마운트 되면 store에 구독을 등록하고 컴포넌트가 언마운트되면 구독 해제된다. 따라서 마운트된 컴포넌트에서 상태를 사용하는 곳에서만 공유한다.

비동기 업데이트 예시
```javascript
const useStore = create((set) => ({
  items: [],
  fetchItems: async () => {
    const response = await fetch('/api/items');
    const data = await response.json();
    set({ items: data });
  },
}));
```

## Zustand를 사용하는 이유

1. 아주 간단한 API로 전역 상태를 관리할 수 있다.
- 복잡한 보일러플레이트(액션/리듀서/Provider 등) 필요 없이, 단 한 줄의 코드로 상태와 상태 변경 함수를 만들 수 있다.
- 가장 많이 사용하는 상태 관리 라이브러리인 Redux와 같이 복잡한 구조 없이 useState처럼 쉽게 전역 상태를 선언/변경/구독이 가능하다

2. 작고 빠르며, 사용법이 직관적이다.
- 라이브러리 크기가 매우 작아 프로젝트가 가벼워진다.
- 불필요한 리렌더링이 적다 (필요한 컴포넌트만 리렌더)
- typescript, immer 등과도 쉽게 연동 가능

3. 비동기/동기 업데이트, 비리액트 환경(plain JS)에서도 사용 가능하다
- 비동기 작업, 외부 API, 서버 상태 동기화 등도 지원한다.
- React에 종속적이지 않고, JS 어디서나 쓸 수 있다.

## 주요 특징 요약
- 코드가 짧고, 쉽고, 빠르다
- Provider, 액션 타입 등 복잡한 구조 불필요하다
> 액션 타입은 
```javascript
function reducer(state, action) {
  switch (action.type) {
    case "INCREASE":
      return { count: state.count + 1 };
    case "DECREASE":
      return { count: state.count - 1 };
    default:
      return state;
  }
}
```
> 와 같이 useReducer 등에서 type으로 분기해 사용하는 것을 말한다.
- 필요한 값만 구독 가능 (최소 리렌더링)
- JS 어디서든 사용 가능 (비리액트 환경도 지원)

## 정리
- Zustand는 가장 심플하고 빠르게 전역 상태를 관리할 수 있는 리액트 라이브러리
- “useState만큼 쉽고, useContext보다 강력한 전역 상태 관리”가 필요할 때 딱 적합
- 중/대규모 프로젝트에서 Redux보다 가볍게 전역 상태 관리가 필요할 때 사용함

## Zustand vs Context API 비교

항목 | Zustand | Context API
-- | -- | --
개념/역할 | 전역 상태관리 “전용 라이브러리” | 리액트 내장 “값 전달 메커니즘” (실질적인 전역 상태 X)
설정 난이도 | 매우 간단 (스토어 함수 1줄) | 비교적 간단하지만, Provider/Consumer 필요
리렌더링 성능 | 필요한 값만 구독, 리렌더 최소화 (최적화 O) | 값이 바뀌면 Provider 하위 전체 리렌더 (완전한 최적화 X)
코드 복잡도 | 스토어 함수 + 훅 호출만으로 끝! | 여러 Context 만들면 코드가 금방 복잡해짐
비동기/미들웨어 | 내장 지원 (fetch, immer, 미들웨어 등 쉽게 확장) | 직접 구현(복잡)
Provider 필요 | 필요 없음! 어디서든 훅만 호출 | 반드시 Provider로 감싸야 함
실무 확장성 | 중/대규모 앱, 많은 상태, 도메인별 스토어에 강함 | 소규모, 간단한 전역값(테마, 언어 등)에 적합
주요 사용처 | 실무형 상태관리, 복잡한 앱, 다양한 상태, 비동기 | 테마, 로그인정보, 언어설정 등 전역 “읽기 값”