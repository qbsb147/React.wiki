# React Router DOM이란?
- 리액트에서 SPA(Single Page Application) 방식으로 "페이지 이동"을 구현하는 대표적인 라이브러리
- 브라우저의 URL(경로)에 따라 다른 컴포넌트를 보여주고, 새로고침 없이 화면 전환 가능
- 예전에는 `react-router`라고 불렀고, 웹 환경에서는 `react-router-dom`을 주로 사용한다.

## react-router-dom을 사용하는 이유

### 1. SPA(싱글 페이지 애플리케이션)에서 "페이지 전환"을 구현하려고
- React 프로젝트는 실제로는 한 개의 HTML 페이지에서 동작
- URL만 바꿔도 새로고침 없이 화면이 "진짜 페이지처럼" 전환됨
- 기존 웹 방식처럼 매번 서버에서 새 페이지를 받지 않아 더 빠르고, 부드러운 사용자 경험을 제공

### 2. URL에 따라 다른 컴포넌트를 보여주고 싶어서
- `/about`은 About 컴포넌트, `/profile/kim`은 Profile 컴포넌트 등 경로별로 각각 다른 화면을 구성할 수 있음
- 사용자가 익숙한 "뒤로/앞으로 이동"이 정상적으로 동작하게 할 수 있음
- "앱처럼 동작하는 웹사이트"를 만들 수 있음

3. URL 파라미터, 쿼리 스트링 등으로 동적 데이터 처리 가능
- 예) `/profile/:username` 경로로 다양한 유저 프로필을 쉽게 구현
- 상품 상세, 게시글 상세 등 동적 페이지도 효율적으로 관리

## 기본 사용법

라이브러리 설치
```javascript
npm install react-router-dom
```

라우터 구성의 기본 구조
```javascript
import { BrowserRouter, Routes, Route } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />           {/* 메인 페이지 */}
        <Route path="/about" element={<About />} />     {/* about 페이지 */}
        <Route path="/profile/:username" element={<Profile />} /> {/* 파라미터 */}
        <Route path="*" element={<NotFound />} />       {/* 404 */}
      </Routes>
    </BrowserRouter>
  );
}
```

## 주요 컴포넌트
- BrowserRouter
앱 전체를 라우터로 감싸주는 부모 컴포넌트 (필수)
- Routes
여러 개의 Route를 묶어주는 컴포넌트
- Route
특정 경로(path)에 어떤 컴포넌트(element)를 보여줄지 설정
- Link
페이지 이동을 위한 앵커(anchor : 배의 닻을 의미, 이동의 기준점을 만든다는 개념)태그(새로고침 없이 이동)
- useNavigate
자바스크립트 코드에서 페이지 이동(함수로 이동)
- useParams
URL에 포함된 파라미터 값 가져오기

### Link 컴포넌트로 페이지 이동
```javascript
import { Link } from "react-router-dom";

<Link to="/">홈으로</Link>
<Link to="/about">About</Link>
<Link to={`/profile/kim`}>김프로필</Link>
```

useNavigate로 코드에서 이동
```javascript
import { useNavigate } from "react-router-dom";

function MyButton() {
  const navigate = useNavigate();

  return (
    <button onClick={() => navigate("/about")}>About으로 이동</button>
  );
}
```

useParams로 URL 파라미터 사용
```javascript
{/*<Route path="/user/:username/:age" element={<Profile />} />*/}
import { useParams } from "react-router-dom";

function Profile() {
  const { username, age } = useParams();
  return <div>{username}님의 나이는 {age}살입니다.</div>;
}
```

404 NotFound 페이지 처리
```javascript
<Route path="*" element={<NotFound />} />
```
- 등록되지 않은 모든 경로에 매칭

## **정리**

- SPA에서는 `react-router-dom`이 표준
- **URL에 따라 컴포넌트를 분기**할 때 필수
- **서브 페이지, 파라미터, 404 처리**까지 모두 지원
- 실무에서는 **로그인 체크, 관리자/일반 페이지 분리, 중첩 구조** 등에 응용