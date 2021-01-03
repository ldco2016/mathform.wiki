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

<img width="1438" alt="Screen Shot 2021-01-03 at 8 08 58 AM" src="https://user-images.githubusercontent.com/13081018/103480658-186d0680-4d9b-11eb-81c9-c07a46febff4.png">

So thats how the `scan` operator works, very similar to `reduce()`, but unlike `reduce()` this is going to emit every intermediate value it calculates whereas `reduce()` only emits a value once the original observable has been completed.

Back inside my editor I will import the `scan` operator like so:

```javascript
import { Component, OnInit } from "@angular/core";
import { FormGroup, FormControl } from "@angular/forms";
import { delay, filter, scan } from 'rxjs/operators';
import { MathValidators } from '../math-validators';
```
Inside my `pipe`, right after `delay()` I will add in a call to `scan` like so:

```javascript
ngOnInit() {
    const startTime = new Date();
    let numberSolved = 0;

    this.mathForm.statusChanges.pipe(filter(value => value === 'VALID'), delay(300), scan((acc, value) => {
      return {
        numberSolved: acc.numberSolved + 1,
        startTime: acc.startTime
      };
    }, { numberSolved: 0, startTime: new Date() })).subscribe(() => {
      numberSolved++;
      this.secondsPerSolution = (
        new Date().getTime() - startTime.getTime()
      ) / numberSolved / 1000;

      this.mathForm.setValue({
        a: this.randomNumber(),
        b: this.randomNumber(),
        answer: ''
      });
    });
  }
```
Notice I did not use the `value` at all, its because I dont really care about the `value`, its just a string that says `VALID`, in fact I dont even have to list it out:

```javascript
ngOnInit() {
    const startTime = new Date();
    let numberSolved = 0;

    this.mathForm.statusChanges.pipe(filter(value => value === 'VALID'), delay(300), scan((acc) => {
      return {
        numberSolved: acc.numberSolved + 1,
        startTime: acc.startTime
      };
    }, { numberSolved: 0, startTime: new Date() })).subscribe(() => {
      numberSolved++;
      this.secondsPerSolution = (
        new Date().getTime() - startTime.getTime()
      ) / numberSolved / 1000;

      this.mathForm.setValue({
        a: this.randomNumber(),
        b: this.randomNumber(),
        answer: ''
      });
    });
  }
```
Now this object `{ numberSolved: 0, startTime: new Date() }` will be updated constantly and then eventually flow on down to the `subscribe()` where I can take the value of that object. I can pass in `value` to `subscribe()` or destructure out the two properties I care about:

```javascript
ngOnInit() {
    const startTime = new Date();
    let numberSolved = 0;

    this.mathForm.statusChanges.pipe(filter(value => value === 'VALID'), delay(300), scan((acc) => {
      return {
        numberSolved: acc.numberSolved + 1,
        startTime: acc.startTime
      };
    }, { numberSolved: 0, startTime: new Date() })).subscribe(({ numberSolved, startTime }) => {
      numberSolved++;
      this.secondsPerSolution = (
        new Date().getTime() - startTime.getTime()
      ) / numberSolved / 1000;

      this.mathForm.setValue({
        a: this.randomNumber(),
        b: this.randomNumber(),
        answer: ''
      });
    });
  }
```
Now I dont need to do the incrementer because I have already incremented `numberSolved` back inside of scan like so:

```javascript
ngOnInit() {
    const startTime = new Date();
    let numberSolved = 0;

    this.mathForm.statusChanges.pipe(filter(value => value === 'VALID'), delay(300), scan((acc) => {
      return {
        numberSolved: acc.numberSolved + 1,
        startTime: acc.startTime
      };
    }, { numberSolved: 0, startTime: new Date() })).subscribe(({ numberSolved, startTime }) => {
      this.secondsPerSolution = (
        new Date().getTime() - startTime.getTime()
      ) / numberSolved / 1000;

      this.mathForm.setValue({
        a: this.randomNumber(),
        b: this.randomNumber(),
        answer: ''
      });
    });
  }
```
Everything else is good. I can also delete the two variables I declared at the top of `ngOnInit`:

```javascript
ngOnInit() {
    this.mathForm.statusChanges.pipe(filter(value => value === 'VALID'), delay(300), scan((acc) => {
      return {
        numberSolved: acc.numberSolved + 1,
        startTime: acc.startTime
      };
    }, { numberSolved: 0, startTime: new Date() })).subscribe(({ numberSolved, startTime }) => {
      this.secondsPerSolution = (
        new Date().getTime() - startTime.getTime()
      ) / numberSolved / 1000;

      this.mathForm.setValue({
        a: this.randomNumber(),
        b: this.randomNumber(),
        answer: ''
      });
    });
  }

  randomNumber() {
    return Math.floor(Math.random() * 10);
  }
```





