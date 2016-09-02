
 - encapsulating all your logic and state inside the Observables themselves

## Purity and the Observable Pipeline ##
* Observable Pipeline
  - 연속된 observable operator의 조합
  - 각 operator는 observable를 입력받아 observable을 반환
  - 구현하다보면 전역변수를 쓰고 싶은 유혹이 많은데, 잘 참아야 함
  - 각 operator는 pure function 이어야 함

```
Rx.Observable 
  .from(1, 2, 3, 4, 5, 6, 7, 8) 
  .filter(function(val) { return val % 2; }) 
  .map(function(val) { return val * 10; })
```

* Pure functions
  - input이 같을 때, 항상 똑같은 output을 반환하는 함수

## Avoiding External State ##
```
var evenTicks = 0;
function updateDistance(i) { 
  if (i % 2 === 0) { 
    evenTicks += 1; 
  } 
  return evenTicks; 
}

var ticksObservable = Rx.Observable 
  .interval(1000) 
  .map(updateDistance)

ticksObservable.subscribe(function() { 
  console.log('Subscriber 1 - evenTicks: ' + evenTicks + ' so far'); 
});

ticksObservable.subscribe(function() { 
  console.log('Subscriber 2 - evenTicks: ' + evenTicks + ' so far'); 
});
```
4초 동안 위 소스를 실행하면
```
Subscriber 1 - evenTicks: 1 so far
Subscriber 2 - evenTicks: 2 so far 
Subscriber 1 - evenTicks: 2 so far 
Subscriber 2 - evenTicks: 2 so far 
Subscriber 1 - evenTicks: 3 so far 
Subscriber 2 - evenTicks: 4 so far 
Subscriber 1 - evenTicks: 4 so far 
Subscriber 2 - evenTicks: 4 so far
```
전역 변수를 여러 subscriber에서 공유하는 것은 이렇게 오류의 가능성이 높이고 오류를 감지하기도 어렵게 만든다. pipeline 안에 가급적이면 많은 정보를 encapsulate 해야한다.
다음 코드를 보자.
```
function updateDistance(acc, i) { 
  if (i % 2 === 0) { 
    acc += 1; 
  } 
  return acc; 
}

var ticksObservable = Rx.Observable 
  .interval(1000) 
  .scan(updateDistance, 0);

ticksObservable.subscribe(function(evenTicks) { 
  console.log('Subscriber 1 - evenTicks: ' + evenTicks + ' so far'); 
});

ticksObservable.subscribe(function(evenTicks) { 
  console.log('Subscriber 2 - evenTicks: ' + evenTicks + ' so far'); 
});
```
```
Subscriber 1 - evenTicks: 1 so far
Subscriber 2 - evenTicks: 1 so far 
Subscriber 1 - evenTicks: 1 so far 
Subscriber 2 - evenTicks: 1 so far 
Subscriber 1 - evenTicks: 2 so far 
Subscriber 2 - evenTicks: 2 so far 
Subscriber 1 - evenTicks: 2 so far 
Subscriber 2 - evenTicks: 2 so far
```
누적 `updateDistance` 안으로 count를 넘겨서 사용함으로써 전역변수에 의존하지 않게 구현함.

### Pipelines Are Efficient ###
chaining 된다는 점에서 Observables 과 arrays은 유사해 보이지만 큰 차이가 있음. array는 모든 연산 이후에 새로운 array를 만드는 반면 observable pipeline을 사용하면 모든 연산을 한꺼번에 적용한다? 
```
stringArray // represents an array of 1,000 strings 
  .map(function(str) { 
❶   return str.toUpperCase();
  }) 
  .filter(function(str) {
❷   return /^[A-Z]+$/.test(str); }) 
  .forEach(function(str) {
❸   console.log(str);
  }); 
```
❶ 입력된 문자열을 순회하며 대문자로 된 새로운 문자열을 생성한다.

❷ 대문자 문자열을 순회하며 1000 길이의 배열을 새롭게 만든다.

❸ 필터링된 문자열을 순회하며 콘솔에 결과를 출력한다.

이 문자열 코드를 Observable로 구현하면 아래와 같다. 
```
stringObservable // represents an observable emitting 1,000 strings 
  .map(function(str) { 
    return str.toUpperCase();❶
  }) 
  .filter(function(str) {
  ❷ return /^[A-Z]+$/.test(str); 
  }) 
  .subscribe(function(str) { 
  ❸ console.log(str); 
  });
```
❶ Create an uppercase function that will be applied to each item of the Observable and return an Observable that will emit these new items, whenever an Observer subscribes to it. 

❷ Compose a filter function with the previous uppercase function, and return an Observable that will emit the new items, uppercased and filtered, but only when an Observable is subscribed to it.

 ❸ Trigger the Observable to emit items, going through all of them only once and applying the transformations we defined once per item.