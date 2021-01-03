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

<img width="1444" alt="Screen Shot 2021-01-03 at 8 01 31 AM" src="https://user-images.githubusercontent.com/13081018/103480448-0ccd1000-4d9a-11eb-8abb-33487076c0af.png">

Thats how `interval` works. Lets now take a look at how `scan` works:

```javascript
const { interval } = Rx;
const { scan } = RxOperators;

interval(1000).pipe(
	scan(() => {
    
  })
)
```
`scan` gets called with two arguments, an arrow function that gets called many times and then a starting argument or starting value passed in as a second argument like so:

```javascript
const { interval } = Rx;
const { scan } = RxOperators;

interval(1000).pipe(
	scan(() => {
    
  }, 0)
)
```
The default value of `0` is known as an accumulator or `acc` for short:

```javascript
const { interval } = Rx;
const { scan } = RxOperators;

interval(1000).pipe(
	scan((acc, ) => {
    
  }, 0)
)
```
The next value is what is currently flowing through the pipe simply called `value`:

```javascript
const { interval } = Rx;
const { scan } = RxOperators;

interval(1000).pipe(
	scan((acc, value) => {
    return acc + value;
  }, 0)
)
```
This will instantly flow through any `pipe` and come out the other end through any subscription. Additionally, whatever `value` is returned is going to be used as the accumulator argument the next time this thing is executed. So if I visualize this:


