# 1. Function 인스턴스
## 1.1 Function 인스턴스 기준 
### 1.1.1. 인스턴스 기준
```
function Book(point){
  this.point = point;
}
Book.prototype.getPoint = function(){
  return this.point + 200;
}
var obj = new Book(100);
obj.getPoint();
```
* function 구분
  * 빌트인 Function 오브젝트
  * function 오브젝트: function 키보드로 생성
  * function 인스턴스: new 연산자로 생성
* new 연산자로 생성하는 인스턴스는 일반적으로 prototype에 프로퍼티를 작성
### 1.1.2. 생성자 함수
* new 연산자와 함께 인스턴스를 생성하는 함수=> new Book()에서 Book()이 생성자 함수
* new 연산자 => 인스턴스 생성을 제어, 생성자 함수 호출
* 생성자 함수 => 인스턴스 생성 및 반환, 인스턴스에 초깃값 설정


