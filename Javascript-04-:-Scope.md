미완성
Scope

블록 {}

Scope : 변수가 선언되는 범위

- Block Scope
- Global Scope

블록 밖에서는 블록 안의 변수를 볼 수 **없다.**

블록 안에서는 블록 밖의 변수를 볼 수 **있다.**



Scope Pollution

일반적으로 블록 안의 변수는 블록 밖에 영향을 끼치지 못한다

함수를 호출하면 변수가 바뀐다



자바스크립트는 변수의 범위를 호출한 함스의 지역 스코프부터 전역 변수들이 있는 전역 스코프까지 점차 넓혀가며 찾는다

이를 Scope Chain 이라 한다

재선언? 재할당?

```js
let stars = 'North Star';

const callMyNightSky = () => {
  	let stars = 'Sirius';   	//블록 내에서 변수가 선언이 되었다
};
callMyNightSky();       
console.log(stars)       		// North Star 출력
```

```js
let stars = 'North Star';

const callMyNightSky = () => {
  	stars = 'Sirius';	   		// 블록 안에서 변수 선언 X, 블록 밖의 stars 를 호출
};
callMyNightSky(); 				// 함수를 호출, stars = ‘Sirius’ 로 바뀐다

console.log(stars)       		// Sirius 출력
```



Scope Chain 예시

```js
var name = 'zero'; 		//여기 있구나!!
function outer() { 		
  console.log('외부', name); 		//여기도 없네?
  function inner() { 
    var enemy = 'nero'; 		//이건 블록 안에 있어서 볼 수 없다! 에러 반환
    console.log('내부', name);  	//name 이 어디 있지???
  } 
  inner();  
} 
outer(); 
console.log(enemy); // undefined	//enemy는 어디 있지?

```

