references..
* [cycle.js 공식](https://cycle.js.org/)
* [cycle.js fundamentals 강의](https://egghead.io/courses/cycle-js-fundamentals)


## Cycle.js, What For?
 Cycle.js 에 대해(구조,사용법 등) 보기 전에 Cycle.js는 어떤 목적으로 만들어 졌는지에 대해 간략히 설명한다.

(본문의 모든 코드는 ES6 문법 중 module 부분을 제외한 대부분의 규격을 지원하는 최신 브라우저에서 수행 된다는 가정하에 작성 되었습니다.)

아래 코드는 id가 'app'인 div를 하나 가진 html과, 해당 div에 매 초 1씩 증가한 값을 보여주는 javascript로 되어 있다.
```html
<!DOCTYPE html>
<html>
	<head>
		<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/rxjs/4.0.6/rx.all.js"></script>
		<script type="text/javascript" src="./script.js"></script>
		<meta charset="utf-8">
		<title>Cycle.js example</title>
	</head>	
	<body>
		<div id="app"></div>
	</body>	
</html>
``` 

```javascript
// Logic
Rx.Observable.timer(0, 1000)
	.map(i => `Seconds elapsed ${i}`)
// End of Logic
	// Effects
	.subscribe(text => {
		const container = document.querySelector('#app');
		container.textContent = text;
	});
	// End of Effects
```

위 코드 중 javascript는 Logic과 Effects, 즉 순수 함수로 되어 있는 Logic과 화면에 영향을 주는 부분이 같이 있는데,
이제는 두 부분을 분리시켜서 Logic과 Effects를 분리 시켜 보자.
```javascript
function main() {
	return Rx.Observable.timer(0, 1000)
		.map(i => `Seconds elapsed ${i}`)
}	

function DOMEffect(text$) {
	text$.subscribe(text => {
		const container = document.querySelector('#app');
		container.textContent = text;
	});
}

DOMEffect(main());
```
main은 1초마다 'Seconds elapsed XX' 를 발생시키지만 이 문자열이 어디에 사용되는지는 관여하지 않는데,
만약, DOMEffect가 아니라 아래와 같은 함수를 사용한다면 해당 문자열은 document가 아닌 console에 출력 될 것이다.

이렇게 document, console 혹은 ajax를 사용하여 server의 상태에 영향을 줄 때 이를 side effects를 가졌다고 한다.
```javascript
function consoleLogEffect(msg$) {
	msg$.subscribe(msg => console.log (msg));
}
```
 우리는 이제 main이라는 순수함수, side effects를 가지지 않은 함수를 얻었는데 이 함수는 손쉽게(?) 검증이 가능하며 백만번 수행해도 우리가 살아가는 세계에 어떠한 영향도 주지 않는 다는 점에서 안전하다.
 이제는 이 안전한 부분만 우리(개발자)가 만들며 side effects를 가진 부분은 framework에 맡기려 하는데, 이때 Cycle.js를 사용하여 Reactive한 방식을 사용하여 위함한 부분을 위탁한다.

```
 사실 대부분의 library, framework가 side effects를 개발자가 만들지 않도록 도와준다. 
(조금 억지를 부리자면) 아래의 코드 중 어떤 부분도 document에 영향을 미치는 부분은 없다. 
 $('#app').text('hello world');
 하지만 Cycle.js가 기존의 (reactive 방식이 아닌) framework와 다른 점은 side effects의 
주도권이 누구한테 있느냐의 차이이다.
 위 코드에서도 분명 개발자가 document에 영향을 주지는 않았지만 jquery에게 document를 수정하라고 
한 명령은 분명 개발자의 손에서 나왔기 때문에 side effects로 부터 자유롭기 힘들다.
```

## Reactive Programming

## Cycle.js means..

## Drivers

## Cycle.js 사용하기

## Model-View-Intent

continue... From 9pm
