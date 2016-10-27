## FAQ

### 1. Observable은 이벤트를 어떻게 관리하는가? 하나만 사용하고 delegate하는가?
- subscribe 시점에 addEventListener. delegate은 사용자가 처리해야함.  
 delegate 사용예 - https://codepen.io/subhaze/pen/redWYy?editors=1010


### 2. 자원 해제에 대한 궁금증
#### Observabel.fromEvent
- subscribe할때, addEventListener unsubscribe할때, removeEventListener
- subscription의 closed가 true되면 unsubscribe 상태임

---------------------

### 1. 자원 해제에 대한 궁금증
 - subscribe를 다 제거(dispose)하면 observable은 **정말로** 멈추는가?
 - AsyncSubject는 언제 메모리 해제하는가?
 - Observeable operator를 막 쌓을때, subscribe 하기 전까지 추가한 operator는 쌓여 있는가? 실제로, operator를 많이 써도 상관 없는가?
 - 타이머도 여러개 쓰는데 하나인가?

### 2. Rx.Observable.interval(100).subscribe(x=>//sync call 같이 오래걸리는 일) 을 할 경우는 어떻게 하는가?
 - AsyncScheduler와 같이 Scheduler를 바꿔라!. 자세한것은 `지한`이가...

### 3. error가 발생한 다음 이후의 item을 다시 받을수 있는 방법이 있는가?
 - 아이템이 [1,2, err, 3,4 ] 일때, 3,4를 다시 받을수 있는 방법은?

### 4. publish 와 share는 정말 같은것인가? 

