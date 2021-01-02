<img width="1010" alt="Screen Shot 2021-01-01 at 5 34 05 PM" src="https://user-images.githubusercontent.com/13081018/103447934-9e803480-4c57-11eb-9add-9f8849152c02.png">

I will find my **Equation Component** and start to create a **Form Group** and a couple of different Form Controls inside of it.

Immediately at the top of my `src/app/equation/equation.component.ts` file I imported both `FormGroup` and `FormControl`. Then inside my `EquationComponent` class I created a new property called `mathform` which represents the form with math equations inside of it and assigned it the result of `new FormGroup()`. To `FormGroup` I passed in a configuration object with a property of `a:` and `b:` as form controls and `answer`, another form control.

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
```
I needed to ensure that at all times there is some randomly generated integer inside of:

```javascript
a: new FormControl(this.randomNumber()),
b: new FormControl(this.randomNumber()),
```
So instead of initializing `new FormControl()` with an empty string I decided upon a random integer, hence what you see above by creating the helper method called `randomNumber` like so:

```javascript
randomNumber() {
 return Math.floor(Math.random() * 10);
}
```

Inside of `randomNumber` its generating and returning some random number that is used to initialize a value for `a:` and `b:`. The `Math.floor(Math.random() * 10)` gives me a randomly generated number between `0` and `9`. So that method was used to generate a random number and initialize the two Form Controls.

Now on to the component template at: `src/app/equation/equation.component.html`, I added some form tags to print up the `a:`, `b:` values inside the template.

```html
<form [formGroup]="mathForm">
 {{ mathForm.value.a }} + {{ mathForm.value.b }} = 
</form>
```
Inside the `equation.component.ts` file I will add a getter method. A getter method is a function that will run some logic whenever someone tries to access a property on my class.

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
```
Now if anyone ever tries to reference the property `a` on my component, the `return this.mathForm.value.a;` will be executed.

Back inside my template now I could instead do the following:

```html
<form [formGroup]="mathForm">
 {{ a }} + {{ b }} = 
</form>
```
That is a reference to the `a` property that will run the getter method from above. Notice I did not add a parentheses afterwards, because its not a method we invoke, its simply a property I am referencing.


