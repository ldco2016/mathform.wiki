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

Next thing to do is ensure I have some Custom Validation.