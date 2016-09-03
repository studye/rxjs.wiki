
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
* 전역 변수를 여러 subscriber에서 공유하는 것은 이렇게 오류의 가능성이 높이고 오류를 감지하기도 어렵게 만든다. 
* pipeline 안에 가급적이면 많은 정보를 encapsulate 해야한다. 다음 코드를 보자.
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
* 누적 `updateDistance` 안으로 count를 넘겨서 사용함으로써 전역변수에 의존하지 않게 구현했다.

### Pipelines Are Efficient ###
* chaining 된다는 점에서 Observables 과 arrays은 유사해 보이지만 큰 차이가 있다. 
* array는 모든 연산 이후에 새로운 array를 만들고 다음 연산에서 그 array를 다시 traverse한다. 
* 반면 observable pipeline을 사용하면 모든 연산을 한꺼번에 적용한다. 즉, Observable을 사용한 chaining은 한번한 traverse 된다.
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

위 코드를 Observable로 구현하면 아래와 같다. 
```
stringObservable // represents an observable emitting 1,000 strings 
  .map(function(str) { 
  ❶ return str.toUpperCase();
  }) 
  .filter(function(str) {
  ❷ return /^[A-Z]+$/.test(str); 
  }) 
  .subscribe(function(str) { 
  ❸ console.log(str); 
  });
```
❶ 대문자 변환 함수를 생성하고, 이 함수를 적용할 Observable을 반환한다. 실제 적용은 subscribe에 의해 실행된다.

❷ 대문자만 걸러내는 필터 함수를 생성하고 , 이 함수를 적용할 Observable을 반환한다. 실제 적용은 subscribe에 의해 실행된다.

❸ Observable에 데이터를 꺼내 먼저 정의한 함수들에 차례로 적용한다.


아래와 같이 `take`를 사용하면, 몇 번째 문자까지 순회할지 지정할 수 있다. 여기서 중요한 점은 전체를 순회하지 않고 첫 5 문자에 대해서만 순회를 한다는 점이다. (= 효율적이다, = lazy evaluation)
```
stringObservable // represents an observable emitting 1,000 strings 
  .map(function(str) { 
  ❶ return str.toUpperCase();
  }) 
  .filter(function(str) {
  ❷ return /^[A-Z]+$/.test(str); 
  }) 
  .take(5)
  .subscribe(function(str) { 
  ❸ console.log(str); 
  });
```

### RxJS’s Subject Class  ###
* `Subject`는 Observer 와 Observable 이 동시에 될 수 있는 클래스. 
* Observable에 subscribe할 수 있고, 다른 Observer들이 subscribe하는 대상이 될 수도 있다.

```
var subject = new Rx.Subject(); 
var source = Rx.Observable.interval(300) 
  .map(function(v) { return 'Interval message #' + v; })  
  .take(5);

source.subscribe(subject);

var subscription = subject.subscribe( 
  function onNext(x) { console.log('onNext: ' + x); }, 
  function onError(e) { console.log('onError: ' + e.message); }, 
  function onCompleted() { console.log('onCompleted'); } 
);

subject.onNext('Our message #1'); 
subject.onNext('Our message #2');

setTimeout(function() {  
  subject.onCompleted(); 
}, 1000);

```

결과는
```
onNext: Our message #1
onNext: Our message #2 
onNext: Interval message #0 
onNext: Interval message #1 
onNext: Interval message #2 
onCompleted
```

* `Subject` 클래스는 다른 구체화된 클래스들의 베이스 클레스를 제공한다.
* `AsyncSubject`, `ReplaySubject`, and `BehaviorSubject`.

### AsyncSubject   ###
*`AsyncSubject`는 시퀀스가 완료된 경우에 마지막 값만을 반환한다. 
* 이 값은 캐싱되어, 이후에 subscribe하는 모든 Observer에 즉각 값을 반환한다. 
* Ajax 통신과 같이 단순 값을 반환하는 경우에 유용하다.

```
var delayedRange = Rx.Observable.range(0, 5).delay(1000); 
var subject = new Rx.AsyncSubject();

delayedRange.subscribe(subject);

subject.subscribe( 
  function onNext(item) { console.log('Value:', item); }, 
  function onError(err) { console.log('Error:', err); }, 
  function onCompleted() { console.log('Completed.'); } 
);
```

* 실행한지 1초 후에 delayedRange는 0 ~ 4에 해당하는 값을 emit 한다. 
* 그 다음에 `AsyncSubject`를 만들어 delayedRange에 subscribe한다. 결과는 다음과 같다.

```
Value: 4
Completed
```

다른 예시를 보자. 
```
function getProducts(url) { 
  var subject;
  return Rx.Observable.create(function(observer) { ❶
    if (!subject) { 
      subject = new Rx.AsyncSubject(); 
      Rx.DOM.get(url).subscribe(subject); ❷
    } return subject.subscribe(observer); ❸
  }); 
}

var products = getProducts('/products');❹ 
// Will trigger request and receive the response when read 
products.subscribe(❺ 
  function onNext(result) { console.log('Result 1:', result.response); },  
  function onError(error) { console.log('ERROR', error); } 
);

// Will receive the result immediately because it's cached 
setTimeout(function() {❻ 
  products.subscribe( 
    function onNext(result) { console.log('Result 2:', result.response); }, 
    function onError(error) { console.log('ERROR', error); } );
}, 5000);
```

❶ getProducts returns an Observable sequence. We create it here. 

❷ If we haven’t created an AsyncSubject yet, we create it and subscribe it to the Observable that Rx.DOM.Request.get(url) returns. 

❸ We subscribe the Observer to the AsyncSubject. Every time an Observer subscribes to the Observable, it will actually be subscribed to the AsyncSubject, which is acting as a proxy between the Observable retrieving the URL and the Observers. 

❹ We create the Observable that retrieves the URL "products" and store it in the products variable. 

❺ This is the first subscription and will kick off the URL retrieval and log the results when the URL is retrieved. 

❻ This is the second subscription, which runs five seconds after the first one. Since at that time the URL has already been retrieved, there’s no need for another network request. It will receive the result of the request immediately because it is already stored in the AsyncSubject subject.

여기서 주의할 접은 `AsyncSubject`는 마지막 값을 캐싱하기 때문에, 이후에 요청되는 값은 추가적인 네트워크 사용없이 사용이 가능하다.


### BehaviorSubject ###
* Observer 가 `BehaviorSubject`에 subscribe 하게 되면, 가장 나중에 emit된 값을 받고 이어서 그 다음 값들을 받아온다.
* `BehaviorSubject`는 반드시 초기값이 있어야 한다. Constructor에 초기값을 정의한다.
* 예를 들어, 우리가 원격의 파일을 받아서 HTML에 쓰고자 할 때, 원격의 리소스가 도착하기 전에 placeholder text를 표시하고 싶다고 하자. 이럴 때 `BehaviorSubject`를 사용할 수 있다.
```
var subject = new Rx.BehaviorSubject('Waiting for content');
subject.subscribe( function(result) { 
  document.body.textContent = result.response || result; 
}, function(err) { 
  document.body.textContent = 'There was an error retrieving content'; 
} );

Rx.DOM.get('/remote/content').subscribe(subject);
```

### ReplaySubject  ###
* `ReplaySubject`는 입력받는 값을 캐싱하고, 나중에 추가되는 Observer에 다시 emit을 한다.
* `ASyngSubject`와는 다르게 모든 작업이 완료되어야 이 값을 받을 수 있는 건 아니다.
![default](https://cloud.githubusercontent.com/assets/877691/18224001/db596e14-7202-11e6-9663-242f83cad600.PNG)

* Observer 추가 시점에 상관없이 처음부터 받은 모든 값을 처리해야 할 때, `ReplaySubject`이 유용하다. 
* 다만, 과거의 모든 데이터를 캐싱하기 때문에 메모리를 많이 사용한다. 
* 아래와 같이 생성자에 파라미터를 통해 캐싱의 크기를 조절할 수 있다.

```
var subject = new Rx.ReplaySubject(2); // Buffer size of 2

subject.onNext(1); 
subject.onNext(2); 
subject.onNext(3);

subject.subscribe(function(n) { 
  console.log('Received value:', n); 
});

```
결과는,
```
Received value: 2
Received value: 3
```

* 생성자에 두번 째 파라미터는 캐싱을 할 시간을 정의할 수 있다. 
* 아래 예제는 지난 200ms 까지의 데이터만 캐싱을 하는 예시를 보여준다.
```
var subject = new Rx.ReplaySubject(null, 200); // Buffer size of 200ms
setTimeout(function() { subject.onNext(1); }, 100); 
setTimeout(function() { subject.onNext(2); }, 200); 
setTimeout(function() { subject.onNext(3); }, 300); 
setTimeout(function() { 
  subject.subscribe(function(n) { 
    console.log('Received value:', n); 
  });
  subject.onNext(4); 
}, 350);
```

* `Subject`들은 매우 강력한 기능을 내포하고 있어서 많은 시간을 아껴준다. 캐싱이나 반복이 매우 쉬워진다.


### Spaceship Reactive! ###
![2](https://cloud.githubusercontent.com/assets/877691/18224003/e6820b20-7202-11e6-8ce7-77bfdc71e4ea.PNG)
