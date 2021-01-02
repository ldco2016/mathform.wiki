Inside my terminal I ran `ng generate class MathValidators`

That created a new file inside my root `app/` directory.

Inside of the class of `MathValidators` I defined a few different functions to be abstracted out from the equation component.

Instead of providing methods like so:

```javascript
export class MathValidators {
  addition() {}

  subtraction() {}
}

const mathValidators = new MathValidators();
mathValidators.addition();
```
I decided to add in the `static` keyword like so:

```javascript
export class MathValidators {
  static addition() {}

  subtraction() {}
}

const mathValidators = new MathValidators();
mathValidators.addition();
```
So what does that do? When I add in the `static` keyword, it means I don't have to create an instance of that `MathValidators` class to access those methods anymore, instead I can write it as:

```javascript
export class MathValidators {
  static addition() {}

  static subtraction() {}
}

mathValidators.addition();
```
This also means that with the use of the `static` keyword these functions will not have access to the properties inside the `MathValidators` class. For example, if I added a `counter = 1;` and tried to reference it like so:

```javascript
export class MathValidators {
  counter = 1;

  static addition() {
    this.counter;
  }

  static subtraction() {}
}

mathValidators.addition();
```

I am going to get an error because I cannot access an instance variable inside of a `static` function. So by using the `static` keywords, it makes it clear to other engineers that these functions are only going to make use of the arguments to the functions and not any instance variables or anything like that.

I am actually just going to stick with the `addition` validator for now. I then wire that up that `MathValidators` class inside my `equation.component.ts` file like so:

```javascript
import { Component, OnInit } from "@angular/core";
import { FormGroup, FormControl } from "@angular/forms";
import { MathValidators } from '../math-validators';

@Component({
  selector: "app-equation",
  templateUrl: "./equation.component.html",
  styleUrls: ["./equation.component.css"],
})
export class EquationComponent implements OnInit {
  mathForm = new FormGroup(
    {
      a: new FormControl(this.randomNumber()),
      b: new FormControl(this.randomNumber()),
      answer: new FormControl(""),
    },
    [MathValidators.addition('answer', 'a', 'b')]
  );

  constructor() {}

  get a() {
    return this.mathForm.value.a;
  }

  get b() {
    return this.mathForm.value.b;
  }
```

