어쩌구 저쩌구 내용 나오고...

Javascript 의 비동기 처리 방식 3가지와 단점들.  
> 아래 단점에 대해서 각자 생각하는 바가 있으면 적어주면 좋을 듯.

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
### Observable은 Rx의 주요 data type.