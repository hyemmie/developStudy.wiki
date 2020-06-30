Loop
==================

- 무언가를 여러번 되풀이할 필요가 있을 때 사용

- *iteration* : 반복을 뜻하는 용어 / 프로그래밍 분야에서 자주 사용된다.


## 1. For statement (for 문)

- *initialization* : 루프문에 사용될 반복자(*iterator*)를 선언하고 초기화 해주는 영역

- *stopping condition* : 루프문이 종료되는 조건을 명시해주는 영역 -> **무한 루프**가 일어나지 않도록 주의!

- *iteration statement* : 루프문이 새롭게 반복될 때마다 발생하는 업데이트를 명시하는 영역 -> 주로 반복자 증감식 사용

```
// structure of 'For statement'

for (initialization; stopping condition; iteration statement) {
    codes
}

// example of 'For statement'

for (let i = 0; i < 10; i++) {
    console.log(i);
} 

for (let i = 10; i >= 0; i--) {
    console.log(i);
}
```


- 배열 등 여러 요소를 가진 자료형을 순환하는데도 유용하게 사용한다. (이렇게 사용할 경우 배열의 길이를 *stopping condition*으로 사용하는 경우가 많음!)
```
const animals = ['dog', 'cat', 'cow']

for (let i = 0; i < animals.length; i ++) {
    console.log(animals[i]);
}
```


### Nested Loops (다중 for문)

- for문 안에 for문, 그 안에 또 다른 for 문, 그 안에 또 다른 for문 ..... 
```
for (let i = 1; i < 10; i++) {
    for (let j = 1; j < 10; j++) {
        console.log(`${i} * ${j} = ${i * j}`);
    }
}
/* OUTPUT
1 * 1 = 1
1 * 2 = 2
1 * 3 = 3
    .
    .
    .   */
```
- 각 for문마다 서로 다른 반복자를 설정하도록 주의!

### While loop (while 반복문)
