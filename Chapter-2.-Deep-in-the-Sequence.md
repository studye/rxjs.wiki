# Chapter 2 - Deep in the Sequence

### `Observable`은 `transform`, `combine`, `query`할 수 있는 이벤트의 흐름(stream)이다.
```javascript
Observable.operator.operator......subscribe(Observer);
ㄴ...Observable.transform.combine.query...ㅗ Oberver ㅗ
```
전통적인 `Callback` 방식의 프로그램에서 Ajax호출 결과를 success callback에서 받아서 원하는 값을 골라 꺼내서 처리하는 방식이라면 Rx는 Ajax호출 Observable에서 응답 Observable을 원하는 내용으로 `query`하여 `onNext`에서는 의도된 처리만 하는 방식이라 볼 수 있다.




## Visualizing Observables
지난 시간 손찬욱님이 소개하신 [Rx Marble](http://rxmarbles.com/) 페이지를 참조

그외 API는 github에 markdown으로 잘 문서화 되어있음. [see](https://github.com/Reactive-Extensions/RxJS/tree/master/doc#reactive-extensions-class-library)

[rxjs playground](http://jaredforsyth.com/rxvision/examples/playground/)




## Basic Sequence Operators

### Observable 생성계열 (`Rx.Observable.operator`로 사용)
* range: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/range.md)
* interval: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/interval.md)

### Observable Combine 계열
* merge: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/merge.md) / [marble](http://rxmarbles.com/#merge)

### Observable transform 계열
* map: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/select.md) / [marble](http://rxmarbles.com/#map)
* filter: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/where.md) / [marble](http://rxmarbles.com/#filter)
* reduce: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/reduce.md) / [marble](http://rxmarbles.com/#reduce)
* first: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/first.md) / [marble](http://rxmarbles.com/#first)
* average: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/average.md) / [marble](http://rxmarbles.com/#average)
* sum: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/sum.md) / [marble](http://rxmarbles.com/#sum)
* count: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/count.md) / [marble](http://rxmarbles.com/#count)
* flatMap: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/selectmany.md)

### 예제
1.  1 ~ 5의 숫자 중 짝수 출력
```javascript
let src = Rx.Observable.range(1, 5);
let even = src.filter(v => v % 2 === 0);
even.subscribe(console.log);
```

1.  값 조작
```javascript
//let src = Rx.Observable.range(1, 5),
//    double = Rx.Observable.prototype.map(n => 2*n);
// operator를 변수로 저장했다가 여러 곳에 재활용할 수 있는 방법은 못 찾았음.
//double.apply(src).subscribe(console.log);

let src = Rx.Observable.range(1, 5),
    //하지만 이렇게 오퍼레이터에 인자로 사용할 함수를 변수로는 사용할 수 있다.
    double = n => 2*n;
   
src.map(double).subscribe(console.log);

//일반적으로는 아래와 같이 Observable에 종속된 오퍼레이터 체인 전체를 변수로 쓰는 듯
let src = Rx.Observable.range(1, 5),
    double = src.map(n => 2*n);
   
double.subscribe(console.log);
```

1.  reduce 계열은 sequence를 단일 값으로 변환한다
```javascript
let src = Rx.Observable.range(1, 5),
    sum = src.reduce((acc, x) => acc + x, 0);
   
sum.subscribe(console.log);
```


1.  평균 값 출력
```javascript
let avg = Rx.Observable.range(1, 5)
            .reduce(function(pStat, v){return {sum: pStat.sum + v, count: ++pStat.count};}, {sum:0, count:0})
            //이미 reduce에서 sequence가 단일 값으로 변경되었으니
            .map(lastStatus => lastStatus.sum / lastStatus.count);
//근데 이 operator의 파이프 라인이 Observable에 종속되어 저장되어야만 하나? apply도 안먹고?            
avg.subscribe(x => console.log('평균값은: ' + x))


//v2
//뭔가 reduce를 사용해서 side effect없이 내부적으로 관리되는 변수를 사용했지만,
//그나마도 안써볼려고 하다가 망해버린 코드
let src = Rx.Observable.range(1, 5),
    sumV = src.sum(),
    countV = src.count();
    
sumV.subscribe(console.log);
countV.subscribe(console.log);

Rx.Observable.merge(countV, sumV).reduce((p, c) => c / p, 1).subscribe(console.log)
```

1.  timer와 merge
```javascript
let t1 = Rx.Observable.interval(200).map(i => 'T1: ' + i),
    t2 = Rx.Observable.interval(100).map(i => 'T2: ' + i);
    
//merge 를 사용해 두개의 Observable을 하나의 Observable로 만듬
//이 때, 새로운 Observable은 flat 한 sequence가 됨 (합쳐지기 전의 것을 구분하기 어려움)
Rx.Observable.merge(t1, t2).subscribe(console.log);
```

## Cancelling Sequences
위의 인터벌 예제나 평균값 예제를 하다 보면, reduce계열은 sequence의 complete이 있어야 동작을 하고, interval을 멈추지 않으면 통제가 불가능해지는 등의 문제가 발생함을 알 수 있다. 따라서 이를 `cancel`할 방법이 필요하다. Promise, callback 방식과는 달리 흐름제어 방식의 접근법이기 때문에 cancelling이 더욱 중요한데, 마치 장점인 것 처럼 써 놓았더라.

### 명시적 취소
`Observable`에 `subscribe`를 하는 순간 `disposable` 객체가 반환된다. 이 객체에 `dispose` 메소드를 호출하여 이 `subscription`을 취소할 수 있다. `Observable`을 멈추는 것이 아닌 `Observer`의 구독을 멈추는 것임에 주의. 
#### 예제
```javascript
let counter = Rx.Observable.interval(1000),
    subscription1 = counter.subscribe(i => console.log('S1: ' + i)),
    subscription2 = counter.subscribe(i => console.log('S2: ' + i));
    
setTimeout(() => { console.log('Cancelling subscription2!');
                   subscription2.dispose(); }, 3000);
```

### 묵시적 취소
`range`, `take` 같은 오퍼레이터는 주어진 조건이 충족되면 자동으로 자신을 구독하는 Observer 들의 구독을 취소해준다. `withLatestFrom`, `flatMapLatest` 같은 오퍼레이터들의 경우, 여러 Observable들을 다루고 있으므로 알아서 구독취소를 해준다.

Observer 내부에서 취소할 수는 없으니 똘똘하게 사용할 것.

### 여타 API를 wrap하여 사용하는 경우
cancel 동작을 제공하지 않는 promise 등을 cancel 하고 싶은 경우, `Rx.Observable`로 wrapping 하여 cancel 할 수 있다. 다만 이 때 취소되는 것은 `Observer`의 구독이지 `Observable`의 흐름/동작이 아님에 주의하자.

```javascript
let p = new Promise(function(resolve, reject){setTimeout(resolve, 2000);});

p.then(function(){console.log('Potential side effect!');});

// 다양한 래퍼 구비!
let subscription = Rx.Observable.fromPromise(p).subscribe(function(msg) {
console.log('Observable resolved');});

//subscription.dispose();
```

##Handling Errors
전통적인 동기적 try/catch 방식은 비동기적 환경에서 사용할 수없기 때문에 callback에서는 error 객체를 전달하는 방식을 사용한다. Rxjs에서는 `Observable`에서 에러를 처리하는 방식을 취한다. 즉, `onError` 핸들러를 사용하는 것인데, 뭐가 그리 잘난 건지 모르겠다. 즉 `ajax`콜을 사용할 때, `jQuery`에서도 정상응답에 대해서 `dataFilter` 같은 거 써서 error로 처리할 수 있는데.
```javascript
//json형식의 string 어레이를 받아 이를 Observable로 만드는 함수
function getJSON(arr) {
    return Rx.Observable.from(arr).map(str => JSON.parse(str));
}

let jsonarray = ['{"1": 1, "2": 2}', '{"success: true}'/*error input*/, '{"enabled": true}'];

getJSON(jsonarray).subscribe(json => console.log('Parsed JSON: ', json),
                             err => console.log(err.message),
                             () => console.log('complete'));
```
위를 실행해보면 에러는 잡히지만, 다음 정상 데이터도 처리하지 못하고, 컴플릿도 되지 않음을 알 수 있다. 기본적인 Observer의 onError핸들러를 사용하는 경우, error 발생시 Observable은 onError 핸들러를 호출하고 흐름을 멈춘다. 따라서, onNext도 onComplete도 불리지 않는다. 이 점이 dispose를 하여 cancel하는 것과 크게 다르다. 에러발생을 하더라도 계속 동작을 진행시키려면, `catch` 오퍼레이터를 사용한다. 이는 중간에 Observable내에서 Error Observable을 새로 발생시키고 기존의 Observable은 계속 흐르게 둔다.
```javascript
//json형식의 string 어레이를 받아 이를 Observable로 만드는 함수
function getJSON(arr) {
    return Rx.Observable.from(arr).map(str => JSON.parse(str));
}

let jsonarray = ['{"1": 1, "2": 2}', '{"success: true}'/*error input*/, '{"enabled": true}'];

getJSON(jsonarray).catch(Rx.Observable.return({error: 'JSON parsing error'}))
                  .subscribe(json => console.log('Parsed JSON: ', json),
                             err => console.log(err.message),
                             () => console.log('complete'));
```
실행시켜보면 complete이 발생하지만 error이후의 onNext는 불리지 않는 것을 볼 수 있다. (-_-ㅗ)
* catch: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/catchproto.md)

* return: [API](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/return.md)

이는 return 이 단하나의 엘리먼트를 반환하는 Observable을 반환하여, 기존의 getJSON의 Observable을 에러 발생시에 대체하고 끝내기 때문인 것으로 보인다. 따라서 에러가 발생해도 onComplete 뿐 아니라 onNext를 사용하고 싶을 때는 새로운 오버레이터가 필요하다.
### retry operator
```javascript
//json형식의 string 어레이를 받아 이를 Observable로 만드는 함수
function getJSON(arr) {
    return Rx.Observable.from(arr).map(str => JSON.parse(str));
}

let jsonarray = ['{"1": 1, "2": 2}', '{"success: true}'/*error input*/, '{"enabled": true}'];

getJSON(jsonarray).catch(Rx.Observable.return({error: 'JSON parsing error'}))
                  .subscribe(json => console.log('Parsed JSON: ', json),
                             err => console.log(err.message),
                             () => console.log('complete'));
```
위 코드를 실행시키면 브라우저가 뻗는다. 데이터가 끝나던 말던 무한반복으로 Observer가 에러 발생할 때마다 값을 처음부터 읽기 때문이다. (ㅗ-_-ㅗ) 따라서 retry안에 재실행할 횟수를 인자로 넘겨주는 게 보통이다. retry가 sequence의 처음부터 접근하는 방식 때문에, 위와 같은 케이스에서는 사용하지 못하고 일반적으로 하던대로 Rxjs 와 상관 없는 try/catch나 에러 핸들링을 해야 한다.

```javascript
//json형식의 string 어레이를 받아 이를 Observable로 만드는 함수
function getJSON(arr) {
    return Rx.Observable.from(arr).map(
         function(str) {
             try{
                 return JSON.parse(str);
             } catch(err) {
                 return {err: 'json parse error'};
             }
         });
};

let jsonarray = ['{"1": 1, "2": 2}', '{"success: true}'/*error input*/, '{"enabled": true}'];

getJSON(jsonarray).catch(Rx.Observable.return({error: 'JSON parsing error'}))
                  .subscribe(json => console.log('Parsed JSON: ', json),
                             err => console.log(err.message),
                             () => console.log('completed'));
```
그래서 책의 예제는 ajax call에 대한 retry를 보여주고 있다.