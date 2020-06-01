# 1. Function 인스턴스
## 1.1 Function 인스턴스 기준 및 생성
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


