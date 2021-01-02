I will demonstrate how I made the class of `MathValidators` more reusable in nature so that I am not always looking for exactly the `a, b, answer` properties. I wanted to run the `MathValidators.addition` function and pass in some customization to it. To do so, I put in some properties to it like so, `[MathValidators.addition('answer', 'a', 'b')]`, but originally I got some errors when I did that.

The way I fixed that inside of the `MathValidators` class, instead of receiving the form of `AbstractControl` to the `addition()` function:

```javascript
export class MathValidators {
   static addition(form: AbstractControl) {
     return () => {

     }
  }
}
```
I created a new function inside of the `addition` function and took all the logic and pasted inside of there and removed the `form: AbstractControl` from the `addition` function and applied it to the inner arrow function like so:

```javascript
export class MathValidators {
   static addition() {
     return (form: AbstractControl) => {
        const { a, b, answer } = form.data;
        if (a + b === parseInt(answer)) {
          return null;
        }

        return { addition: true };
     };
  }
}
```
To the `addition()` function I instead passed it the list of arguments of `target`, `sourceOne` and `sourceTwo` and marked each of them with a type of `string`. So the idea is rather than having `addition` be the actual validation function, instead I am calling `addition` with some customizing options and inside of `addition` is where I return the actual validation function, a function that returns a function. Thats how to create a validator with some reusable customization options to it, but rather than destructure the `a, b, answer` I can replace those properties with `target: string, sourceOne: string, sourceTwo: string`.

```javascript
import { AbstractControl } from '@angular/forms';

export class MathValidators {
  static addition(target: string, sourceOne: string, sourceTwo: string) {
    return (form: AbstractControl) => {
      const sum = form.value[target];
      const firstNumber = form.value[sourceOne];
      const secondNumber = form.value[sourceTwo];

      if (firstNumber + secondNumber === parseInt(sum)) {
        return null;
      }

      return { addition: true };
    };
  }
}
```
This is truly reusable in nature. I can now use it on other forms that don't necessarily have that `a`, `b`, `answer` properties.