# 1. function
## 1.1  function 형태
* 빌트인  function  오브젝트
* function 오브젝트
  * function car(){...}
  * var car = function(){...}
* function 인스턴스
  *  new Car()처럼 인스턴스를 생성하여 Car.prototype에 연결된 메소드를 생성
## 1.2  function 오브젝트 생성
* var car = function(){} 
* 엔진이 function 키워드를 만나면 빌트인 Function 오브젝트인 prototype에 연결된 메소드로 function오브젝트 생성
* 생성한 오브젝트를 car 변수에 할당
* car() 형태로 호출(function 오브젝트이므로 호출할수 있음) 
## 1.3  function 오브젝트 생성 과정
### 1. var car = function(){...} 형태의 키워드를 만나면 
### 2. var car = function(){...} 형태의 키워드를 만나면 