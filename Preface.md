어쩌구 저쩌구...

Javascript 의 비동기 처리 방식 3가지와 단점들.  

1. Callback Functions
  * Callback hell.
  * Callbacks can run more than once.
  * Callbacks change error semantics.
  * Concurrency gets increasingly complicated.
    * `개인적으로 가장 큰 단점 같음. ( 위에 3개는 그냥 그냥 )`
2. Promises
  * They only ever yield a single value.
3. Event Emitters
  * Events force side effects.
  * Events are not first-class values.
  * It is easy to miss events if we start listening too late.

### 그리고 이러한 모든 문제를 해결해 줄 RxJS.