```javascript
<form [formGroup]="mathForm">
  {{ a }} + {{ b }} = 
</form>
```
Now that I can see the values from two Form Controls inside of my form, I will also ensure it can display the input that a user types their answer into like so:

```html
<form [formGroup]="mathForm">
  {{ a }} + {{ b }} = <input formControlName="answer" />
</form>
```
When we are making use of Reactive Forms, we add on a `formControlName` attribute to some kind of input element. This could be an input, a checkbox or radio button or whatever else. Inside those double quotes is the name of the form control that I want to bind to this input, that being the `answer` form control.

Next thing to do is ensure I have some Custom Validation. I need to ensure that every single time a user types inside the input, I run some validation logic and check to see if whatever the user typed in is equal to `a + b`. If it is, I am then going to consider my form to be valid. Otherwise, if its not equal, the form is not valid.

I started by writing some debugging stuff like so:

```html
<form [formGroup]="mathForm">
  {{ a }} + {{ b }} = <input formControlName="answer" />
</form>

<hr />
<div>Form is valid: {{ mathForm.valid }}</div>
<div>Form values: {{ mathForm.value | json }}</div>
<div>Form errors: {{ mathForm.errors | json }}</div>
```
The second `div` prints out all the values. I piped the value through `json` just so it appears nicely. Finally, the last piece of debug is to pipe errors through.

How did I add in validation to my form?

In this scenario there are no built-in validations that will allow me to take a look and see if `a:` pluse `b:` is equal to `answer:`. So instead I am going to have to write out my own Custom Validator. Additionally, I had to apply this Custom Validator to the overall `FormGroup` as opposed to any single `FormControl`.