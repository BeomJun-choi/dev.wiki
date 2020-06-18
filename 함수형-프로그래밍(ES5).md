# 1. 목록(map, filter, each)
## 1.1. map, filter, each
```
var cars = [
	{id:1, name: '소나타', age: 20},
	{id:2, name: '제네시스', age: 10},
	{id:3, name: '산타페', age: 5},
	{id:4, name: '벤츠', age: 2},
]
1.age가 10년 이상 된 차만 뽑으시오
2.age가 10년 이하 된 차만 뽑으시오
3.차량의 10년이상 name만 추출하시오
4.차량의 10년이하 name만 추출하시오
```
### 1.1.1. 함수형 프로그래밍(before)
* age가 10년 이상 된 차만 뽑으시오
```
var list_1 = [];
for(var i = 0; i < cars.length; i++){
    if(cars[i].age >= 10){
        list_1.push(cars[i]);
    }
}
console.log("list=>"+list_1)
```
* age가 10년 이하 된 차만 뽑으시오
```
var list_2 = [];
for(var i = 0; i < cars.length; i++){
    if(cars[i].age <= 10){
        list_2.push(cars[i]);
    }
}
console.log("list=>"+list_2)
```
* 차량의 10년이상 name만 추출하시오
```
var list_2 = [];
for(var i = 0; i < cars.length; i++){
    if(cars[i].age >= 10){
        list_2.push(cars[i].name);
    }
}
console.log("list=>"+list_2)
```
* 차량의 10년이하 name만 추출하시오
```
var list_2 = [];
for(var i = 0; i < cars.length; i++){
    if(cars[i].age <= 10){
        list_2.push(cars[i].name);
    }
}
console.log("list=>"+list_2)
```
> 함수형 프로그래밍을 하지 않으면 이처럼 반복된 코드 발생
***
### 1.1.1. 함수형 프로그래밍 활용
* filter
```
function _filter(list, predi){
    var newList = [];
    for(var i = 0; i < list.length; i++){
        console.log(list[i]);
        if(predi(list[i])){
            newList.push(cars[i]);
        }
    }
    return newList;
}
_filter(cars, function(car){return car.age >= 10})
```
* map
```
function _map(list, mapper){
    var newList = [];
    for(var i =0; i < list.length; i++){
        newList.push(mapper(list[i]));
    }
    return newList;
}
_map(cars, function(car){return car.name})
```
> _map(_filter(cars, function(list){return list.age >= 10}), function(car){return car.name})
* each
```
function _each(list, iter){
    for(var i = 0; i < list.length; i++){
        iter(list[i]);
    }
    return list;
}
```
## 1.2. curry, curryr
* 모든인자를 받을떄까지 함수 실행
```
function _curry(fn){
    return function(a){
        return function(b{
            return fn(a, b);
        }
    }
  }
}
var add = _curry(function(a, b){
 return a + b;
});
add(10);//실행되지않고 안쪽 함수 실행
add(10)(30);
```
* 아래 코드처럼 하면 조금 더 간결하게 코딩
```
function _curry(fn){
    return function(a,b){
        return arguments.length == 2 ? fn(a, b) : function(b){return fn(a, b)};
    }
}
```
> 아직까지 왜 사용하는지 모르겠음(추후 확인필요)
## 1.3. reduce
* 축약함수이고, 매우 중요하며 다양하게 활용가능
```
function _reduce(list, iter, memo){
	if(arguments.length ==2){
	  memo = list[0];
	  list = _rest(list);
	}
	_each(list, function(val){
	    memo = iter(memo, val);
	});
	return memo;
}

var slice = Array.prototype.slice;
function _rest(list, num){
  return slice.call(list, num || 1);
}
_reduce([1,2,3], add, 0);
```