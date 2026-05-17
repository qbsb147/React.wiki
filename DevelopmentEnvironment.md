## Node.js
- 자바스크립트 런타임 환경으로, 서버 사이드에서도 자바스크립트를 실행할 수 있게 해줍니다.
- npm을 통해 다양한 라이브러리와 패키지를 설치하고 관리할 수 있습니다.

## NPM
Node.js의 기본 패키지 관리자로, 리액트 프로젝트에서 외부 라이브러리나 모듈을 관리하는 데 사용됩니다.
### 주요기능
- **라이브러리 설치**: `npm install <패키지명>` 명령어를 사용해 패키지를 설치합니다.
- **스크립트 실행**: `npm run <스크립트명>`으로 프로젝트 빌드, 테스트 등을 실행합니다.
- **의존성 관리**: 프로젝트에서 사용하는 라이브러리의 버전을 관리합니다.

## Vite
- 빠르고 효율적인 프론트엔드 빌드 도구로, 리액트 애플리케이션의 개발 서버와 빌드 프로세스를 최적화하는 데 도움을 줍니다.
- Vite는 핫 모듈 교체(HMR)와 빠른 빌드 시간으로 유명합니다.

### 주요기능
- **빠른 개발 서버**: 페이지를 새로 고침하지 않고 실시간으로 코드 변경을 반영합니다.
- **최적화된 빌드**: 빌드 속도가 빠르며, 코드 스플리팅 및 트리 쉐이킹을 통해 최적화된 결과물을 제공합니다.
- **플러그인 시스템**: 리액트, Vue, Preact와 같은 다양한 프레임워크를 지원하는 플러그인 시스템을 제공합니다.

**코드 스플리팅**
- 성능을 개선하기 위한 기법 중 하나
- 전체 애플리케이션을 작은 청크로 나누어 필요할 때마다 로드할 수 있도록 하는 방식
- 애플리케이션의 초기 로딩 시간을 크게 줄일 수 있다.

ES6의 `export`와 `import`를 사용해 모듈화가 가능해지면서 `모듈 스코프`로 특정 파일만 불러올 수 있다.
코드를 나누어 번들링(하나로 묶음)하고 런타임시 필요한 모듈을 불러오게 하는 것을 코드 스플리팅이라고 한다.

**트리 쉐이킹**
- 사용하지 않는 코드를 제거하는 방식을 말한다.
- 나무를 흔들면 죽은 잎사귀들일 떨어지는 모습에 착안해 Tree-shaking이라고 명명하였다고 한다.
- JavaScript 파일을 단일 파일로 번들링할 때, 죽은 코드를 자도응로 제거합니다. 이는 프로덕션에 바로 사용할 수 있는 코드를 준비하는데 중요한 작업으로, 깔끔한 구조와 최소한의 파일 크기로 코드를 최적화하는데 도움이 됩니다.

`npm install`를 하면 다음과 같은 패키지 목록이 설치가 됩니다.
```text
├── node_modules
├── .gitignore
├── README.md
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── public
│   └── vite.svg
├── src
│   ├── App.css
│   ├── App.js
│   ├── assets
│   ├── index.css
│   └── main.js
└── vite.config.ts
```

```cmd
npm run dev
//vscode에서 터미널켜고 실행시 파워쉘 정책확인필요
//파워쉘을 관리자 권한으로 실행 후 아래코드 입력
//Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
// -> RemoteSigned: 로컬에서 생성된 스크립트는 실행할 수 있지만, 원격에서 다운로드된 스크립트는 서명이 필요합니다.
```

## 리액트 프로젝트 구조 살펴보기

- node_modules
현재 프로젝트에 포함된 라이브러리들이 설치되어 있는 폴더로 `npm install`을 통해 프로젝트 의존성 라이브러리들이 이 폴더에 설치됩니다. 보통 깃과 같은 저장소에 올릴 때는 이 폴더를 함께 올리지 않습니다.

- public
index.html과 같은 정적 파일이 포함되는 곳으로 컴파일이 필요 없는 파일들이 위치하는 폴더입니다.

- .gitignore
Git 버전 관리에서 무시할 파일이나 폴더를 지정하는 파일입니다.

- package.json
프로젝트에 관련된 기본적인 내용(프로젝트 이름, 버전 등)과 라이브러리들의 목록이 포함되어 있습니다.
라이브러리가 설치된 node_modules 대신에 이 package.json을 깃에 포함하여 올리게 되며 후에 누군가가 프로젝트를 클론할 때 이 package.json에 적혀있는 파이브러리의 목록을 기준으로 npm에서 설치하게 됩니다.

- package-lock.json
package.json에 정의된 의존성들의 정확한 버전을 기록하는 파일입니다. npm install을 실행할 때 이 파일을 참조하여 동일한 버전의 패키지가 설치되도록 보장합니다.

- README.md
프로젝트에 대한 설명, 사용법, 설치 방법 등을 기술하는 파일입니다.
해당 저장소에 진입하면 가장 먼저 띄워집니다.

- eslint.config.js
ESLint 설정 파일로, 코드 스타일, 품질 검사를 자동화하는 도구인 ESLint의 설정이 들어 있습니다. 이를 통해 코드 작성 시 일관된 스타일을 유지하고 에러를 미리 발견할 수 있습니다.

- vite.config.js
Vite의 설정 파일로, Vite 빌드 도구에 대한 설정을 포함합니다. 이 파일에서 빌드 최적화, 플러그인 설정, 개발 서버 옵션 등 Vite의 동작을 커스터마이즈할 수 있습니다.

- index.html
HTML 템플릿 파일로, 프로젝트의 시작 페이지입니다. React 앱에서는 보통 이 파일 안에 루트 DOM Element(div#root)가 있어, React가 이곳에 렌더링됩니다.

- src
소스 코드 폴더로, 실제 React 컴포넌트와 스타일, 로직 등이 들어갑니다.
  - App.css: 앱의 스타일을 정의하는 CSS파일입니다.
  - App.js: 기본 React 컴포넌트 파일입니다. 이 파일 안에서 주로 화면을 구성하는 컴포넌트를 정의하고 렌더링합니다.
  - assets: 이미지나 아이콘, 폰드 등 애플리케이션에서 사용할 리소스들이 들어가는 폴더입니다.
  - index.css : 전역 스탕리이 들어잉ㅆ는 파일입니다. 모든 컴포넌트에서 공통으로 적용되는 스타일입니다.
  - main.js: React 애플리케이션의 엔트리 포인트(React 실행 시작 파일)입니다. 여기서 ReactDOM을 사용해 App.js 컴포넌트를 루트 엘리먼트에 렌더링합니다.

## src 내부 추가될 수 있는 폴더구조 작성

- components
재사용 가능한 컴포넌트들이 위치하는 폴더입니다.
컴포넌트는 매우 많아질 수 있기 때문에 이 폴더 내부에서 하위폴더로 추가로 분류하는 경우가 많습니다.
- hooks(= hoc)
커스텀 훅이 위치하는 폴더입니다.
- pages
react router 등을 이용하여 라우팅을 적용할 때 페이지 컴포넌트를 이 폴더에 위치시킵니다.
- constants
공통적으로 사용되는 상수들을 정의한 파일들이 위치하는 폴더입니다.
- config
config 파일이 많지 않은 경우 보통 최상위 위치시켜놓지만 여러개의 config 파일이 있을 경우 폴더로 분리하기도 합니다.
- style
css 파일들이 포함되는 폴더입니다.
- services (= api)
보통 api 관련 로직의 모듈 파일이 위치하며 auth와 같이 인증과 관련된 파일이 포함되기도 합니다.
- utils
정규표현식 패턴이나 공통함수 등 공통으로 사용하는 유틸 파일들이 위치하는 폴더이빈다.
- contexts
contextAPI를 사용할 때 관련 파일들이 위치하는 곳으로 상태관리를 위해 contextAPI 대신 redux를 사용할 경우 폴더 이름을 `store`로 사용하기도 합니다.

**context API**
- React version 16부터 사용 가능한 리액트의 내장 API이다
- 앱에서 컴포넌트에게 props를 사용하지 않고 필요한 데이터(state)를 쉽게 공유할 수 있게 해준다.
따라서 앱의 모든 컴포넌트에서 사용할 수 있는 데이터(state)를 전달할 때 유용하다.

### Props가 아닌 Context API를 이용해야하는 상황
- 리액트에서는 부모 컴포넌트에서 자식 컴포넌트에게 props를 통해 데이터를 전달한다. 하지만 중간에 여러 컴포넌트를 거쳐야 하거나 앱의 여러 컴포넌트에서 동일한 데이터를 필요로 하는 경우에는 props로만 해결하기에는 불편하다. 계속 props로 넘겨줘야 하는 prop drilling을 해야만 하기 때문이다. (cf. Props drilling: 중첩된 여러 계층의 컴포넌트들에게 props를 전달해 주는 것)
- Context API를 사용하면 그런 부분을 해결할 수 있다. 간혹 데이터(state)가 필요한 컴포넌트와 부모 컴포넌트 사이에 낀 중간 컴포넌트가 존재할 때가 있는데, Context API를 이용하여 이러한 중간 컴포넌트를 건너뛰고 바로 대상 컴포넌트로 데이터를 전달할 수 있다. 즉, 깊이 여부와 무관하게 데이터가 필요한 컴포넌트에서만 불러다가 사용할 수 있는 것이다.
- Context API를 통해 전달하는 데이터의 종류
  - 테마 데이터 (다크 모드, 라이트 모드)
  - 사용자 데이터 (현재 인증된 사용자)
  - 언어 혹은 지역 데이터
- Context API는 자주 업데이트할 필요가 없는 데이터에 사용한다.
  - Context API에서 State값을 변경하면, Provider로 감싼 모든 자식 컴포넌트들이 리렌더링되므로 전역 상태 관리를 위한 도구가 아닌, 데이터를 쉽게 전달하고 공유하기 위한 목적으로 사용하는 것이 적합하다
  - 따라서 Context는 리액트에서 컴포넌트를 위한 전역 변수의 개념으로 생각하면 된다.

Context API 사용 방법
1. createContext 메서드를 사용하여 context 생성한다.
2. 생성한 context를 대상 컴포넌트에 값을 내려주기 위해서 Provider로 대상 컴포넌트를 감싼다.
3. Provider의 프로퍼티인 value에 전달할 데이터를 넣는다.
4. Provider의 value에 담은 데이터를 전달 할 때는, 2가지 방식으로 전달이 가능하다. Consumer 컴포넌트 또는 useContext라는 훅을 이용하는 법이다.

```javascript
import { createContext } from ‘react’;

export const themeContext = createContext(전달할 데이터의 초기값);
export default function App() {
  return (
    <themeContext.Provider value={전달할 데이터}>
      <Theme />
    </themeContext.Provider>
  )
}

function Theme() {
  return (
    <themeContext.Consumer>
      {value => <div>{value}</div>}
    </themeContext.Consumer>
  )	
}
```

```javascript
import { createContext, useContext } from ‘react’;

export const themeContext = createContext(전달할 데이터의 초기값);
export default function App() {
  return (
    <themeContext.Provider value={전달 데이터}>
      <Theme />
    </themeContext.Provider>
  )
}

function Theme() {
  const theme = useContext(themeContext);
  return <div>{theme}</div> // Provider에서 value로 전달한 데이터 출력
}
```

