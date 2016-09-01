introduce Observable pipeline, a technique to chain Observable operators and pass state between them
use the pipeline to build programs without relying on external state or side effects, by encapsulating all your logic and state inside the Observables themselves

## Purity and the Observable Pipeline ##
* Observable Pipeline
a group of operators chained together, where each one takes an Observable as input and returns an Observable as output
To avoid  external state, the operators in a pipeline should always use pure functions. 
```
Rx.Observable 
  .from(1, 2, 3, 4, 5, 6, 7, 8) 
  .filter(function(val) { return val % 2; }) 
  .map(function(val) { return val * 10; })
```
* Pure functions
 always return the same output given the same input

## Avoiding External State ##