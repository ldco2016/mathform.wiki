I am going to rewrite this logic using an RxJS Operator. This is an operator I have not used before.

How does this new operator behave?

```javascript
const { interval } = Rx;
const { scan } = RxOperators;
```

`interval` is an operator that produces a pre-configured Observable. I can call `interval()` and pass in some number of milliseconds:

```javascript
const { interval } = Rx;
const { scan } = RxOperators;

interval(1000)
```
The Observable created by this is going to emit a starting value of zero and an additional value once every second. Everytime it emits a value that starting value of zero will be incremented by 1 like so:
