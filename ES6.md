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