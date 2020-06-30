# 5. Array (배열)

## Array란?

Array 는 파이썬의 리스트와 비슷 (그러나 미묘하게 다르다!) 
**다수의 데이터**를 저장하고 처리하기 위해 사용한다.  (심지어 함수도 들어갈 수 있다!)

#### Array 의 선언법

```javascript
let jsArray = ['a', 1, 'storage']   //기본적인 방법

let jsArray = Array('a', 1, 'storage')   //이 방법도 가능하다!
let jsArray = new Array('a', 1, 'storage')


let jsArray = []   //빈 Array를 선언할 수도 있다
let jsArray = Array()
```



## Array 의 인덱스

![](https://s3.amazonaws.com/codecademy-content/courses/learn-javascript-arrays/array+indices.svg)

```javascript
jsArray = [ 'a', 'b', 'c', 'd', 'e' ]
```

​	jsArray[0] = 'a'  
​	jsArray[1] = 'b'  
​	...  
​	jsArray[4] = 'e'  

* 인덱스는 순서대로 [0] [1] [2] ...  
* 첫번째가 [0] 부터 시작한다. 
* **1부터 시작하는 것이 아님에 주의!**

#### 참고. Python과의 차이!

자바스크립트에는 [-1] 인덱스가 존재하지 않는다.

```javascript
//javascript
let jsArray = ['a', 'b', 'c']
console.log(jsArray[-1])  //Error!!
```

```python
# python
pyArray = ['a', 'b', 'c']
print(pyArray[-1])  # 'c' 출력
```



## let 과 const의 차이?

**var**     :  mutable, 재선언 가능,    재할당 가능    
**let**      :  mutable, 재선언 **불가능**, 재할당 가능 
**const** :  mutable, 재선언 **불가능**, 재할당 **불가능**

```javascript
let letArray = ['a', 'b', 'c']  	//재선언 불가능, 재할당 가능 

letArray[2] = 'd'					//mutable, 결과: ['a', 'b', 'd']
let letArray = [1, 2, 3]			//재선언! Error!!
letArray = [1, 2, 3]				//재할당, 결과: [ 1, 2, 3 ]
```

```javascript
const constArray = ['a', 'b', 'c']	//재선언 불가능, 재할당 불가능

constArray[2] = 'd'					//mutable, 결과: ['a', 'b', 'd']
const constArray = [1, 2, 3]   		//재선언! Error!
constArray = [1, 2, 3]				//재할당! Error!
```

​	*mutable 이란 Array 의 element 하나하나를 바꾸는 것은 가능하다는 뜻



.length property

.push

.pop method

.join()

.slice()

.splice()

.shift()

.unshift()

.concat()



jsArray.length
jsArray

len(pyArray)

```
fadsfasdfasfd
asdfasdfasdfaf
```