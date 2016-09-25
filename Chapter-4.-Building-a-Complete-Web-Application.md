## 실시간 지진 대쉬보드

**examples_earthquake/code1_3.js**

```js
var quakes = Rx.Observable
  .interval(5000)
  //5초 간격으로 지진정보 요청(jsonp)
  .flatMap(function() {
    return Rx.DOM.jsonpRequest({
      url: QUAKE_URL,
      jsonpCallback: 'eqfeed_callback'
    }).retry(3);
  })
  //결과값의 features (지진정보)속성을 다시 Observable 로 변환
  .flatMap(function(result) {
    return Rx.Observable.from(result.response.features);
  })
  //지진 code 가 다른 경우를 필터링
  .distinct(function(quake) { return quake.properties.code; });

quakes.subscribe(function(quake) {
  var coords = quake.geometry.coordinates;
  var size = quake.properties.mag * 10000;

  //위경도 정보를 기반으로 지도에 원 표기
  L.circle([coords[1], coords[0]], size).addTo(map);
});

```

> flatMap : Observable 을 반환하는 map 을 mergeAll 한 것
 
> mergeAll: Flattens an Observable-of-Observables.

![mergeAll](http://reactivex.io/documentation/operators/images/mergeAll.png)

참고:
  - http://reactivex.io/documentation/operators/flatmap.html
  - https://egghead.io/lessons/rxjs-rxjs-map-vs-flatmap
  - http://reactivex.io/rxjs/class/es6/Observable.js~Observable.html#instance-method-mergeAll
  - http://reactivex.io/documentation/operators/merge.html

만약 flatMap 대신 map 을 쓴다면 그 다음 함수는 값이 아닌 Observable 을 전달 받겠지?

### 이 코드의 잠재적 버그
  - DOM 이 준비되지 않은 상태에서 DOM 을 변경

**해결**
Rx.DOM.ready()
  - DOMContentLoaded 가 발생한 1회에 한해 분출(emit)하는 Observable 반환

```js
Rx.DOM.ready().subscribe(initialize);//initialize 함수는 code1_3.js 를 래핑한 함수
```

> 앞으로 Observable 에서 값을 뱉어내는 emit 이라는 용어는 분출이라는 용어를 쓰겠음. 오해없길 바람

## 지진데이터를 목록으로 보여주기

quakes(Observable) 에 subscription 을 추가하여 테이블 row 그리기

**examples_earthquake_ui/code2.js** 일부 발췌
```js
//지도에 표시하기
quakes.subscribe(function(quake) {
  var coords = quake.geometry.coordinates;
  var size = quake.properties.mag * 10000;

  L.circle([coords[1], coords[0]], size).addTo(map);
});

//테이블에 추가하기
quakes
  .pluck('properties')
  .map(makeRow) //tr Element 를 생성하여 속성 반환 (물론 위에서 추출한 properties 값을 반영하여)
  .subscribe(function(row) { table.appendChild(row); });
```

## Hot & Cold Observable

개선점을 집고가기 전에 Hot / Cold 를 살짝 알아보자.

Hot - Observable 자신을 구독(subscribe)하는 Observer 와 상관없이 값을 emit
Cold - Observable 자신을 구독하는 Observer 가 구독을 시작하면 전체 값을 emit

### Hot Observable

Observer 가 Hot Observable 을 구독하는 시점부터 분출된 값을 받게 된다.

어떤 것들?
  - Mouse Event, 증권 시세

**hot_cold.js** 일부 발췌
```js
var onMove = Rx.Observable.fromEvent(document, 'mousemove');
var subscriber1 = onMove.subscribe(function(e) {
  console.log('Subscriber1:', e.clientX, e.clientY);
});
var subscriber2 = onMove.subscribe(function(e) {
  console.log('Subscriber2:', e.clientX, e.clientY);
});

// Result:
// Subscriber1: 23 24
// Subscriber2: 23 24
// Subscriber1: 34 37
// Subscriber2: 34 37
// Subscriber1: 46 49
// Subscriber2: 46 49
// ...
```

### Cold Observable

Observable 이 구독할때부터 값을 분출

range() 을 사용하는 다음 예를 살펴보자.

**hot_cold.js** 일부 발췌
```js
function printValue(value) {
  console.log(value);
}

var rangeToFive = Rx.Observable.range(1, 5);
var obs1 = rangeToFive.subscribe(printValue); // 1, 2, 3, 4, 5
var obs2 = Rx.Observable
  .just() // Creates an empty Observable
  .delay(2000)
  .flatMap(function() {
    return rangeToFive.subscribe(printValue); // 1, 2, 3, 4, 5
  });
```
위와 같은 이유는 range() 가 cold 한 녀석이기 때문이다.

cold Observable 을 반환하는 interval() 예제를 보자.

**hot_cold.js** 일부 발췌

```js
var source = Rx.Observable.interval(1000);
var observer1 = source.subscribe(function (x) {
  console.log('Observer 1: ' + x);
});

setTimeout(function() {
  var observer2 = source.subscribe(function (x) {
    console.log('Observer 2: ' + x);
  });
}, 3000);
```

결과는 어떨까?

```text
Observer 1: 0
Observer 1: 1
Observer 1: 2
Observer 1: 3
Observer 2: 0 <-- 0부터 시작하는거 보이나요?
Observer 1: 4
Observer 2: 1 
```

다른 시점에 구독한 Observer 가 interval 로부터 동일한 값을 반환받으려면 어떻게 해야하나?

### Cold 에서 Hot 으로 변경하기

publish 함수를 사용하여 Hot Observable 을 Observable 을 새로 생성한다. (이 Observable 을 ConnectableObservable 이라고 칭함... 어렵죠? 뒤에 가면 왜 connectable 이라고 쓰였는지 짐작할 수 있음)
  - 이 Observable 은 원본 Observable 의 proxy 로 동작한다.
  - 즉, 새로운 Observable 은 원본 Observable 을 구독하고 자신은 Hot Observable 로서 구독자에게 값을 분출한다.

```js
// Create an Observable that yields a value every second
var source = Rx.Observable.interval(1000);
var publisher = source.publish();

// Even if we are subscribing, no values are pushed yet.
var observer1 = publisher.subscribe(function (x) {
  console.log('Observer 1: ' + x);
});
```

이렇게 한 후에 다음과 같이 connect 를 호출해주면 된다.

```js
// publisher connects and starts publishing values
// 수신하기 전에 호출하면 connect 를 호출하지 않으면 아무것도 하지 않는다.
publisher.connect();

setTimeout(function() {
  // 5 seconds later, observer2 subscribes to it and starts receiving
  // current values, not the whole sequence.
  var observer2 = publisher.subscribe(function (x) {
    console.log('Observer 2: ' + x);
  });
}, 5000);
```

예상한 결과가 나온다.

## Cold Observable 공유하기

다시 지진 예제로 돌아와서...
위에서 참조한 코드를 다시 보자.

**examples_earthquake_ui/code2.js** 일부 발췌
```js
//지도에 표시하기
quakes.subscribe(function(quake) {
  var coords = quake.geometry.coordinates;
  var size = quake.properties.mag * 10000;

  L.circle([coords[1], coords[0]], size).addTo(map);
});

//테이블에 추가하기
quakes
  .pluck('properties')
  .map(makeRow) //tr Element 를 생성하여 속성 반환 (물론 위에서 추출한 properties 값을 반영하여)
  .subscribe(function(row) { table.appendChild(row); });
```

이 코드는 비효율적인 부분을 포함하고 있다. 뭐가 문제인지 아는가?
  - quakes 에서 수행되는 flatMap 내부 액션들이 2번 수행된다. 즉 이 예제에서는 데이터를 2번 요청한다.
  - `Cold Observable 은 새로운 Observer 에게 모든 값을 처음부터 다시 분출(emit)`해야 하기 때문이다.

**개선하기**

share 함수의 호출

**examples_earthquake_ui/code2.js**

```js
var quakes = Rx.Observable
  .interval(5000)
  .flatMap(function() {
    return Rx.DOM.jsonpRequest({
      url: QUAKE_URL,
      jsonpCallback: 'eqfeed_callback'
    }).retry(3);
  })
  .flatMap(function(result) {
    return Rx.Observable.from(result.response.features);
  })
  .distinct(function(quake) { return quake.properties.code; });
  .share() //기존 코드에서 이거 한줄 추가한 것임.
```

Observable 의 share 함수를 호출하면 Observer 갯수가 0 에서 1로 변환할때 Observer Subscription(?)을 생성한다. 이렇게 하면 connect 를 쓰지 않고 값의 공유가 가능해진다.

> 현재 까지 진행상태를 구독중인 모든 Observer 에게 emit 해주는 처리가 있는 것인가?

## 값을 버퍼링하기

버퍼링된 갯수를 체크하고 초기화 해주는 작업을 해줄 필요없이 단 한줄로 끝

```js
var table = document.getElementById('quakes_info');
quakes
  .pluck('properties')
  .map(makeRow)
  .bufferWithTime(500) // (1)500ms 단위로 버퍼링
  .filter(function(rows) { return rows.length > 0; }) // (2) 500ms 단위로 들어온 데이터가 없는 경우에 대한 필터링
  .map(function(rows) {
    var fragment = document.createDocumentFragment();
    rows.forEach(function(row) {
      fragment.appendChild(row); // (3)각 행마다 element fragment생성
    });
    return fragment;
  })
  .subscribe(function(fragment) {
    table.appendChild(fragment); // (4)DOM 에 추가
  });
```

**bufferWithTime**
  - 들어오는 값을 버퍼링해두고 일정 시간 후에 배열로 분출

## Interaction 추가하기

map 과 list 간의 interaction 추가
  - 리스트에 있는 아이템을 클릭 시 해당 지역을 화면 중앙에 표시하고 빨간색 하이라이트
  - 마우스 over 시 하이라이팅 기능

잠깐 설명

**quakeLayer**
  - earthquake 를 표시할 (Leaflet) circle(layer) 그룹

**codeLayers**
  - earthquake code(id) 와 내부 layer id 간의 매핑 정보

```js
var identity = Rx.helpers.identity; //(1)

quakes.subscribe(function(quake) {
  var coords = quake.geometry.coordinates;
  var size = quake.properties.mag * 10000;

  var circle = L.circle([coords[1], coords[0]], size).addTo(map);
  quakeLayer.addLayer(circle); //지진 표시 layer 추가
  codeLayers[quake.id] = quakeLayer.getLayerId(circle); //지진 코드와 지진 표시 layer 매핑 
});

// mouse 가 특정 earthquake row 위에 있는지를 분출하는 Observable 반환

function isHovering(element) {
  var over = Rx.DOM.mouseover(element).map(identity(true)); //(2)
  var out = Rx.DOM.mouseout(element).map(identity(false)); //(3)

  return over.merge(out); //(4)

}
```
> identity 는 다음과 같은 코드를 갖는다. 사실 identity 를 쓰지 않아도 결과는 동일하다. 근데 왜 썼나?

```js
function(x) {
  return x;
}
```

아무튼 이렇게 한 상태에서 테이블 row 를 추가할 때마다 다음과 같이 이벤트 핸들러를 추가한다.

```js
  var table = document.getElementById('quakes_info');
  quakes
    .pluck('properties')
    .map(makeRow)
    .bufferWithTime(500)
    .filter(function(rows) { return rows.length > 0; })
    .map(function(rows) {
      var fragment = document.createDocumentFragment();
      rows.forEach(function(row) {
        var circle = quakeLayer.getLayer(codeLayers[row.id]); // (5)

        isHovering(row).subscribe(function(hovering) { // (6)
          circle.setStyle({ color: hovering ? '#ff0000' : '#0000ff' });
        });

        Rx.DOM.click(row).subscribe(function() { // (7)
          map.panTo(circle.getLatLng());
        });

        fragment.appendChild(row);
      });
      return fragment;
    })
    .subscribe(function(fragment) {
      table.appendChild(fragment);
    });
```

## 효율적으로 만들기

각 row 별로 3개의 event 핸들러, 100개 리스트면 300 개의 이벤트 핸들러 --> 성능 이슈

이벤트 버블링, parent 에 발생된 event 의 target 속성을 보고 어떤 child 에서 이벤트가 발생했는지 판단

**examples_earthquake_ui/code3.pairwise.js** 일부 발췌
```js
var table = document.getElementById('quakes_info');
function getRowFromEvent(event) {
  return Rx.Observable
    .fromEvent(table, event) //각각의 row 마다 이벤트 핸들링 한 것이 아니고 table 에 이벤트를 걸고
    .filter(function(event) { //(1) 이벤트가 발생한 element 의 태그가 td 이고 tr 이 존재하는 경우
      var el = event.target;
      return el.tagName === 'TD' && el.parentNode.id.length;
    })
    .pluck('target', 'parentNode') //(2)target 의 parentNode(tr) 속성을 추출하여
    .distinctUntilChanged(); //(3) tr 이 달라진 경우
}
```

기존 테이블 row 에 mouseover 에 어떻게 바꿔 적용했는지 볼까요?

```js
getRowFromEvent('mouseover')
  .pairwise()
  .subscribe(function(rows) {
     var prevCircle = quakeLayer.getLayer(codeLayers[rows[0].id]);
     var currCircle = quakeLayer.getLayer(codeLayers[rows[1].id]);

     prevCircle.setStyle({ color: '#0000ff' });
     currCircle.setStyle({ color: '#ff0000' });
   });
```

**pairwise**
  - 현재 분출된 값과 이전에 분출된 값을 하나의 배열에 그루핑한다.
  - mouseout 제거 가능

이렇게 함으로써 얼마나 많은 row 가 들어오는지 여부에 상관없이 mouseover 이벤트와 click 이벤트는 한번만 붙이면 된다.

## 트위터 실시간 업데이트 받기

지진에 대한 tweet 스트림을 가져오는 node 프로그램

Stream 생성 시 locations 에 빈 배열을 넘기는 것에 주의

Scan - 결과들을 쌓고 각각의 중간에 뭔가를 처리해야할 필요가 있을때 사용된다.

### 주의사항 (책의 잘못된 부분)

코드가 제대로 동작하지 않는 부분이 있다.

**examples_earthquake_ui/tweet_stream/index.js**
```js
  Rx.Observable
    .fromEvent(ws, 'message')
    .flatMap(function(quakesObj){
      quakesObj = JSON.parse(quakesObj);
      return Rx.Observable.from(quakesObj.quakes);
    })
    .scan([], function(boundsArray, quake) { //(1)
      var bounds = [ //(2)
        quake.lng - 0.3, quake.lat - 0.15,
        quake.lng + 0.3, quake.lat + 0.15
      ].map(function(coordinate) {
        coordinate = coordinate.toString();
        return coordinate.match(/\-?\d+(\.\-?\d{2})?/)[0];
      });

      boundsArray = boundsArray.concat(bounds);
      return boundsArray.slice(Math.max(boundsArray.length - 50, 0)); //(3)
    })
    .subscribe(function(boundsArray) { //(4)
      stream.stop();
      stream.params.locations = boundsArray.toString();
      stream.start();
    });
```

1. scan 파라미터 순서가 잘못되어 있다.

**examples_earthquake_ui/tweet_stream/index.js**
```js
//생략
.scan(function(boundsArray, quake) {
},[])
//생략
```

2. stream 에 params 속성이 없다.

이에 대한 parameter 지정 방법을 찾을 수 없었다.

