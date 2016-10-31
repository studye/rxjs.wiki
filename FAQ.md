
### 1. Observable은 이벤트를 어떻게 관리하는가? 하나만 사용하고 delegate하는가?
#### Observable.fromEvent
- subscribe 할때, addEventListener unsubscribe할때, removeEventListener
- subscription의 closed가 true되면 unsubscribe 상태임
- delegate은 사용자가 처리해야함.  
 delegate 사용예 - https://codepen.io/subhaze/pen/redWYy?editors=1010

### 2. Observeable operator를 막 쌓을때, subscribe 하기 전까지 추가한 operator는 쌓여 있는가? 실제로, operator를 많이 써도 상관 없는가?

operator는 모두 Observable을 반환한다. operator가 추가될 때 마다 Observable의 instance가 생성된다.  
Observable은 `source`에는 이전 Observable를 지정하고, `operator`에는 operator의 instance가 저장된다.  
lift 함수를 통해 각각의 operator가 연결된다.  

```js
Observable.prototype.lift = function (operator) {
   var observable = new Observable();
   observable.source = this;
   observable.operator = operator;
   return observable;
};
```
https://github.com/ReactiveX/rxjs/blob/master/src/Observable.ts#L67  
subscribe 호출시에는 뒤에서 선언한 operator부터 확인하면서 처리한다.


따라서, Observable 객체의 메모리 관리면에서 본다면...
`Operator를 많이 사용할 수록 instance가 증가한다. 하지만, 사용하지 않을 경우 정상적으로 memory 해제된다.`

> - related issue: https://github.com/ReactiveX/rxjs/issues/2090  
- chrome system objects ref: https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/google-chrome-developer-tools/WC8uoblFKfE/9IAHpP26qYsJ

#### Hot Obseravable
```js
Rx.Observable.fromEvent(document, 'click')
.map( x => x.clientX )
.take(3);
```
의 경우, 아래와 같은 구조로 연결된다.
>  [ FromEventObservable ] - [ source: 이전 Observable, operator: MapOperator ] - [ source: 이전 Observable, operator: TakeOperator ]
  
![](https://cloud.githubusercontent.com/assets/1383952/19774167/16c221fc-9ca7-11e6-97b6-ceb56607ba1e.png)

#### Cold Observable
##### Normal (scheduler : null)
```js
Rx.Observable.of(10, 20, 30)
.map( x => x * 10 )
.scan((count, x) => count + x, 0)
.take(2);
```
의 경우, 아래와 같은 구조로 연결된다.
>  [ ArrayObservable ] - [ source: 이전 Observable, operator: MapOperator ] - [ source: 이전 Observable, operator: ScanOperator ] - [ source: 이전 Observable, operator: TakeOperator ]  
![](https://cloud.githubusercontent.com/assets/1383952/19774623/b824a7e4-9ca8-11e6-990f-5b1e81526c3c.png)

##### Timer (scheduler : AsyncScheduler)
```js
return Rx.Observable.interval(1000)
.map( x => x * 10 )
.take(3);
```
의 경우, 아래와 같은 구조로 연결된다.
>  [ IntervalObservable ] - [ source: 이전 Observable, operator: MapOperator ] - [ source: 이전 Observable, operator: ScanOperator ] - [ source: 이전 Observable, operator: TakeOperator ]  
![](https://cloud.githubusercontent.com/assets/1383952/19842162/625706a0-9f59-11e6-99f6-a61c34574316.png)

### 3. subscribe를 다 제거(unsubscribe)하면 observable은 **정말로** 멈추는가?
- take, last 같은 operator에서는 자동으로 unsubscribe 시킴

```js
TakeSubscriber.prototype._next = function (value) {
    var total = this.total;
    var count = ++this.count;
    if (count <= total) {
        this.destination.next(value);
        if (count === total) {
            this.destination.complete();
            this.unsubscribe();
        }
    }
};
```

### 4. Scheduler의 차이
Rxjs가 scheduler를 기본값으로 제시함.
setImmediate이 지원되지 않는 환경에서는, 다른 스펙으로 기능을 구현   
https://github.com/ReactiveX/rxjs/blob/master/src/util/Immediate.ts#L22-L57  
예) window.postMessage, MessageChannel, setTimeout(fn, 0)

#### 1. null : 동기. `기본 스케줄러`
 - 유한하고, 작은 수의 메세지인 경우.  
 - rxjs4에서는 `Immediate Scheduler`

#### 2. Rx.Scheduler.async : 비동기. setTimeout을 사용하지 않고, setInterval을 사용함.
 - 예) bufferTime, debounceTime, delay, auditTime, sampleTime, throttleTime, timeInterval, timeout, timeoutWith, windowTime

> setTimeout으로 interval을 구현하는 경우, delay가 발생할수 있음.   
delay값이 변경되지 않은 이상 기존 setInterval을 그대로 재활용함.
https://github.com/ReactiveX/rxjs/blob/master/src/scheduler/AsyncAction.ts#L40-L58

#### 3. Rx.Scheduler.asap : 비동기.
 - rxjs4에서는 `Default Scheduler`
 - setImmediate을 사용함.  

#### 4. Rx.Scheduler.queue : 비동기.
 - 데이터 크기가 크거나, 무한 개의 메시지인 경우
 - delay가 있을 경우에는 AsyncScheduler와 동일.
 - 차이가 있다면, close된 상태에서도 데이터를 전달해줌 (?)
 - rxjs4에서는 `CurrentThread Scheduler`


### 5.error가 발생한 다음 이후의 item을 다시 받을수 있는 방법이 있는가?
 - 기본적으로 에러가 발생하면, unsubscribe 처리함.
   - https://github.com/ReactiveX/rxjs/blob/master/src/Observable.ts#L141-L142
 - onErrorResumeNext operator를 이용하면 가능함.
```js
var source = Rx.Observable.throw(new Error())
    .onErrorResumeNext(Rx.Observable.of(42));

var subscription = source.subscribe(
    function (x) {
        console.log('Next: ' + x);
    },
    function (err) {
        console.log('Error: ' + err);
    },
    function () {
        console.log('Completed');
    });
```



### 6. 아이템이 [1,2, err, 3,4 ] 일때, 3,4를 다시 받을수 있는 방법은?
 - ???