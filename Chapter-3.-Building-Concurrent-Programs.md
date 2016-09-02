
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
전역 변수를 여러 subscriber에서 공유하는 것은 이렇게 오류의 가능성이 높아지고, 
오류를 감지하기도 어렵게 만든다. pipeline 안에 가급적이면 많은 정보를 encapsulate 해야한다.
다음 코드를 보자.
```

```
