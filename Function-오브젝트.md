# 1. function
## 1.1  function 형태
* 빌트인  function  오브젝트
* function 오브젝트
  * function car(){...}
  * var car = function(){...}
* function 인스턴스
  *  new Car()처럼 인스턴스를 생성하여 Car.prototype에 연결된 메소드를 생성
## 1.2  function 오브젝트 생성
### 1.2.1  function 오브젝트 생성
* var car = function(){} 
* 엔진이 function 키워드를 만나면 빌트인 Function 오브젝트인 prototype에 연결된 메소드로 function오브젝트 생성
* 생성한 오브젝트를 car 변수에 할당
* car() 형태로 호출(function 오브젝트이므로 호출할수 있음) 
### 1.2.2  function 오브젝트 생성 과정
```
var car = function(){...}
```
1. var car = function(){...} 형태의 키워드를 만나면 오브젝트를 생성하고 저장
2. car는 function 오브젝트의 이름 오브젝트에 {...} 프로퍼티가 없는상태({car: {...}})
3. car 오브젝트에 prototype 오브젝트를 첨부
4. prototype에 constructor 프로퍼티 첨부(prototype.constructor 가 car 오브젝트를 참조)
5. prototype에 __proto__ 오브젝트 첨부
```
car = {
  prototype: {
    constructor: car
    __proto__: {} 
  }
}
```
6. 빌트인 Object.prototype의 메소드로 Object 인스턴스를 생성하여 prototype.__proto__에 첨부
7. car 오브젝트에 __proto__ 오브젝트 첨부(car.__proto__ 구조)
8. 빌트인 Function.prototype 의 메소드로 function 인스턴스를 참조하여 car.__proto__ 에 첨부
9. car 오브젝트 프로퍼티에 초기값 설정(arguments, caller, length, name 프로퍼티)
```
car = {
  arguments: {},
  caller: {},
  length: 0,
  name: "car",
  prototype: {
    constructor: car
    __proto__: {} 
  },
  __proto__: Function.prototype 
}
```
## 1.2.3  function 오브젝트 구조
* function 오브젝트에 prototype이 있으며, constructor, __proto__ 가 연결되어있으며, Object인스턴스 연결
* function 오브젝트에 __proto__가 있으며, Function인스턴스가 연결(array이면array,string이면string)
```
car = {
  arguments: {},
  caller: {},
  length: 0,
  name: "car",
  prototype: {
    constructor: car
    __proto__: {} 
  },
  __proto__: Function.prototype 
}
```
## 1.3  function 실행환경 환경인식, 환경저장, 내부 프로퍼티
### 1.3.1 함수 실행 환경 인식
* 함수가 호출되었을때 함수실행
* 실행환경 설정 시점 =>  function 키워드를 만나 function 오브젝트를 생성할때
* 설정하는것 => 실행영역(함수에 속한 스코프), 파라미터, 함수 코드 등
### 1.3.2  function 실행환경 환경 저장
* function 오브젝트를 생성하고, 바로 실행하지 않으므로 함수가 호출되었을때 사용할수 있도록 저장
* 어디에 저장? => 생성한 function 오브젝트에 저장
* 인식한 환경을 function 오브젝트의 내부 프로퍼티에 설정 => {name: value} 형태로
### 1.3.2  내부 프로퍼티
* 엔진이 내부 처리에 사용하는 프로퍼티, 스펙 표기로 외부에서 사용불가
* 스펙표기 [[]] 형태, 예: [[Scope]] 
## 1.4  내부 프로퍼티 분류
### 1.4.1  내부 프로퍼티 분류
* 공통 프로퍼티, 선택적 프로퍼티
* 공통프로퍼티는 모든 오브젝트에서 공통으로 설정되는 프로퍼티(ex. prototype, Class 등)
* 선택적프로퍼티는 오브젝트에 따라 설정되는 프로퍼티(해당되는 오브젝트에만 설정/ex. PrimitiveValue,Call)
## 1.5 함수정의 및 표현식
### 1.5.1 함수의 정의
* 함수코드가 실행될수 있도록 JS문법에 맞게 함수를 작성
### 1.5.2 함수의 형태
* 함수선언문, 함수표현식, new Function(param, body) 문자열 작성
### 1.5.2 함수 선언문 
* function getCar(name){함수코드}
  * function, 함수이름, 블록{} 작성은 필수
  * 파라미터, 함수코드는 선택
* 엔진이 function 키워드를 만나면 function 오브젝트를 생성하고 함수이름을 function 오브젝트 이름으로 사용
### 1.5.3 함수 표현식
* var getCar = function(name){함수코드}
  * function 오브젝트를 생성하여 변수에 할당, 변수이름이 function 오브젝트의 이름 
## 1.6 엔진해석 방법:해석순서, 함수코드 작성형태, 엔진처리 상태
### 1.6.1 엔진해석 순서
* 자바스크립트 언어는 스크립팅언어, 스크립팅언어는 작성된 코드를 위에서부터 한줄씩해석(환경설정)하고 실행, 하지만 자바스크립트는 다름
* 중간에 있는 코드 먼저 해석될 수도 있음
* 첫번째, 함수 선언문을 순서대로 해석/두번째, 표현식을 순서대로 해석
```
function car(){
  console.log(name);
  console.log(driCar);
  console.log(getName);
  debugger;
  var name = "소나타";
  function getName(){
    return name;
  };
  var driCar = function(){};
  getName();
}
car();
```
1. 마지막 줄에서 car 함수 호출하면 debugger에서 실행이 멈춘다.
2. name, driCar 값은 undefined
3. getName은 function 오브젝트이다 => function getName(){}을 해석했다는것을 의미
4. name, driCar 값은 undefined 이며, 값이 있다는것은 해석했다는것을 의미/해석되지않았다면 값이 표시안됨
### 1.6.2 함수코드 해석 순서
```
function car(){
  debugger;
  var name = "소나타";
  function getName(){
    return name;
  };
  var driCar = function(){};
  getName();
}
car();
```
1. 함수 선언문 해석 => function car(){};
2. 변수 초기화 => var name = undefined, var driCar = undefined
3. 코드 실행 => var name = "소나타";, var driCar = function();, getName();
#### 1.6.2.1 함수 선언문 해석
1. 마지막 줄에서 car() 함수를 호출
2. 엔진 제어가 car 함수의 첫번째 줄로 이동(debugger 실행X) 
3. 함수 안에서 함수 선언문을 찾는다(위에서 아래로 내려가면서 하나씩 검색)
4. function getName(){}이 함수 선언문이므로 function 오브젝트를 생성
5. 더 이상 함수 선언문이 없으므로 다시 첫번쨰 줄로 이동
#### 1.6.2.2 변수 초기화
6. debugger를 실행하지 않음.
7. var name = "소나타";=> name 변수에 undefined를 할당, "소나타"라는 값을 할당하지않음
8. function getName(){}은 초기화했으므로 초기화하지 않음
9. var driCar = function(){}; => driCar 변수에 undefined를 할당, 함수 표현식은 변수를 선언만 함
10. 여기까지가 초기화 단계이고, 다시 첫번째 줄로 이동
#### 1.6.2.3 코드 실행
1. debugger를 실행하며, 코드 멈춤
2. var name = "소나타"; => name 변수에 소나타 할당
3. function getName(){} 는 실행이 아닌 선언문이므로 다음줄로 이동
4. var driCar = function(){}; => function 오브젝트를 생성하여 driCar에 할당/driCar가 function오브젝트에 할당되어서 호출가능
5. getName() 함수를 호출 => 지금까지와 같은순서로 getName()함수의 함수와변수를 초기화하고 코드실행
## 1.7 호이스팅
### 1.7.1 함수 앞에서 호출
* 함수 선언문은 초기화 단계에서 function 오브젝트를 생성하므로 어디에서도 호출가능
* 함수 앞에서 호출가능 => 호이스팅
* 초기화 단계에서 값이 있으면 초기화하지 않음
```
var result = car();
console.log(result);
function car(){
 return "호이스팅";
}
```