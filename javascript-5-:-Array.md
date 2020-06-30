# 5. Array (배열)
## Array란?
Array 는 파이썬의 리스트와 비슷 (그러나 미묘하게 다르다!)  
다수의 데이터를 저장하고 처리하기 위해 사용한다.  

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
jsArray[0] = 'a'
jsArray[1] = 'b'
...
jsArray[4] = 'e'

인덱스는 순서대로 [0] [1] [2] ...
* 1, 2, 3 이 아님에 주의!
* 파이썬의 경우 맨 뒤를 pyArray[-1]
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
재할당 가능 여부에 따라 갈린다. 어레
```javascript
let letArray = ['a', 'b', 'c']   //재선언 불가능, 재할당 가능 

let letArray = [1, 2, 3]   //재선언! Error!!
letArray[2] = 'd'   //재할당, 결과: ['a', 'b', 'd']

```
```javascript
const constArray = ['a', 'b', 'c']   //재선언 불가능, 재할당 불가능

const constArray = [1, 2, 3]   //재선언! Error!
constArray[2] = 'd'   //재할당! Error!
```

jsArray.length
jsArray

len(pyArray)
```
fadsfasdfasfd
asdfasdfasdfaf
```


