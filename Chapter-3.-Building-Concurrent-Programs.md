introduce Observable pipeline, a technique to chain Observable operators and pass state between them
use the pipeline to build programs without relying on external state or side effects, by encapsulating all your logic and state inside the Observables themselves

## Observable Pipeline ##
a group of operators chained together, where each one takes an Observable as input and returns an Observable as output
```
Rx.Observable 
  .from(1, 2, 3, 4, 5, 6, 7, 8) 
  .filter(function(val) { return val % 2; }) 
  .map(function(val) { return val * 10; })
```