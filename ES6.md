참고 : inpa.tistory.com

# ES6란?

2015년에 발표된 자바스크립트의 6번째 버전이며 공식 명칭은 ECMAScript 2015이다
- 이전까지의 자바스크립트는 일관성이 부족하고 문법이 불편했다.
- ES6는 가장 큰 변화를 가져왔으며 사용성과 생산성을 크게 향상시켰다.
- 이는 현대 자바스크립트의 기반이 되는 버전이다.
- React 코드 대부분이 ES6 문법으로 작성되어있다. React 공식 문서, 예제, 컴포넌트 작성 방식 대부분이 const, let, 화살표 함수, 구조 분해, 스프레드, 클래스, import/export 등 ES6 기반으로 되어 있어서, 이 문법을 모르고 React를 배우면 React를 이해하기 어려워진다.

## 1. `const`, `let` 선언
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

## 1. 화살표 함수
- 문법이 간결해진다.
- this 바인딩 이슈를 해결했다.
- 한 줄 리턴 vs 블록 사용으로 나뉜다.

자바스크립트에서 함수를 만들 때는 function 키워드를 사용하여 정의할 수  있다. 예를 들어 두 수의 합을 구하는 함수는 다음과 같다.

```javascript
function sum(a, b) {
  return a + b;
}
```

ES6부터는 화살표 함수라는 새로운 문법 방식으로 함수를 만들 수 있게 되었다.
화살표 함수는 => 기호를 사용하여 function 키워드를 생략할 수 있게 되었다.

```javascript
function f() {};
const f = () => {};
```

따라서 위의 함수를 간단하게 나타내면 이와 같이 나타낼 수 있다.

```javascript
let sum = (a, b) => {
	return a + b;
}

// 만일 함수가 단순한 리턴문만 있다면 한줄로 더 심플하게 줄일 수 있다
const sum = (a, b) => a + b;
```

### 자바스크립트의 화살표 함수를 표현할 수 있는 여러가지 방식은 다음과 같다.
```javascript
// 매개변수가 없을 경우
() => { ... } 

// 매개변수가 한 개인 경우, 소괄호를 생략할 수 있다.
x => { ... } 

// 매개변수가 여러 개인 경우, 소괄호를 생략할 수 없다.
(x, y) => { ... }
```

함수 몸체 내의 코드가 한 줄이고 단순히 return문 밖에 없다면 중괄호와 return 키워드를 생략할 수 있다.
```
// single line block
x => { return x * x }  

// 함수 몸체가 한줄의 구문이라면 중괄호를 생략할 수 있으며 암묵적으로 return된다. 위 표현과 동일하다.
x => x * x
```

객체 리터럴을 반환한다면 소괄호로 감싸야 한다.
```javascript
() => { return { a: 1 }; }

() => ({ a: 1 })  // 위 표현과 동일하다. 객체 반환시 소괄호를 사용한다.
```

### 고급 조합 표현
```javascript
// 매개변수 기본값
(a = 1, b = 2) => a + b; 

// 나머지 매개변수
(...args) => args; 

// 구조 분해 할당
([a, b] = [1, 2]) => a + b;
```
```javascript
let age = prompt("나이를 알려주세요.", 18);

let welcome = (age < 18) ?
  () => alert('안녕') :
  () => alert("안녕하세요!");

welcome();
```

### 화살표 함수의 특징

일반적인 함수와 다른 몇 가지 고유한 특징을 가진다.

**화살표 함수는 this가 없다.**

화살표 함수는 this가 없기 때문에 화살표 함수에서 this 키워드로 접근하면, 자신이 아닌 외부에서 값을 가져오게 된다.
```javascript
var name = "Global";

let user = {
  name: "Inpa",
  sayHi: function() { // 일반 함수
    console.log(this.name); 
  }
};

user.sayHi(); // Inpa

var name = "Global";

let user = {
  name: "Inpa",
  sayHi: () => { // 화살표 함수
    console.log(this.name); 
  }
};

user.sayHi(); // Global
```

이러한 화살표 함수의 this 특징 때문에 자바스크립트의 콜백 함수에서 유용히 쓰일 수도 있다.
예를 들어 이와같이 그냥 함수를 사용한다면
```javascript
/* 일반 함수로 쓸 경우 */
let group;

group = {
  class: "1반",
  students: ["짱구", "철수", "훈이"],

  showList() {
    group.students.forEach(
      function(student) { 
        // this ==== window
      	console.log(this.class + ': ' + student) 
      } 
    );
  }
};

group.showList();
```

이렇게하면 this는 function를 가리킨다.
근데 function 내에서는 class를 정의하지 않았기 때문에 이는 undefined를 나타낸다.

하지만 이렇게 화살표 함수를 사용한다면
```javascript
/* 화살표 함수로 쓸 경우 */
// 화살표 함수의 this는 상위의 this를 그대로 가져온다.
let group;

group = {
  class: "1반",
  students: ["짱구", "철수", "훈이"],

  showList() {
    group.students.forEach(
      (student) => { 
        // this ==== group
      	console.log(this.class + ': ' + student) 
      } 
    );
  }
};

group.showList();
```

여기서의 class는 출력값으로 1반을 나타낸다.

**화살표 함수엔 arguments가 없다.**

자바스크립트 함수의 arguments는 일반적인 함수가 호출될 때 전달된 인수들을 담고 있는 유사 배열 객체이다.
```javascript
function argsFunc() {
  console.log(arguments);
}

argsFunc(1, 2, 3); // [1, 2, 3]
```

따라서 위 함수는 결과값을 잘 나타내는 것과 달리

```javascript
let argsFunc = () => {
  console.log(arguments);
}

argsFunc(1, 2, 3); // ! Error
```
여기서는 에러가 발생하게 된다.

대신에 나머지 매개변수 문법을 사용하여 인수들을 배열로 받을 수 있다.
```javascript
let argsFunc = (...args) => { // ...나머지 매개변수
  console.log(args);
}

argsFunc(1, 2, 3); // [1, 2, 3]
```

**화살표 함수는 생성자 함수가 없다.**

생성자 함수란 new 연산자와 함께 호출되어 객체를 생성하는 함수를 말한다.

```javascript
function User(name) {
  this.name = name;
}

let user = new User("Alice");
console.log(user.name); // Alice
```

화살표 함수는 this가 없기 때문에 new와 함께 실행할 수 없다. 따라서 화살표 함수는 new와 함께 호출할 수 없다.

```javascript
let User = (name) => {
  this.name = name;
}

let user = new User("Alice"); // TypeError: User is not a constructor
```

위에서 살펴본 바와 같이 화살표 함수는 일반 함수와는 달리 자신만의 this를 가지지 않기 때문에 자바스크립트에서 사용함에 있어서 몇가지 제약이 생긴다.

* 일반 객체의 메소드 사용 X
* prototype 메소드로 사용 X 
* 생성자 함수로 사용 X  
* addEventListener 함수의 콜백함수는 조심해서
* 화살표 함수는 call, apply, bind 메소드를 사용하여 this를 변경할 수 없다

만일 this 참조를 자주 사용해야할 메서드 로직이라면, 일반 객체의 메서드로서 화살표 함수 사용은 피해야 한다. 왜냐하면 this가 없으니까 메소드를 호출한 객체를 가리키지 않고 상위 컨택스트인 전역 객체 window를 가리키게 때문이다.
```javascript
const person = {
  name: 'Lee',
  sayHi: () => console.log(`Hi ${this.name}`)
};

person.sayHi(); // Hi undefined
```

화살표 함수로 정의된 메소드를 prototype 객체로서 할당하는 경우도 위와 같은 동일한 문제가 발생한다.
```javascript
// 모든 객체는 기본적으로 Object객체에 프로토타입 체이닝 되어있다.
const person = { 
  name: 'Lee',
};

Object.prototype.sayHi = () => console.log(`Hi ${this.name}`);

person.sayHi(); // Hi undefined
```

생성자 함수는 prototype 프로퍼티를 가지며 prototype 프로퍼티가 가리키는 프로토타입 객체의 constructor를 사용한다.
```javascript
const Foo = (name) => {
	this.name = name
};

// 화살표 함수는 prototype 프로퍼티가 없다
console.log(Foo.hasOwnProperty('prototype')); // false

const foo = new Foo("FFF"); // TypeError: Foo is not a constructor
```
<img width="359" height="135" alt="image" src="https://github.com/user-attachments/assets/655fe62f-57e7-4187-9dfd-933fcb2ae69d" />
<img width="494" height="133" alt="image" src="https://github.com/user-attachments/assets/d903a28d-14f6-4313-acea-e2eec09579b7" />

화살표 함수를 `addEventListener` 함수의 콜백 함수로 사용할 때도 주의해야 한다.
`addEventListener` 함수는 이벤트가 발생할 때마다 콜백 함수를 호출하는데, 이때 콜백 함수의 this는 이벤트가 발생한 요소를 가리키게 된다.

```javascript
<button>Click me!</button>

<script>
let button = document.querySelector('button');

button.addEventListener('click', function() {
  console.log(this); // <button> 요소
});
</script>
```

하지만 화살표 함수를 콜백 함수로 사용하면, this는 외부 렉시컬 환경의 this를 가리켜서 원하지 않는 결과가 나온다.
```javasctip
<button>Click me!</button>

<script>
let button = document.querySelector('button');

button.addEventListener('click', () => {
  console.log(this); // window 객체
});
</script>
```

따라서 `addEventListener` 함수 내에서 this 키워들르 사용하는 경우에는 화살표 함수 대신 일반적인 함수를 사용하는 것이 올바른데, 하지만 현업에서는 `forEach`와 더불어 `addEventListener` 함수의 콜백 함수를 코드 표현의 간략화를 위해 화살표 함수를 쓰는 사례가 많다.
따라서 이런 경우에는 this 키워드를 사용하지 않고 `addEventListener` 함수의 매개변수인 `event` 객체의 `currentType` 혹은 `target` 프로퍼티를 사용하여 이벤트가 발생한 요소에 접근하는 편이다.

```javascript
<button>Click me!</button>

<script>
let button = document.querySelector('button');

button.addEventListener('click', (event) => {
  console.log(event.target); // <button> 요소
});
</script>
```

보통 자바스크립트에서 this 키워드를 조작하는 대표적인 방법으로 call, apply, bind 함수를 이용한 기법이 있는데, 
이는 화살표 함수에는 통하지 않는다. 간단히 생각하면 된다. 화살표 함수는 this 자체가 없기 때문이다.


```javasctipt
const obj1 = { message: 'Hello from obj1' };
const obj2 = { message: 'Hello from obj2' };

// 일반 함수
function normalFunction() {
  console.log(this.message);
}

// 화살표 함수
const arrowFunction = () => {
  console.log(this.message);
};

// 일반 함수에서 this 변경
normalFunction.call(obj1); // 'Hello from obj1'
normalFunction.call(obj2); // 'Hello from obj2'

// 화살표 함수에서 this 변경 (변경이 되지 않음)
arrowFunction.call(obj1); // undefined
arrowFunction.call(obj2); // undefined
```

**call**
이는 this를 대체합니다.
```javascript
var obj = {
    string: 'zero',
    yell: function() {
        console.log(this.string);
    }
};
var obj2 = {
    string: 'what'
};

obj.yell(); // 'zero';
obj.yell.call(obj2); // 'what'
                     // obj1.yell()을 obj2.yell()로 바꾼 효과라고 보면 된다.
```

this가 가리키는 것이 바뀌어서 string이 zero를 가리키던 것을 what으로 바뀐 것을 확인할 수 있습니다.
이는 마치 상속을 받고 변수를 재정의하는 것과 흡사합니다.

call, apply, bind 메소드들은 함수의 arguements를 조작할 때 사용합니다.
arguments는 함수라면 처음부터 갖고 있는 숨겨진 속성인데, 바로 함수에 들어온 인자를 배열 형식으로 반환합니다.

```javascript
function example() {
  console.log(arguments);
}
example(1, 'string', true); // [1, 'string', true]
```
생긴 건 배열이지만, 배열이 아니라 유사 배열이기 때문에, 배열의 메소드는 쓸 수 없습니다.
이를 실행하면 결과값은 이와 같습니다.
`[Arguments] { '0': 1, '1': 'string', '2': true }`

따라서 arguments에서 바로 배열 함수를 사용하면 에러가 뜨는 것을 확인할 수 있습니다.
```javascript
function example2() {
    console.log(arguments.join()); // Array.prototype.join() 메소드는 사용할 수 없다.
}
example2(1, 'string', true); // Uncaught TypeError: arguments.join is not a function
```
해당 함수의 결과값은 이렇습니다.
`console.log(arguments.join()); // Array.prototype.join() 메소드는 사용할 수 없다.`

이 때 효력을 발휘하는 것이 call이나 apply 입니다.

```javascript
function example3() {
  console.log(Array.prototype.join.call(arguments));
}
example3(1, 'string', true); // '1,string,true'
```
결과값 : `1,string,true`

```javascript
const items = [1, 4];

items.join() // "1,4"
Array.prototype.join.call(items); // "1,4"
[].join.call(items); // "1,4"
```

**apply()**
arguments 객체와 같은, 유사 배열 객체에 배열 메소드를 사용할 때 쓰입니다.
arguments 객체는 배열이 아니기 땜누에 Array 객체의 slice()같은 배열의 메소드르르 사용할 수 없지만 apply() 메소드를 이용하면 가능합니다.

```javasscript
function convertArgsToArray() {
  console.log(arguments);

  // arguments 유사배열 겍체를 this로 사용
  // slice: 배열의 특정 부분에 대한 복사본을 생성한다.
  var arr = Array.prototype.slice.apply(arguments); // arguments.slice
  // var arr = [].slice.apply(arguments);

  console.log(arr);
  return arr;
}

convertArgsToArray(1, 2, 3); // [1,2,3]
```
결과값 : 
```javascript
[Arguments] { '0': 1, '1': 2, '2': 3 }
[ 1, 2, 3 ]
```
Array.prototype.slice.apply(arguments)는,
“Array.prototype.slice() 메소드를 호출하라. 단 this는 arguments 객체로 바인딩하라”는 의미가 됩니다.
결국 Array.prototype.slice() 메소드를 arguments 객체 자신의 메소드인 것처럼 arguments.slice()와 같은 형태로 호출하라는 입니다.

<img width="873" height="318" alt="image" src="https://github.com/user-attachments/assets/39abeace-abd1-4944-a9ed-23fc685090e5" />

**bind**
bind 함수는 함수가 가리키는 this만 바꾸고 호출하지는 않는 겁니다.
정확히 말하면 this를 정의하고 나서 그 함수를 복사해 새로운 함수를 만들어 리턴 하는 겁니다.

```javascript
var obj = {
    string: 'zero',
    yell: function() {
        console.log(this.string);
    }
};
var obj2 = {
    string: 'what'
};

var yell2 = obj.yell.bind(obj2);
yell2(); // 'what'
obj.yell.bind(obj2)(); // 'what'
```

즉 call이나 apply와 비슷하지만 호출은 하지 않지 않고 함수만 반환하는 겁니다.

call(this, 1, 2, 3)은 bind(this)(1, 2, 3)과 같다.
bind는 적용은 안하고 반환한다. 단 bind()()하면 call처럼 사용 가능하다.

## 템플릿 리터럴
문자열과 변수 결합 시 유용하다.
여러 줄 문자열을 처리한다.

```javascript
const name = "jiwon";
console.log(`안녕하세요, ${name}님!`);
```

## 템플릿 리터럴
문자열과 변수 결합 시 유용
여러 줄 문자열 처치
```javascript
const name = "jiwon";
console.log(`안녕하세요, ${name}님!`);
```

표현식 삽입법(Expression interpolation) : $와 중괄호{}를 사용하여 표현식을 표기할 수 있다.

```javascript
let a = 20;
let b = 8;
let c = "자바스크립트";
let str = `저는 ${a+b}살이고 ${c}를 좋아합니다.`;
console.log(str);   //저는 28살이고 자바스크립트를 좋아합니다.
```
태그드 템플릿(Tagged templates)
태그(``)를 사용하여 템플릿 리터럴을 함수로 파싱할 수 있다.
```javascript
let person = 'Lee';
let age = 28;

let tag = function(strings, personExp, ageExp) {   
    console.log(strings); // 첫 인수는 배열이 들어오고
    console.log(personExp); // 나머지 인수는 ${person}값이 들어온다.
    console.log(ageExp); // 나머지 인수는 ${age}값이 들어온다.
};
```
결과값
```cmd
[ 'that ', ' is a ', '' ]
Lee
28
```

```javascript
const ramenList = [
    {
        brand: '농심',
        items: ['신라면','짜파게티','참치마요','둥지냉면']
    },
    {
        brand: '삼양',
        items: ['삼양라면', '불닭볶음면']
    },
    {
        brand: '오뚜기',
        itmes: []
    }
];

console.log(`구매가능한 ${ramenList[0].brand}의 라면 : ${ramenList[0].items}`);
//구매가능한 농심의 라면 : 신라면,짜파게티,참치마요,둥지냉면
console.log(`구매가능한 ${ramenList[1].brand}의 라면 : ${ramenList[1].items}`);
//구매가능한 삼양의 라면 : 삼양라면,불닭볶음면
console.log(`구매가능한 ${ramenList[2].brand}의 라면 : ${ramenList[2].items}`);
//구매가능한 오뚜기의 라면 : undefined
```

let output = tag`that ${person} is a ${age}`;
문자열 자체가 첫번째 인자로 배열로 들어가고
그 다음 순서대로 ${person}와 ${ageExp}가 함수의 2번째, 3번째 인자값으로 들어간다.

**Multi-line strings**
```javascript
console.log("string text line 1\n" + "string text line 2");

//템플릿 리터럴
console.log(`string text line 1
string text line 2`);
```

**중첩 템플릿(Nesting templates)**
특정 조건을 만족ㅎ산느 경우마다 다른 문자열을 변수에 저장하고 싶을 때, 템플릿을 중첩해서 작성하는 것이 가독성이 더 좋을 때가 있다.

```javascript
//ES5
var classes = 'header'
classes += (isLargeScreen() ? 
            '' : item.isCollapsed ? 
            ' icon-expander' : ' icon-collapser');
```
```javascript
//ES6, Not use nesting templates
const classes = `header ${ isLargeScreen() ? '' :
                (item.isCollapesd ? 
                'icon-expander' : 'icon-collapser')}`;
```
```javascript
//ES6, Used nesting templates
const classes = `header ${ isLargeScreen() ? '' :
                `icon-${item.isCollapsed ? 
                'expander' : 'collapser'}` }`;
```

**원래 문자열(Raw strings)**
Raw string은 이스케이프 문자를 해석하지 않은 일반 문자열
String.raw 태그함수를 사용하면 템플릿 문자열을 입력한 대로 출력할 수 있다.

```javascript
let s = String.raw`xy\n${1+1}z`;
console.log(s);     //xy\n2z
```

```javascript
let tag2 = function(strings) {
    console.log(strings);
    return strings.raw[0];
}

let str2 = tag2`Hello\nWorld.`;
console.log(str2);       //Hello\nWorld.
```
결과값
```cmd
[ 'Hello\nWorld.' ]
Hello\nWorld.
```

## 객체 구조 분해 할당

- props/state에서 값 추출 시 자주 사용한다.

```javascript
const user = { name: "jiwon", age: 30 };
const { name, age } = user;
console.log(name)
console.log(age)
```

## 배열 구조 분해
```javascript
const arr = [1, 2];
const [a, b] = arr;
```

## 스프레드 연산자
- 배열/객체 복사, 병합, 나머지 파라미터
- 불변성 유지에 중요

```javascript
const nums = [1, 2];
const newNums = [...nums, 3];

const obj = { a: 1, b : 5 };
const newObj = { ...obj, b: 2 };
```
결과값
```cmd
[ 1, 2, 3 ]
{ a: 1, b: 2 }
```

## 기본 매개변수(Default Parameters)
함수 호출 시 인자 미지정 대응

```javascript
function greet(name = "Guest") {
  console.log(`Hello, ${name}`);
}
```

## 클래스
- 리액트 클래스형 컴포넌트 기반
- 생성자, 메서드, 상속
```javascript
class Person {
  constructor(name) {
    this.name = name;
  }
  sayHi() {
    console.log(`Hi, I'm ${this.name}`);
  }
}
```

## 모듈
- `export`와 `import` 문법
- 컴포넌트 분리 시 필수

```javascript
// math.js
export const add = (a, b) => a + b;

// app.js
import { add } from './math.js';
```
## Promise
- 비동기 처리 기본기
- `useEffect`에서 fetch 처리 시 유용
```javascript
const fetchData = async () => {
  const res = await fetch("url");
  const data = await res.json();
};
```
Promise 객체를 이용해 리팩토링하면
비동기 작업의 개수가 많아져도 들여쓰기 코드의 깊이가 깊어지지 않게 된다. 
아직 프로미스 문법에 대해 잘 모르지만 .then()을 통해 
이들을 열거하여 비동기 처리 결과를 깔끔하게 표현했음을 볼 수 있다. 

```javascript
function increaseAndPrint(n, callback) {
  setTimeout(() => {
    const increased = n + 1;
    console.log(increased);
    if (callback) {
      callback(increased); // 콜백함수 호출
    }
  }, 1000);
}

increaseAndPrint(0, n => {
  increaseAndPrint(n, n => {
    increaseAndPrint(n, n => {
      increaseAndPrint(n, n => {
        increaseAndPrint(n, n => {
          console.log('끝!');
        });
      });
    });
  });
});
```
이 코드를 다음과 같이 바꿀 수 있다.

```javascript
function increaseAndPrint(n) {
  return new Promise((resolve, reject)=>{
    setTimeout(() => {
      const increased = n + 1;
      console.log(increased);
      resolve(increased);
    }, 1000)
  })
}

increaseAndPrint(0)
  .then((n) => increaseAndPrint(n))
  .then((n) => increaseAndPrint(n))
  .then((n) => increaseAndPrint(n))
  .then((n) => increaseAndPrint(n)); // 체이닝 기법
```

**프로미스 객체 생성**

Promise 객체를 생성하려면 new 키워드와 Promise 생성자 함수를 사용하면 된다. 이때 Promise 생성자 안에 두개의 매개변수를 가진 콜백 함수를 넣게 되는데, 첫 번째 인수는 작업이 성공했을 때 성공(resolve)임을 알려주는 객체이며, 두 번째 인수는 작업이 실패했을 때 실패(reject)임을 알려주는 오류 객체이다.

```javascript
const myPromise = new Promise((resolve, reject) => {
	// 비동기 작업 수행
    const data = fetch('서버로부터 요청할 URL');
    
    if(data)
    	resolve(data); // 만일 요청이 성공하여 데이터가 있다면
    else
    	reject("Error"); // 만일 요청이 실패하여 데이터가 없다면
})
```

이렇게 만들어진 Promise 객체는 비동기 작업이 완료된 이후에 다음 작업을 연결시켜 진행할 수 있다. 작업 결과 따라 .then() 과 .catch() 메서드 체이닝을 통해 성공과 실패에 대한 후속 처리를 진행할 수 있다.

만일 처리가 성공하여 프로미스 객체 내부에서 resolve(data) 를 호출하게 되면, 바로 .then() 으로 이어져 then 메서드의 콜백 함수에서 성공에 대한 추가 처리를 진행한다. 이때 호출한 resolve() 함수의 매개변수의 값이 then 메서드의 콜백 함수 인자로 들어가 then 메서드 내부에서 프로미스 객체 내부에서 다룬 값을 사용할 수 있게 된다.

반대로 처리가 실패하여 프로미스 객체 내부에서 reject("Error") 를 호출하게 되면, 바로 .catch() 로 이어져 catch 메서드의 콜백 함수에서 성공에 대한 추가 처리를 진행한다. 

```javascript
myPromise
    .then((value) => { // 성공적으로 수행했을 때 실행될 코드
    	console.log("Data: ", value); // 위에서 return resolve(data)의 data값이 출력된다
    })
    .catch((error) => { // 실패했을 때 실행될 코드
     	console.error(error); // 위에서 return reject("Error")의 "Error"가 출력된다
    })
    .finally(() => { // 성공하든 실패하든 무조건 실행될 코드
    	
    })
```

**프로미스 함수 등록**
보통은 다음과 같이 별도로 함수로 감싸서 사용하는 것이 일반적이다.

```javascript
// 프로미스 객체를 반환하는 함수 생성
function myPromise() {
  return new Promise((resolve, reject) => {
    if (/* 성공 조건 */) {
      resolve(/* 결과 값 */);
    } else {
      reject(/* 에러 값 */);
    }
  });
}

// 프로미스 객체를 반환하는 함수 사용
myPromise()
    .then((result) => {
      // 성공 시 실행할 콜백 함수
    })
    .catch((error) => {
      // 실패 시 실행할 콜백 함수
    });
```
함수를 만들고 그 함수를 호출하면 프로미스 생성자를 return 함으로서, 곧바로 생성된 프로미스 객체를 함수 반환값으로 얻어 사용하는 기법이다. 이렇게 프로미스 객체를 함수로 만드는 이유는 다음 3가지 정도가 있다.
- 재사용성 : 프로미스 객체를 함수로 만들면 필요할 때마다 호출하여 사용함으로써, 반복되는 비동기 작업을 효율적으로 처리할 수 있다.
- 가독성 : 프로미스 객체를 함수로 만들면 코드의 구조가 명확져, 비동기 작업의 정의와 사용을 분리하여 코드의 가독성을 높일 수 있다.
- 확장성 : 프로미스 객체를 함수로 만들면 인자를 전달하여 동적으로 비동기 작업을 수행할 수 있다. 또한 여러 개의 프로미스 객체를 반환하는 함수들을 연결하여 복잡한 비동기 로직을 구현할 수 있다.

프로미스 3가지 상태
- Pending(대기) : 처리가 완료되지 않은 상태 (처리 진행중)
- Fulfilled(이행) : 성공적으로 처리가 완료된 상태
- Rejected(거부) : 처리가 실패로 끝난 상태

Pending
<img width="431" height="192" alt="image" src="https://github.com/user-attachments/assets/a074ca1e-314f-4471-88c4-4a1e40024677" />

Fulfilled 
<img width="343" height="114" alt="image" src="https://github.com/user-attachments/assets/c078bb7f-293a-4180-86cb-0d5155ca2240" />

Rejected 
<img width="435" height="215" alt="image" src="https://github.com/user-attachments/assets/1a6c5a57-ee5f-42b7-98fa-be154d87db5c" />

### 프로미스 핸들러
프로미스가 생성되면, 그 작업은 이미 진행 중이고 언젠가는 성공하거나 실패할 것이다. 그 성공/실패 결과를 .then / .catch / .finally 핸들러를 통해 받아 다음 후속 작업을 수행할 수 있다. 프로미스 핸들러는 프로미스의 상태에 따라 실행되는 콜백 함수이다

- .then() : 프로미스가 이행(fulfilled)되었을 때 실행할 콜백 함수를 등록하고, 새로운 프로미스를 반환
- .catch() : 프로미스가 거부(rejected)되었을 때 실행할 콜백 함수를 등록하고, 새로운 프로미스를 반환
- .finally() : 프로미스가 이행되거나 거부될 때 상관없이 실행할 콜백 함수를 등록하고, 새로운 프로미스를 반환

### 프로미스 체이닝
프로미스 체이닝이란 프로미스 핸들러를 연달아 연결하는 것을 말한다.
여러 개의 비동기 작업을 순차적으로 수행할 수 있다는 특징이 있다.

```javascritp
function doSomething() {
  return new Promise((resolve, reject) => {
      resolve(100)
  });
}
```
이렇게 doSomething 함수를 생성하고 
```javascript
doSomething()
    .then((value1) => {
        const data1 = value1 + 50;
        return data1
    })
    .then((value2) => {
        const data2 = value2 + 50;
        return data2
    })
    .then((value3) => {
        const data3 = value3 + 50;
        return data3
    })
    .then((value4) => {
        console.log(value4); // 250 출력
    })
```

then을 통해 연달아 연결할 수 있다.

### Promise.resolve()

프로미스의 resolve() 메서드는, 프로미스를 생성자로 만들고 그 안의 콜백 함수의 매개변수를 통해 호출하여 사용해왔다.

```javascript
// 프로미스 생성자를 사용하여 프로미스 객체를 반환하는 함수
function getPromiseNumber() {
  return new Promise((resolve, reject) => {
      const num = Math.floor(Math.random() * 10); // 0 ~ 9 사이의 정수
      resolve(num); // 프로미스 이행
  });
}
```

이러한 과정을 `Promise.resolve()` 정적 메서드로 한 번에 호출할 수 있도록 편의 기능을 제공해 주는 것이다.
이걸 통해 프로미스 객체와 전혀 연관 없는 함수 내에서 필요에 따라 프로미스 객체를 반환하여 핸들러를 이용할 수 있도록 응용이 가능하다.

```javascript
// 프로미스 객체와 전혀 연관없는 함수
function getRandomNumber() {
  const num = Math.floor(Math.random() * 10); // 0 ~ 9 사이의 정수
  return num;
}

// Promise.resolve() 를 사용하여 프로미스 객체를 반환하는 함수
function getPromiseNumber() {
  const num = getRandomNumber(); // 일반 값
  return Promise.resolve(num); // 프로미스 객체
}

// 핸들러를 이용하여 프로미스 객체의 값을 처리하는 함수
getPromiseNumber()
    .then((value) => {
      console.log(`랜덤 숫자: ${value}`);
    })
    .catch((error) => {
      console.error(error);
    });
```

### Promise.reject()
마찬가지로 주어진 사유로 거부하는 Promise 객체를 반환한다.
```javascript
// 주어진 사유로 거부되는 프로미스 생성
const p = Promise.reject(new Error('error'));

// 거부 사유를 출력
p.catch(error => console.error(error)); // Error: error
```

### Promise.all()
배열, Map, Set에 포함된 여러 개의 프로미스 요소들을 한꺼번에 비동기 작업을 처리해야 할때 유용한 프로미스 정적메소드이다.
모든 프로미스 비동기 처리가 이행(fulfilled) 될 때까지 기다려서, 모든 프로미스가 완성되면 그때 then 핸들러가 실행하는 형태이다.

```javascript
// 1. 서버 요청 API 프로미스 객체 생성 (fetch)
const api_1 = fetch("https://jsonplaceholder.typicode.com/users");
const api_2 = fetch("https://jsonplaceholder.typicode.com/users");
const api_3 = fetch("https://jsonplaceholder.typicode.com/users");

// 2. 프로미스 객체들을 묶어 배열로 구성
const promises = [api_1, api_2, api_3];

// 3. Promise.all() 메서드 인자로 프로미스 배열을 넣어, 모든 프로미스가 이행될 때까지 기다리고, 결과값을 출력
Promise.all(promises)
    .then((results) => {
      // results는 이행된 프로미스들의 값들을 담은 배열.
      // results의 순서는 promises의 순서와 일치.
      console.log(results); // [users1, users2, users3]
    })
    .catch((error) => {
      // 어느 하나라도 프로미스가 거부되면 오류를 출력
      console.error(error);
    });
```

### Promise.allSettled()
`Promise.all()` 메서드의 업그레이드 버전으로 모든 주어진 프로미스가 처리되면 모든 프로미스 각각의 상태와 값 (또는 거부 사유)을 모아놓은 배열을 반환한다.
```javascript
// 1초 후에 1을 반환하는 프로미스
const p1 = new Promise(resolve => setTimeout(() => resolve(1), 1000));

// 2초 후에 에러를 발생시키는 프로미스
const p2 = new Promise((resolve, reject) => setTimeout(() => reject(new Error('error')), 2000));

// 3초 후에 3을 반환하는 프로미스
const p3 = new Promise(resolve => setTimeout(() => resolve(3), 3000));

// 세 개의 프로미스의 상태와 값 또는 사유를 출력
Promise.allSettled([p1, p2, p3])
	.then(result => console.log(result));
```

<img width="638" height="213" alt="image" src="https://github.com/user-attachments/assets/781df0c7-507a-4625-8ce6-098fe80d31ec" />

### Promise.any()
`Promise.all()` 메서드의 반대 버전으로 주어진 모든 프로미스 중 하나라도 완료되면 바로 반환하는 정적 메서드이다.

```javascript
const promise1 = new Promise((resolve, reject) => {
  setTimeout(() => {
    reject("promise1 failed");
  }, 3000);
});

const promise2 = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("promise2 succeeded");
  }, 2000);
});

const promise3 = new Promise((resolve, reject) => {
  setTimeout(() => {
    reject("promise3 failed");
  }, 1000);
});

// promise1, promise2, promise3은 각각 3초, 2초, 1초 후에 거부되거나 이행
Promise.any([promise1, promise2, promise3])
  .then((value) => {
    console.log(value); // "promise2 succeeded" 
  })
  .catch((error) => {
    console.error(error);
  });
```

오로지 처음 이행된(fulfilled)된 프로미스만을 취급하기 때문에 나머지 promise1와 promise3의 거부는 무시하게 된다.

### Promise.race()
`Promise.any()`는 가장 먼저 fulfilled(이행) 상태가 된 프로미스만은 반환하거나 전부 실패 상태가 된 프로미스를 반환한다.
반면 `Promise.race()는 fulfilled, rejected 여부 상관없이 무조건 처리가 끝난 프로미스 결과값을 반환한다.

### 프로미스 지옥
프로미스는 콜백지옥을 극복하기 위해 나왔지만 `then()` 메서드가 지나치게 체인되어 반복되면 이 또한 프로미스 지옥이 된다.
이를 극복하기 위해 나온 자바스크립트 신세대 문법이 바로 `async/await` 키워드이다.
이는 ES8에서 도입된 비동기 처리를 위한 문법으로 프로미스의 then과 catch 메서드를 사용하지 않고 비동기 작업을 수행할 수 있다.

```javascript
fetch("https://api.github.com/users")
  .then((response) => {
    if (response.ok) {
      return response.json();
    } else {
      throw new Error("Network Error");
    }
  })
  .then((users) => {
    return users.map((user) => user.login);
  })
  .then((logins) => {
    return logins.join(", ");
  })
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.error(error);
  });
```
이런 then 지옥을 await를 사용하면
```javascript
try {
    const response = await fetch("");
    
    if (response.ok) {
      const users = await response.json();
      const logins = users.map((user) => user.login);
      const result = logins.join(", ");
      console.log(result);
    } else {
      throw new Error("Network Error");
    }
    
} catch (error) {
	console.error(error);
}
```
이렇게 줄일 수가 있다.

## async/await
### async
await를 사용하기 위한 선언문이다. function 앞에 async를 붙여줘서 함수 내에서 await 키워드를 사용할 수 있게 된다.
따라서 await를 쓰기 위해서는 반드시 async function이 정의되어 있어야한다.

```javascript
// 함수 선언식
async function func1() {
    const res = await fetch(url); // 요청을 기다림
    const data = await res.json(); // 응답을 JSON으로 파싱
}
func1();

// 함수 표현식
const func2 = async () => {
    const res = await fetch(url); // 요청을 기다림
    const data = await res.json(); // 응답을 JSON으로 파싱
}
func2();
```

async 키워드를 붙인 function에서 값을 리턴하면 Promise가 반환되는 것을 확인할 수 있다.

```javascript
async function func1() {
  return 1;
}

const data = func1();
console.log(data); // 프로미스 객체가 반환된다
```
<img width="507" height="242" alt="image" src="https://github.com/user-attachments/assets/e2303d70-9ed7-4952-84cf-7816c6961e5b" />

따라서 async 함수의 리턴값은 프로미스 객체이기 때문에 async 함수 자체에 then 핸들러를 붙일 수 있다.
```javascript
async function func1() {
  return 1;
}

func1()
	.then(data => console.log(data));
```

### await
`promise.then()` 보다 좀 더 세련되게 비동기 처리의 결과값을 얻을 수 있도록 해주는 문법이다.
예를들어 서버의 리소스를 요청하는 `fetch()` 비동기 함수를 then 핸들러 방식을 사용하지 않고 결과값을 변수에 받도록 코드를 정의할 수 있다.

```javascript
// await 방식
async function func() {
    const res = await fetch(url); // 요청을 기다림
    const data = await res.json(); // 응답을 JSON으로 파싱
    // data 처리
    console.log(data);
}
func();
```

***에러 처리***

`Promise.then()` 방식의 에러 처리는 `catch()` 핸들러를 중간 중간에 명시함으로서 에러를 명시해야했던 것과 달리 try/catch 문에 묶어서 처리하는 것이 가능해진다.

기존 코드
```javascript
// then 핸들러 방식
function fetchResource(url) {
  fetch(url)
    .then(res => res.json()) // 응답을 JSON으로 파싱
    .then(data => {
      // data 처리
      console.log(data);
    })
    .catch(err => {
      // 에러 처리
      console.error(err);
    });
}
```
await 코드
```javascript
// async/await 방식
async function func() {

    try {
        const res = await fetch(url); // 요청을 기다림
        const data = await res.json(); // 응답을 JSON으로 파싱
        // data 처리
        console.log(data);
    } catch (err) {
        // 에러 처리
        console.error(err);
    }

}
func();
```

비동기 연산을 연이어 2개를 실행하면 (예를 들어) 1초 작업이 2초가 소모되게 된다.
하지만 둘이 순서대로 실행할 필요가 없는 연산이라면 비동기 처리 요청과 값을 await하는 로직을 분리시켜 각자가 동시에 실행시켜 await 시간을 줄이는 게 효율적이다.
```javascript
async function getFruites() {
  let a = await getApple(); // getApple() 비동기 처리를 요청하고, 요청이 처리될때 까지 기다림 (1초 소요)
  let b = await getBanana(); // getBanana() 비동기 처리를 요청하고, 요청이 처리될때 까지 기다림 (1초 소요)
  console.log(`${a} and ${b}`); // 총 2초 소요
}
```
```javascript
async function getFruites(){

  let getApplePromise = getApple(); // async함수를 미리 논블록킹으로 실행한다. 
  let getBananaPromise = getBanana(); // async함수를 미리 논블록킹으로 실행한다. 
  
  // 이렇게 하면 각각 백단에서 독립적으로 거의 동시에 실행되게 된다.
  console.log(getApplePromise)
  console.log(getBananaPromise)
  
  let a = await getApplePromise; // 위에서 받은 프로미스객체 결과 변수를 await을 통해 꺼낸다.
  let b = await getBananaPromise; // 위에서 받은 프로미스객체 결과 변수를 await을 통해 꺼낸다.
  
  console.log(`${a} and ${b}`); // 본래라면 1초+1초 를 기다려야 하는데, 위에서 1초기다리는 함수를 바로 연속으로 비동기로 불려왔기 때문에, 대충 1.01초만 기다리면 처리된다.
})
```

### top-level await

`Top-level은 어떤 코드가 함수, 클래스, 블록({}) 안이 아닌 파일 바로 최상단에 있는 상태를 뜻한다.`

기존에는 await 키워드를 사용하기 위해선 무조건 async function를 정의하고 async 함수를 호출하는 식으로 사용해와야 했다. 그래서 굳이 함수로 감싸지 않아도 될 코드를 어거지로 함수로 감싸 IIFE로 호출하는 식으로 사용해왔다.

```javascript
(async function func1() {
    const res = await fetch(url); // 요청을 기다림
    const data = await res.json(); // 응답을 JSON으로 파싱
    console.log(data);
})();
```
이러한 한계점 때문에 추가된 Top-level await 란 async 함수나 모듈 외부에서도 await 키워드를 사용할 수 있게 해주는 편의 기능이다. 이 기능은 ES2022에 추가되었으며, 현재 대부분의 최신 브라우저와 Node.js에서 지원된다.
```javascript
// Top Level에선 async funciton 정의없이 곧바로 await 키워드 사용이 가능하다
const res = await fetch(url); // 요청을 기다림
const data = await res.json(); // 응답을 JSON으로 파싱
console.log(data);
```