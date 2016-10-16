[RxJS playground](http://jsbin.com/xeweluzeso/edit?js,console)

## Using Schedulers
RxJS의 각 연산자(operator)들은 내부적으로 하나의 스케쥴러를 사용한다.
- `Rx.Scheduler.currentThread`: 지정한 작업을 현재 작업이 끝나면 수행하도록 한다. 동기적 수행
- `Rx.Scheduler.default`: 비동기적 수행

```javascript
var timeStart = Date.now();
Rx.Observable.from(arr, null, null, Rx.Scheduler.currentThread).subscribe(
function onNext() {},
function onError() {},
function onCompleted() {
   console.log('Total time: ' + (Date.now() - timeStart) + 'ms');
});
// Total time: 6ms
```

```javascript
var timeStart = Date.now();
Rx.Observable.from(arr, null, null, Rx.Scheduler.default).subscribe(
function onNext() {},
function onError() {},
function onCompleted() {
   console.log('Total time: ' + (Date.now() - timeStart) + 'ms');
});
// Total time: 5337ms
```
### observeOn and subscribeOn
`observeOn()`과 `subscribeOn()`는 인자로 제공한 스케쥴러를 사용하는 `Observable` 인스턴스의 사본을 반환하는 연산자다.
용법의 차이에 대해서는 참조문서 [subscribeOn과 observeOn의 차이](http://qiita.com/hironytic/items/4da0d22f12aacf09883d)를 아래 인용하여 대신합니다.

#### 둘 다 사용하지 않는 경우
Rx.Observable.create에 넘기는 것은 subscribe된 때에 실행하는 처리입니다. observable2.subscribe 호출에서 이 처리가 불리고 있는 것으로 나타납니다. 또 그 처리에서 observer의 onNext나 onCompleted를 호출하면 그 가운데 observable2.subscribe에게 건넨 함수가 호출되고 있는것도 알 수 있습니다.
```javascript
const observable1 = Rx.Observable.create(observer => {
  console.log("[A] before onNext(1)");      // (2)
  observer.onNext(1);
  console.log("[A] after onNext(1)");       // (4)

  console.log("[B] before onNext(2)");      // (5)
  observer.onNext(2);
  console.log("[B] after onNext(2)");       // (7)

  console.log("[C] before onCompleted()");  // (8)
  observer.onCompleted();
  console.log("[C] after onCompleted()");   // (10)
})

const observable2 = observable1

console.log("[D] before subscribe()");      // (1)
observable2
  .subscribe(value => {
    console.log("[E] next: " + value);      // (3), (6)
  }, error => {
    console.log("[E] error: " + error);
  }, () => {
    console.log("[E] completed");           // (9)
  })
console.log("[D] after subscribe()");       // (11)

/* 결과:
[D] before subscribe()
[A] before onNext(1)
[E] next: 1
[A] after onNext(1)
[B] before onNext(2)
[E] next: 2
[B] after onNext(2)
[C] before onCompleted()
[E] completed
[C] after onCompleted()
[D] after subscribe()
*/
```

#### subscribeOn을 사용한 경우
subscribeOn 하면서 subscribe 호출 자체는 곧 돌아와서, 그 "다음의 타이밍"로 Rx.Observable.create에게 건넨 처리가 실행되고 있습니다. 결과적으로 observable2.subscribe에게 건넨 함수도 같은 타이밍으로 불리는데, 이는 Rx.Observable.create에게 건넨 처리 안에서 단순히 onNext등을 불러내기 때문일 것입니다. onNext 호출을 다른 타이밍으로 수행하게 하면 그렇지 않을 것입니다. 즉, subscribeOn는 subscribe된 때에 실행하는 처리의 스케쥴러를 변경합니다.
```javascript
const observable1 = Rx.Observable.create(observer => {
  console.log("[A] before onNext(1)");      // (3)
  observer.onNext(1);
  console.log("[A] after onNext(1)");       // (5)

  console.log("[B] before onNext(2)");      // (6)
  observer.onNext(2);
  console.log("[B] after onNext(2)");       // (8)

  console.log("[C] before onCompleted()");  // (9)
  observer.onCompleted();
  console.log("[C] after onCompleted()");   // (11)
})

const observable2 = observable1
  .subscribeOn(Rx.Scheduler.async)

console.log("[D] before subscribe()");      // (1)
observable2
  .subscribe(value => {
    console.log("[E] next: " + value);      // (4), (7)
  }, error => {
    console.log("[E] error: " + error);
  }, () => {
    console.log("[E] completed");           // (10)
  })
console.log("[D] after subscribe()");       // (2)
/* 결과
[D] before subscribe()
[D] after subscribe()
[A] before onNext(1)
[E] next: 1
[A] after onNext(1)
[B] before onNext(2)
[E] next: 2
[B] after onNext(2)
[C] before onCompleted()
[E] completed
[C] after onCompleted()
*/
```

#### observeOn을 사용한 경우
subscribe 된 때에 실행하는 처리는 observable2.subscribe 속에서 호출되어 있으나, onNext나 onCompleted는 곧 돌아오고 observable2.subscribe에게 건넨 함수가 "다음의 타이밍"에서 실행되고 있습니다. 즉, observeOn는 onNext등의 이벤트가 발생한 뒤의 처리(= observeOn를 낀 이후의 처리)를 지정한 스케쥴러에서 실행한다는 것입니다.

```javascript
const observable1 = Rx.Observable.create(observer => {
  console.log("[A] before onNext(1)");      // (2)
  observer.onNext(1);
  console.log("[A] after onNext(1)");       // (3)

  console.log("[B] before onNext(2)");      // (4)
  observer.onNext(2);
  console.log("[B] after onNext(2)");       // (5)

  console.log("[C] before onCompleted()");  // (6)
  observer.onCompleted();
  console.log("[C] after onCompleted()");   // (7)
})

const observable2 = observable1
  .observeOn(Rx.Scheduler.async)

console.log("[D] before subscribe()");      // (1)
observable2
  .subscribe(value => {
    console.log("[E] next: " + value);      // (9), (10)
  }, error => {
    console.log("[E] error: " + error);
  }, () => {
    console.log("[E] completed");           // (11)
  })
console.log("[D] after subscribe()");       // (8)

/* 결과
[D] before subscribe()
[A] before onNext(1)
[A] after onNext(1)
[B] before onNext(2)
[B] after onNext(2)
[C] before onCompleted()
[C] after onCompleted()
[D] after subscribe()
[E] next: 1
[E] next: 2
[E] completed
*/
```

#### 정리하면
- subscribeOn: subscribe시의 처리, 즉 이벤트를 발생시키는 처리의 실행 스케쥴러를 지정한다. subscribeOn 쓰더라도 거기에서 지정한 스케쥴러-에서 subscribe에게 건넨 함수가 실행될지는 모른다.(그것을 지정하는 것은 아니다)
- observeOn: 그 이후의 이벤트의 전파 처리 (운영자의 처리와 subscribe에게 건넨 함수의 처리)을 실행한 스케쥴러를 지정한다. observeOn쓰더라도 이벤트를 발생시키는 처리 자체의 실행 스케쥴러를 바꿀 수 없다.

### Basic Rx Schedulers
#### Immediate Scheduler
- 알림을 동기적으로 발생시킨다. 스레드를 블럭하며 즉시 실행된다
- **어떨때 사용하면 좋을까?** 
  - 예상 가능하며, 각 알림마다 비싸지 않은 작업을 수행할 때. 
  - 마지막에 onCompleted 를 불러줄 필요가 있을 때.
- 예제코드 [테스트](http://jsbin.com/dobiwumomi/1/edit?js,console)
```javascript
console.log('Before subscription');
Rx.Observable.range(1, 5)
.do(function(a) {
console.log('Processing value', a);
})
.map(function(value) { return value * value; })
.subscribe(function(value) { console.log('Emitted', value); });
console.log('After subscription');
/* 결과:
Before subscription
Processing value 1
Emitted 1
Processing value 2
Emitted 4
Processing value 3
Emitted 9
Processing value 4
Emitted 16
Processing value 5
Emitted 25
After subscription
*/
```

#### Default Scheduler
- 작업을 비동기적으로 수행한다. 작업을 순차적으로 만들기 위해 setTimeout 을 0ms delay로 실행하는 것과 대충 비슷.
- **어떨때 사용하면 좋을까?** 
  - 이벤트 루프를 블럭하지 않으므로 비동기 요청과 같이 시간에 연관되는 작업을 수행할 때 사용하면 좋다. 
  - 이것은 (영원히 일어나지 않을) 새 알림을 기다리는 동안 프로그램을 블럭하지 않으므로, 종결(complete)되지 않는 경우여야 한다.
- 예제 코드 [테스트](http://jsbin.com/qodezoqayu/1/edit?js,console)
```javascript
console.log('Before subscription');
Rx.Observable.range(1, 5)
.do(function(value) {
console.log('Processing value', value);
})
.observeOn(Rx.Scheduler.default)
.map(function(value) { return value * value; })
.subscribe(function(value) { console.log('Emitted', value); });
console.log('After subscription');

/* 결과
Before subscription
Processing value 1
Processing value 2
Processing value 3
Processing value 4
Processing value 5
After subscription
Emitted 1
Emitted 4
Emitted 9
Emitted 16
Emitted 25
*/
```
#### Current Thread Scheduler
- Immediate 스케쥴러처럼 동기적이지만 재귀적 동작에 사용된다. 
- 각 액션이 즉시 수행되지 않고 Queue에 쌓았다 실행한다.
- 아래 예제 코드는 무한루프에 빠진다.
```javascript
// Be careful: the code below will freeze your environment!
Rx.Observable.return(10).repeat().take(1)
.subscribe(function(value) {
  console.log(value);
});
/* 결과: Too much recursion error */
```
- 위 예제 코드는 아래와 같이 currentScheduler 로 고칠 수 있다
```javascript
Rx.Observable.return(10, Rx.Scheduler.currentThread).repeat().take(1)
.subscribe(function(value) {
  console.log(value);
});
/* 결과: 10 */
```
- **어떨때 사용하면 좋을까?** 
  - `repeat`와 같이 재귀적 연산자와 관련될 때 사용하면 좋다
  - 내재적 연산자(nested operators)를 포함하는 반복(iterations)

#### Bonus. 각 메소드의 기본 스케쥴러
[`rxjs.all.js`](https://github.com/Reactive-Extensions/RxJS/blob/master/dist/rx.all.js) 에서 `isScheduler(scheduler) ||`로 검색
##### Immediate
`toObservable` `empty` `just` `throw` `manySelect` 
##### CurrentThread
`from` `fromArray` `generate` `observableOf` `range` `repeat` `expand`
##### Default
`toAsync` `interval` `timer` `delay` `windowTime` `windowTimeOrCount` `timeInterval` `timestamp` `sample` `timeout` `generateWithAbsoluteTime` `generateWithRelativeTime` `delaySubscription` `skipLastWithTime` `takeLastWithTime` `takeLastBufferWithTime` `takeWithTime` `skipWithTime` `skipUntilWithTime` `takeUntilWithTime` `throttle`

## Scheduling for Animations

- canvas 혹은 DOM animation 용으로 requestAnimationFrame 을 사용한다. 
- RxJS 에서도 RAF를 이용한 스케쥴러를 제공한다. `Rx.Scheduler.requestAnimationFrame`

예제코드
```javascript
function animationLoop(scheduler) {
    return Rx.Observable.generate(
        0,
        function() { return true; }, // onNext: Keep generating forever
        function(x) { return x + 1; }, // onError: Increment internal value
        function(x) { return x; }, // onComplete: Value to return on each notification
        Rx.Scheduler.requestAnimationFrame); // Scheduler: Schedule to requestAnimationFrame
}

var StarStream = Rx.Observable.range(1, 250)
    .map(function() {
        return {
            x: parseInt(Math.random() * canvas.width),
            y: parseInt(Math.random() * canvas.height),
            size: Math.random() * 3 + 1
        };
    })
    .toArray()
    .flatMap(function(arr) {
        return animationLoop().map(function() {
            return arr.map(function(star) {
                if (star.y >= canvas.height) {
                    star.y = 0;
                }
                star.y += 3;
                return star;
            });
        });
    });
```

## Testing with Schedulers

- 유닛 테스트 등 개발 편의를 위해 Rx.TestScheduler 를 제공한다.
- 실제 시간이 아닌 가상의 시간이 지난것으로 테스트 해 볼 수 있는 스케쥴러

```javascript
var onNext = Rx.ReactiveTest.onNext;
var onCompleted = Rx.ReactiveTest.onCompleted;
var subscribe = Rx.ReactiveTest.subscribe;
var scheduler = new Rx.TestScheduler();
var quakes = scheduler.createHotObservable(
    onNext(100, { properties: 1 }),
    onNext(300, { properties: 2 }),
    onNext(550, { properties: 3 }),
    onNext(750, { properties: 4 }),
    onNext(1000, { properties: 5 }),
    onCompleted(1100)
);
QUnit.test("Test quake buffering", function(assert) {
    var results = scheduler.startScheduler(function() {
        return quakeBatches(scheduler)
    }, {
        created: 0,
        subscribed: 0,
        disposed: 1200
    });

    var messages = results.messages;

    console.log(results.scheduler === scheduler);

    assert.equal(
        messages[0].toString(),
        onNext(501, [1, 2]).toString()
    );

    assert.equal(
        messages[1].toString(),
        onNext(1001, [3, 4, 5]).toString()
    );

    assert.equal(
        messages[2].toString(),
        onCompleted(1100).toString()
    );
});
```