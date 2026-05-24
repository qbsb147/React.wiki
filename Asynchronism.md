ES6에서 다룬 내용하고 중복되어서 대부분 생략하였다.

# axios : 더 편리한 HTTP 클라이언트

## axios란?

- axios는 자바스크립트에서 HTTP 통신(서버 데이터 요청/전송 등)을 쉽고 강력하게 도와주는 외부 라이브러리
- 브라우저 & Node.js 모두 지원
- Promise 기반 → then/catch/async/await로 사용

## axios의 기본 구조

```jsx
import axios from "axios";

// 1. GET 요청 (데이터 조회)
axios.get("요청URL", [옵션])
  .then(response => {
    // 성공 시 실행 (response.data에 실제 데이터가 담겨 있음)
    console.log(response.data);
  })
  .catch(error => {
    // 실패(에러) 시 실행
    console.error(error);
  });
```

## 왜 fetch 대신 axios를 쓸까?

fetch의 아쉬운 점

- 응답을 .json()으로 한 번 더 파싱해야 함
- 에러 처리가 복잡함 (HTTP 에러도 .catch가 아니라 then에서 분기)
- POST/PUT 등에서 body, header 세팅이 번거로움
- timeout, 요청 취소, 인터셉터 등 고급 기능 부족

axios의 장점

- 요청/응답이 자동으로 JSON 변환
- 에러 처리가 단순
    - HTTP 상태 에러도 .catch로 한 번에 잡힘
- POST/PUT body/헤더 작성이 간단
- timeout, 요청 취소, 인터셉터(요청 보내기 전/응답 받기 전에 중간에서 가로채서 처리하는 기능), 응답 가공 등 다양한 고급 기능 지원
- 구조 분해로 바로 데이터만 받아서 사용 가능
    - fetch: `res.json()` → axios: `res.data`

## 라이브러리 설치

```bash
npm install axios
```

## GET 요청

```jsx
import axios from "axios";

axios.get("https://jsonplaceholder.typicode.com/posts/1")
  .then(response => {
    console.log("받은 데이터:", response.data); // 바로 data!
  })
  .catch(error => {
    console.error("에러 발생:", error);
  });
```

## async/await로 사용

```jsx
import axios from "axios";

async function getPost() {
  try {
    const response = await axios.get("https://jsonplaceholder.typicode.com/posts/2");
    console.log("받은 데이터:", response.data);
  } catch (error) {
    console.error("에러 발생:", error);
  }
}

getPost();
```

## POST 요청

```jsx
import axios from "axios";

axios.post("https://jsonplaceholder.typicode.com/posts", {
  title: "새 글",
  body: "내용입니다",
  userId: 1,
})
  .then(res => console.log("등록된 데이터:", res.data))
  .catch(err => console.error("에러:", err));
```

## **fetch vs axios 비교**

  | fetch | axios
-- | -- | --
기본 지원 | 내장 함수 | 외부 설치 필요
반환값 | Promise (response 객체) | Promise (응답 자체에 data 포함)
데이터 추출 | .json() 메서드로 한 번 더 파싱 필요 | .data 속성에 바로 결과
에러처리 | 네트워크 에러만 .catch, HTTP 에러는 별도 | 네트워크/HTTP 에러 모두 .catch로
옵션 설정 | headers/body 등 직접 객체로 명시 | 더 직관적, 자동화된 옵션
고급기능 | 부족(요청 취소, 인터셉터 등 불편) | 요청 취소, 인터셉터, timeout 등 지원

# useEffect와 비동기 패턴

## 왜 useEffect에서 비동기 요청을 할까?

- React 컴포넌트는 화면만 만드는 게 아니라 외부 서버에서 데이터도 불러와야할 때가 많음
- 예)
    - “앱이 시작되면 최신 게시글을 가져오기”
    - “사용자가 이동한 페이지의 상세 정보 요청하기”
- 이런 외부 데이터 요청(비동기 작업)은 컴포넌트가 렌더링(=화면에 나타남)된 이후에 실행되어야 함
- 그래서 useEffect를 사용!

## useEffect에서 비동기 요청 패턴

## 기본형

```jsx
import { useEffect } from "react";

useEffect(() => {
  // 여기에서 비동기 요청(API, 서버 데이터 불러오기 등)
}, []);
```

- 빈 의존성 배열(`[]`)은 처음 한 번만 실행(컴포넌트 마운트 시)

### 👩‍💻 **fetch/axios로 데이터 불러오기 (Promise 방식)**

```jsx
import { useEffect, useState } from "react";
import axios from "axios";

function MyComponent() {
  const [posts, setPosts] = useState([]);

  useEffect(() => {
    axios.get("https://jsonplaceholder.typicode.com/posts")
      .then(response => setPosts(response.data))
      .catch(error => console.error("에러:", error));
  }, []);

  return (
    <ul>
      {posts.map(post => <li key={post.id}>{post.title}</li>)}
    </ul>
  );
}

```

### 👩‍💻 async/await로 패턴 바꾸기
> useEffect 콜백 자체에는 async를 붙일 수 없음
> 
> 
> (그래서 내부에서 async 함수를 “선언 → 호출”)
> 

```jsx
import { useEffect, useState } from "react";

function MyComponent() {
  const [todo, setTodo] = useState(null);

  useEffect(() => {
    async function fetchTodo() {
      try {
        const res = await fetch("https://jsonplaceholder.typicode.com/todos/1");
        const data = await res.json();
        setTodo(data);
      } catch (err) {
        console.error("에러:", err);
      }
    }
    fetchTodo();
  }, []);

  return (
    <div>
      {todo ? <p>{todo.title}</p> : <p>로딩 중...</p>}
    </div>
  );
}
```

- 중요:
    - useEffect 콜백에는 async 직접 사용 ❌
    - 내부에 async 함수를 만들어서 즉시 호출하는 패턴

### 로딩/에러 상태까지 관리하기

- 사용자 경험(UX)을 위해 “로딩 중/에러” 상태도 처리를 해줘야함

```jsx
import { useEffect, useState } from "react";
import axios from "axios";

function MyComponent() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchData() {
      try {
        setLoading(true);
        setError(null);
        const res = await axios.get("https://jsonplaceholder.typicode.com/posts/1");
        setData(res.data);
      } catch (e) {
        setError(e);
      } finally {
        setLoading(false);
      }
    }
    fetchData();
  }, []);

  if (loading) return <p>로딩 중...</p>;
  if (error) return <p>에러 발생: {error.message}</p>;
  return <div>{data && data.title}</div>;
}
```

- 이 구조를 실전에서 가장 많이 사용!