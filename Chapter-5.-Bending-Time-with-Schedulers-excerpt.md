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
- Immediate Scheduler 는 Observable 로부터 알림을 동기적으로 발생시킨다 (emits notifications synchronously).
- 스레드를 블럭하며 즉시 실행된다
- Rx.Observable.range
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
#### Current Thread Scheduler


## Scheduling for Animations

description

## Testing with Schedulers

