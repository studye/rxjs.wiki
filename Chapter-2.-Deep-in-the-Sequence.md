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

