<img width="342" alt="Screen Shot 2021-01-01 at 8 54 36 PM" src="https://user-images.githubusercontent.com/13081018/103449848-9fbf5a80-4c73-11eb-933e-d9a653ffc3ef.png">

I am now able to reset the equation here, but I never see the final answer inside the input at all. This is how I fixed it up.

At the top of `equation.component.ts` I imported an operator called `delay` from RxJS Operators like so:

```javascript
import { Component, OnInit } from "@angular/core";
import { FormGroup, FormControl } from "@angular/forms";
import { delay } from 'rxjs/operators';
import { MathValidators } from '../math-validators';
```
How do we use the `delay` operator?

Right after `statusChanges` I chained on a `pipe()` statement like so:

```javascript
ngOnInit() {
    this.mathForm.statusChanges.pipe().subscribe((value) => {
      if (value === 'INVALID') {
        return;
      }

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
And inside of that `pipe()` statement I added in `delay()` like so:

```javascript
ngOnInit() {
    this.mathForm.statusChanges.pipe(delay()).subscribe((value) => {
      if (value === 'INVALID') {
        return;
      }

      this.mathForm.setValue({
        a: this.randomNumber(),
        b: this.randomNumber(),
        answer: ''
      });
    });
  }
```
`delay()` just takes in some number of milliseconds that I want to delay a message coming in through the pipe:
```javascript
ngOnInit() {
    this.mathForm.statusChanges.pipe(delay(300)).subscribe((value) => {
      if (value === 'INVALID') {
        return;
      }

      this.mathForm.setValue({
        a: this.randomNumber(),
        b: this.randomNumber(),
        answer: ''
      });
    });
  }
```
Next, I wanted to subtract the `if` statement from `ngOnInit()` lifecycle method. I don't care about a value of `INVALID` whatsoever, if I ever see one, I essentially want to ditch it right away. I can add in another operator, instead of the `if` statement like so:

```javascript
import { Component, OnInit } from "@angular/core";
import { FormGroup, FormControl } from "@angular/forms";
import { delay, filter } from 'rxjs/operators';
import { MathValidators } from '../math-validators';
```
I will make use of the `filter` operator to remove messages from my pipe that I don't care about like so:

```javascript
ngOnInit() {
    this.mathForm.statusChanges.pipe(filter(value => value === 'VALID'), delay(300)).subscribe(() => {
      this.mathForm.setValue({
        a: this.randomNumber(),
        b: this.randomNumber(),
        answer: ''
      });
    });
  }
```