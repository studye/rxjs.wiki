## Cycle.js, What For?
들어가기에 앞서 Cycle.js는 어떤 목적을 위해 사용해야 하는지 에 대해 간략히 설명한다.

> 본문의 모든 코드는 browserify/babel 등 transpiler를 사용 할 필요가 없으며,
ES6 문법 중 module 부분을 제외한 대부분의 규격을 지원하는 최신 브라우저에서 수행 된다는 가정하에 작성 되었습니다.

```
이번 단원은 rxjs 만을 사용한 간단한 예제를 Cycle.js 로 변환하는 과정을 통해 Cycle.js가 어떨 때 사용되는지 기술한다.
```

아래 코드는 id가 'app'인 div에 매 초 1씩 증가한 값을 보여주도록 되어 있다.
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

위 코드 중 javascript는 logic과 effects, 즉 순수 함수로 되어 있는 logic과 화면에 영향을 주는 부분이 같이 있는데,
이제는 두 부분을 분리 시켜서 logic과 effects 를 분리 시켜 보자. (이유는 아래에서 설명한다.)
> 여기서 사용되는 명칭인 logic 일반 적으로 business logic 으로 불리는 application 외부에는 영향을 주지 않는 부분을 칭하며, effects 는 ajax call, document 수정 등과 같이 application 외부에 영향을 주는 부분을 칭한다.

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
변경된 코드의 main은 1초마다 'Seconds elapsed XX' 를 발생시키지만 이 문자열이 어디에 사용되는지는 관여하지 않는다.
만약, DOMEffect가 아니라 아래와 같은 함수를 사용한다면 해당 문자열은 document가 아닌 console에 출력 될 것이다.

```javascript
function consoleEffect(text$) {
	text$.subscribe(text => { console.log (text) });
}
```

우리가 이렇게 코드를 두 부분, logic과 effect 로 나눔으로서 아래와 같은 이점을 취할 수 있는데,
* logic을 분리하여 단위 테스트 등 테스트를 쉽게(?) 할 수 있다.
* logic에 effects 를 바꾸어 가며 join해 여러 용도로 사용 할 수 있으며, mock data 혹은 console을 사용해 개발 및 디버깅의 편의를 높일 수 있다.
* 외부에 영향을 주는 (사용자에게 보여 지는 부분 포함) 부분을 따로 분리하여 각 외부로의 통로 별로 관리가 용이하다.

> 본 문서에서는 document, console 혹은 ajax를 사용하여 server에게 등 외부의 상태에 영향을 줄 때 이를 side effects를 가졌다고 칭한다.

 우리는 이제 main이라는 순수 함수, side effects를 가지지 않은 함수를 얻었는데 side effects 를 가지지 않아서 이 함수를 백만 번 수행 해도 안전하다. 
 만약 우리가 이렇게 안전한 함수만 작성 해도 된다면, 우리가 작성한 모든 코드는 테스트가 쉬우며 application이 복잡해 져도 side effects 로 부터 다소 자유로워 질 수 있을 것이다. 

이제는 위의 코드를 아래와 같이 Cycle.js를 사용해 작성해 보자.

```javascript
function main() {
  return { DOM: Rx.Observable.timer(0, 1000).map(i => CycleDOM.h('span', `Seconds elapsed ${i}`)) }
}

Cycle.run(main, {
  DOM: CycleDOM.makeDOMDriver('#container')
});
```

여기서 우리가 작성한 코드는 main 함수가 다 인데, (Cycle.run ... 이 부분은 제쳐 두고 ^^;) 어디에도 side effects 를 만들 만한 코드가 없다. 하지만 하는 일은 위의 코드가 하는 일과 동일하다.
Cycle.js의 목적은 여기에 있다. 개발자는 순수 함수, side effects가 없는 logic의 개발에 집중 할 수 있도록 하는 것.

```
사실 대부분의 library, framework가 side effects를 개발자가 만들지 않도록 도와준다. 
(조금 억지를 부리자면) 아래의 코드 중 어떤 부분도 document에 영향을 미치는 부분은 없다. 
 
$('#app').text('hello world');
 
하지만 Cycle.js가 기존의 (reactive 방식이 아닌) framework와 다른 점은 side effects의 
주도권이 누구한테 있느냐 의 차이이다.
 위 코드에서도 분명 개발자가 document에 영향을 주지는 않았지만 jquery에게 document를 수정하라고 
한 명령은 분명 개발자의 손에서 나왔기 때문에 side effects로 부터 자유롭기 힘들다.
```

## Reactive Programming 으로 module 간 얘기하기
Cycle.js 에 대해 알기 전에 Reactive Programming을 사용한 module간의 상호작용 방식에 대해 간략하게 알아본다.

```
이 단원에서 설명하는 내용이 Reactive Programming 의 주제 혹은 핵심 이라고 할 수는 없다.
단지, application 내 module간의 상호 동작 방식을 기존의 '명령형 프로그래밍'과 비교 하려 한다.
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

![imperative](https://cloud.githubusercontent.com/assets/4188058/19225308/e5d5d01e-8ed4-11e6-83e4-d0b8ea4209d1.PNG)

여기서 주목할 점은 Bar의 상태 변화에 대해 누가 주도권을 가지고 있느냐 인데, 명령형 프로그래밍은 Bar의 상태 
변화에 대한 주도권을 Foo가 가지며 정작 자신(Bar)은 수동적 일 수 밖에 없다.


자신(Bar)의 상태 변화에 주도권을 가지기 위해서 아래와 같이 코드를 수정해 보자. (Foo.js 생략)

(Bar.js)
```javascript
Foo.addOnNetworkResponseListener((response) => {
  self.setValue(response.text); // self is Bar
});
```

![reactive](https://cloud.githubusercontent.com/assets/4188058/19225310/f337918e-8ed4-11e6-8b5d-3c54db9b85ed.PNG)

이제 Bar 는 reactive 가 되었는데, 자신의 상태에 완전히 주도권을 가지며 외부 이벤트에 반응한다.

또한 Foo는 Bar의 존재도 알지 못하는데,
이로 인한 장점은 Bar가 어떻게 변하는지 찾기 위해 모든 코드를 찾을 필요가 없고 내부만 보면 된다는 점이다.

이는 application의 크기가 커질수록 특히 유용하며, 각 module 간 관심사를 분리 시킨다.

## Why Cycle.js?
Cycle.js는 application 내 side effects 를 줄여 준다.
Cycle.js에서는 logic과 effects를 각각 main과 driver로 나누어서 명칭한다. 
> dirver에 대한 설명은 아래 단원에 기술

그리고 각각 side는 Reactive한 방식으로 동작하며 누가 누구에 대해 우선권을 가지지 않으며 서로에 대해 반응한다.
> 명령형 프로그래밍은 logic이 우선권을 가지며 effects 는 수동적이다.

하지만 상대를 지켜 보기 위해서는 상대방이 우선적으로 선언 되어 있어야 한다.
> 명령형 프로그래밍은 effects 쪽이 우선 정의 되어 있고 (addEventListener 등..) 이를 logic이 사용한다.

안그러면 아래와 같은 상황이 발생 할 수 있는데,
``` javascript
d = domDriver(m)
m = main(d)
```

각자가 만들어 지기 위해서는 서로가 필요하기 때문에 누구를 먼저 선언하더라도 cycle이 생겨 버린다.
즉 x는 undefined 라서 아무것도 되지 않는 이상한 상황이 발생 할 수 있다.
```
 x = g(f(x))
```

이때 이 cycle을 풀어 주는 역할을 Cycle.js가 하며 그래서 Cycle.js라는 이름을 가진다.
> 아래의 코드에서 sources는 driver의 반환 값이며 main의 반환 값을 driver에서 또 사용한다.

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
OS에서 driver가 외부 장치와의 연결을 돕는 것처럼 Cycle.js 에서 driver 는 application 내부와 외부 세상과의 연결을 돕는다.

사실 프로그램을 사용하는 사용자 입장에서 봤을 때 application 내부는 전혀 관심 영역 밖 이다. 
사용자 입장에서는 A module 내에 선언된 변수 a 가 3인지 '삼' 인지는 전혀 고려할 대상이 아니기 때문이다.

그런 관점에서는 사용자와 관련이 있는 부분은 모두 driver와 연결 되며 driver와 연결 되는 것 만이 프로그램의 사용과 관련해
어떤 '유효한' 영향을 미친다.

driver에는 DOM Driver, HTTP Driver 등이 있는데 DOM Driver는 말 그대로 document(사용자가 보기에는 브라우저 화면) 와의 연결을 도우며 document를 변경하고, document의 이벤트를 받는 등의 역할을 한다.

이렇게 driver를 따로 나누고 driver를 사용하는 것은 '유효한' 영향을 분리 시켜 application logic은 side effects로 부터 자유롭다는 관점에서 유용하다.

## Cycle.js 간단한 예제
Cycle.js를 이용하여 간단한 예제를 만들어 보자. input에 text를 입력하면 text가 두 번 반복하여 보여 지는 예제이다.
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
이를 위해 기본 값을 주는 .startWith가 필요한데, 어찌 되었든 기존의 개발 방식과는 다소 다른 모습을 보인다.

> CycleDOM 에 대한 설명은 여기서 생략한다. 각 사용법은 [CycleDOM](https://github.com/cyclejs/cyclejs/tree/master/dom) 을 참조한다.

이 예제는 input event를 받고 해당 text 를 반복하고 이를 container에 h1 element로 감싸서 넣어주는데,
이를 시간 순 으로 보면 input event -> text * 2 -> innerHTML = `<h1>${result text}</h1>` 정도가 될 것이다.

하지만 위 예제에서는 위 flow에 대한 어떤 시간 순서도 보이지 않고, logic은 단순히 driver로 받은 source를 기반으로 원하는 값을 반환해 줄 뿐이다.

(사실 driver가 어떤 짓을 하는지 알 수 없지만) 이렇게 시간에 따른 flow가 없으니 어떤 쪽이 주도권을 가지는지 명확하지 않고, 실제로 가지지 않으며, 이는 Cycle.js 가 원하는 방향일 것이다.


## Model-View-Intent
application이 점점 커짐에 따라 각 기능별로 관심사를 분리한 패턴을 도입하는 것이 필요한데, 
이번 단원에서는 Cycle.js에서 사용되는 MVI 패턴에 대해 설명한다.

MVI 패턴은 MVC와는 어떻게 다른지 질문을 갖기 쉬운데,
MVC, MVP, MVI 등 UI 패턴은 사용자에게 보여 지는 최종 결과를 View가 보여 준다는 점에서는 동일하다.
> 단, View의 역할 coverage는 다소 다를 수 있다.
하지만 가장 큰 차이점은 문서 전반에 걸쳐 언급 되었던 권한에 있다.

MVC, MVP등은 각 부분의 역할이 다소 차이가 있지만 역할, 권한이 한 곳에 주로 집중 된 다는 점에서 동일하다. 
(MVC에서는 controller, MVP에서는 presenter)
MVC의 경우 controller는 View에 대한 권한을 가지며, 사용자의 event를 받는 역할 까지 controller가 맡는다.

이 같은 경우 결국엔 명령형으로 application이 조직되며, 한 파트를 제외한 다른 파트는 수동적이 될 수 밖에 없고 대부분의 business logic은 한 곳에 집중이 된다.

MVI는 집중된 권한을 가진 파트가 없으며, 각각의 모든 파트가 각자의 영역에 대한 권한을 가지고 reactive하게 동작하도록 하는 패턴이다.

Cycle.js 내에서 MVI 패턴은 main 함수를 Intent, Model, View라는 세 개의 영역으로 분리한다.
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

// input으로 부터 입력 event를 받음.
function intent(domSources) {
	return domSources.select('.myinput').events('input')
      .map(ev => ev.target.value);
}

// view에게 전달하는 초기 값을 주며, 가공하여 전달.
function model(actions) {
	return actions.startWith('').map(text => `>> ${text} ${text}`);
}

// model로 부터 받은 값으로 virtual dom 을 생성하여 반환.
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

위 코드를 볼 때 어떤 파트가 가장 큰 역할, flow를 만드는지 알기 어렵다.

이와 같이 Cycle.js & MVI 패털을 사용하여 명확하게 각 역할 별로 코드를 분리 할 수 있다.

## 정리하며..
문서를 쓰면서 Cycle.js에 대해 설명하기 보다는, 스스로 'Cycle.js'를 써 보면 좋을까? 라는 질문을 던지고 이에 답한 다는 마음으로 작성 하였습니다.

읽으시는 분도 각자 질문을 하시고 마음이 동 하신 다면 아래의 참조 링크를 봐주세요..^^;

### references
* [cycle.js 공식](https://cycle.js.org/)
* [cycle.js fundamentals 강의](https://egghead.io/courses/cycle-js-fundamentals)

