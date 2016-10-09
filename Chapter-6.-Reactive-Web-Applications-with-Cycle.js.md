references..
* [cycle.js 공식](https://cycle.js.org/)
* [cycle.js fundamentals 강의](https://egghead.io/courses/cycle-js-fundamentals)

(막 쓴 상태라.. 말이 이상한 상태입니다. ㅜ  다듬는 중 입니다.)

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

## Reactive Programming in module interaction
Cycle.js 에 대해 알기 전에 module간의 상호작용 방식을 통해 Reactive Programming에 대해 간략하게 알아본다.

```
이 단원에서 설명하는 내용이 Reactive Programming 의 주제 혹은 핵심 이라고 할 수는 없다.
단지, Program 내 module간의 상호 동작 방식을 기존의 '명령형 프로그래밍'과 비교 하려 한다.
```

Foo라는 module과 Bar라는 모듈이 있고, 
Foo가 네트워크 요청에 응답을 받으면 Bar의 내부에 해당 값을 저장하는 flow를 상상해 보자.
일반적으로 많이 사용되는 명령형 프로그래밍 방식으로는 아래와 같이 작성 될 것이다.
(Foo.js)
```javascript
function onNetworkResponse(response) {
  // ...
  Bar.setValue(response.text);
  // ...
}
```
여기서 주목할 점은 Bar의 상태 변화에 대해 누가 주도권을 가지고 있느냐 인데, 명령형 프로그래밍은 Bar의 상태 
변화에 대한 주도권을 Foo가 가지며 정작 자신(Bar)은 수동적 일 수 밖에 없다.

자신(Bar)의 상태 변화에 주도권을 가지기 위해서는 아래와 같이 직접 상태 변화와 관련 된 함수를 호출 하여야 한다.
(Bar.js)
```javascript
Foo.addOnNetworkResponseListener((response) => {
  self.setValue(response.text); // self is Bar
});
```
이로서 Bar는 완전히 자신의 상태 변화에 주도권을 가지며, Foo는 Bar의 존재도 알지 못한다.
이로 인한 장점은 Bar가 어떻게 변하는지 찾기 위해 모든 코드를 찾을 필요가 없고 내부만 보면 된다는 점이다.
이는 어플리케이션의 크기가 커질수록 특히 유용하며, 각 module 간 관심사를 분리 시킨다.

## Cycle.js
Cycle.js는 어플리케이션 내 logic과 외부 세상의 분리를 돕는다. 여기서 외부 세상은 document, server 등 
어플리케이션의 내부 상태를 벗어난 부분을 말한다.
Cycle.js에서는 각 영역 (어플리케이션 내부 / 외부)을 main과 driver로 나누었는데 main에는 우리의 logic이 들어가며 driver는
외부 세상과의 연결을 담당한다.
그리고 각 모듈은 각자 Reactive한 방식으로 동작하며 누가 누구에 대해 우선권을 가지지 않으며 서로를 지켜본다.
하지만 서로를 지켜보기 위해 둘을 연결 시키려면 꼬이는 부분이 발생하는데, 아래와 같다.
``` javascript
d = domDriver(m)
m = main(d)
```
각자가 만들어 지기 위해서는 서로가 필요하기 때문에 누구를 먼저 선언하더라도 cycle이 생겨 버린다.
이는 아래와 같은 상황인데 여기서 x는 undefined 일 수 밖에 없다.
```
 x = g(f(x))
```
이때 이 cycle을 풀어 주는 역할을 Cycle.js가 하며 그래서 Cycle.js라는 이름을 가진다.
``` javascript
function main(sources) {
}

const drivers = {
   DOM: Cycle.makeDOMDriver('#app')
};

Cycle.run(main, drivers); // solve the circular dependency
```

즉, Cycle.js는 어플리케이션과 외부 세상이 각자 reactive 한 방식을 취할 때 둘 이 합치는 시점에서 발생하는 cycle을 풀어 주는 역할을 한다.


## Drivers
위에서 driver를 언급했는데 driver에 대해 간략히 설명한다.
OS에서 driver가 외부 장치와의 연결을 돕는 것처럼 Cycle.js 에서 driver 는 어플리케이션 내부와 외부 세상과의 연결을 돕는다.
사실 프로그램을 사용하는 사용자 입장에서 봤을 때 어플리케이션 내부는 전혀 관심 영역 밖 이다. 
사용자 입장에서는 A module 내에 선언된 변수 a 가 3인지 '삼' 인지는 전혀 고려할 대상이 아니기 때문이다.
그런 관점에서는 사용자와 관련이 있는 부분은 모두 driver와 연결 되며 driver와 연결 되는 것 만이 어플리케이션 사용과 관련해
어떤 '유효한' 영향을 미친다.
driver에는 DOM Driver, HTTP Driver 등이 있는데 DOM Driver는 말 그대로 document(사용자가 보기에는 브라우저 화면) 와의 연결을 도우며 document를 변경하고, document의 이벤트를 받는 등의 역할은 DOM Driver에서 맡는다.
driver를 따로 나누고 driver를 사용하는 것은 '유효한' 영향을 분리 시킨다는 관점에서 유용하다.
위에서 언급한 대로 어플리케이션 내부는 전혀 사용자가 고려할 대상이 아니며 어플리케이션 사용성에 영향을 미치는 것은 온전히 driver에 달려 있어서, 집중 할 수 있도록 도와준다.
또한 driver는 쉽게 교체 할 수 있기 때문에 예로는 mock driver를 붙여 개발 및 테스트를 쉽게 할 수 있다.

## Cycle.js 간단한 예제
Cycle.js를 이용하여 간단한 예제를 만들어 보자. input에 text를 입력하면 text가 두번 반복하여 보여 지는 예제이다.
```html
<!DOCTYPE html>
<html>
    <head>
        <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/rxjs/4.0.6/rx.all.js"></script>
        <script type="text/javascript" src="https://rawgit.com/cyclejs/cycle-core/v6.0.0/dist/cycle.js"></script>
        <script type="text/javascript" src="https://rawgit.com/cyclejs/cycle-dom/v6.0.0/dist/cycle-dom.js"></script>
        <meta charset="utf-8">
        <title>Cycle.js example</title>
    </head> 
    <body>
        <div id="container"></div>
        <script type="text/javascript" src="./script.js"></script>
    </body> 
</html>
```

```javascript
function main(sources) {
  var h = CycleDOM.h
  return {
    DOM: sources.DOM.select('.myinput').events('input')
      .map(ev => ev.target.value)
      .startWith('')
      .map(name =>
        h('div', [
          h('label', 'Name:'),
          h('input', {className: 'myinput', attributes: {type: 'text'}}),
          h('hr'),
          h('h1', `>> ${name} ${name}`)
        ])
      )
  };
}

Cycle.run(main, {
  DOM: CycleDOM.makeDOMDriver('#container')
});
```
예제를 보면 이상한 점은 input element의 event를 이용해 dom을 만드는데 그 dom에는 input element 자신도 포함 되어 있다는 점이다.
이를 위해 기본 값을 주는 .startWith가 필요하다.
이 예제는 input event를 받고 해당 text 를 반복하고 이를 container에 h1 element로 감싸서 넣어 준다.
이를 시간 순 으로 보면 input event -> text * 2 -> innerHTML = `<h1>${result text}</h1>` 정도가 될 것이다.
하지만 위 예제에서는 위 flow에 대한 어떤 시간 순서도 보이지 않는데, 위 flow를 따르기 위해서는 누군가가 주도권을 가지고 명령을 해야 한다는 점에서, Cycle.js 가 취하는 방식은 기존의 방식과는 다소 다르다.


## Model-View-Intent
어플리케이션이 점점 커짐에 따라 각 기능별로 관심사를 분리한 패턴을 도입하는 것이 필요한데, 이번 장에서는 Cycle.js의 구조와 잘 맞는 MVI 패턴에 대해 설명한다.
MVI 패턴은 main 함수를 Intent, Model, View라는 세 개의 영역으로 분리하는 패턴이다.
* Intent: 외부로 부터 event를 받음
* Model: 정보를 가공
* View: 가공된 정보를 외부에 전달

```javascript
function main(sources) {
  const actions = intent(sources.DOM);
  const state$ = model(actions);
  const vdom$ = view(state$);
  return {
  	DOM: vdom$
  }
}

function intent(domSources) {
	return domSources.select('.myinput').events('input')
      .map(ev => ev.target.value);
}

function model(actions) {
	return actions.startWith('').map(text => `>> ${text} ${text}`);
}

function view(state$) {
	var h = CycleDOM.h
	return state$.map(text =>
        h('div', [
          h('label', 'Name:'),
          h('input', {className: 'myinput', attributes: {type: 'text'}}),
          h('hr'),
          h('h1', text)
        ])
      );
}

Cycle.run(main, {
  DOM: CycleDOM.makeDOMDriver('#container')
});
```

MVI 패턴은 MVC와는 어떻게 다른지 질문을 갖기 쉽다.
MVC, MVP등은 각 부분의 역할이 다소 차이가 있지만 역할, 권한이 한 곳에 집중 된 다는 점에서 동일하다.
(MVC에서는 controller, MVP에서는 presenter)
MVI 패턴을 포함에 V(view)가 있는 패턴은 공통적으로 사용자에게 최종 결과를 보여주는 역할을 View가 하지만 MVC 등 권한이 집중 된 곳에서는 결국 이 View를 조작하는 것은 controller가 맡는다. 패턴에 따라 차이가 있지만 사용자의 event를 받고 이를 처리하는 부분도 동일한 곳에서 받기도 한다.
이렇게 되면 결국엔 명령형으로 어플리케이션이 조직되며, 한 파트를 제외한 다른 파트는 수동적이 될 수 밖에 없고 대부분의 business logic은 한 곳에 집중이 된다.

MVI는 이런 흐름을 대부부을 조작하는 controller가 생기는 걸 막고, 모든 파트가 reactive하게 동작하도록 한다.


continue... almost done
