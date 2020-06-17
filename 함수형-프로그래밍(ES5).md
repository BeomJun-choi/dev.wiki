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
