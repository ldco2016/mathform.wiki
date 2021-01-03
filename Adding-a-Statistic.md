<img width="718" alt="Screen Shot 2021-01-01 at 1 05 52 AM" src="https://user-images.githubusercontent.com/13081018/103434927-8f54a480-4bcd-11eb-9a26-0d861cd1de25.png">

The goal of the statistic feature at the bottom is to print out the average time taken per solution. So I need to start a timer whenever a person begins working on a solution and then divide that by the time it took to get the problem solved.

At the very top of my `equation.component.ts` file I will declare a property called `secondsPerSolution` like so:

```javascript
import { Component, OnInit } from "@angular/core";
import { FormGroup, FormControl } from "@angular/forms";
import { delay, filter } from 'rxjs/operators';
import { MathValidators } from '../math-validators';

@Component({
  selector: "app-equation",
  templateUrl: "./equation.component.html",
  styleUrls: ["./equation.component.css"],
})
export class EquationComponent implements OnInit {
  secondsPerSolution = 0;
  mathForm = new FormGroup(
    {
      a: new FormControl(this.randomNumber()),
      b: new FormControl(this.randomNumber()),
      answer: new FormControl(""),
    },
    [MathValidators.addition('answer', 'a', 'b')]
  );
```

I will then immediately reference this thing and print it out inside my template file:

```html
<form [formGroup]="mathForm">
  {{ a }} + {{ b }} = <input formControlName="answer" />
</form>

{{secondsPerSolution | number: '1.1-3'}}

<hr />
<div>Form is valid: {{ mathForm.valid }}</div>
<div>Form values: {{ mathForm.value | json }}</div>
<div>Form errors: {{ mathForm.errors | json }}</div>
```

When I save this I will see 0.0 like so:

<img width="334" alt="Screen Shot 2021-01-03 at 6 52 18 AM" src="https://user-images.githubusercontent.com/13081018/103479056-6c262280-4d90-11eb-9fae-d972bee743dc.png">

Now I will add in some code to ensure everytime a user solves a problem, I update that value with some new calculation like so:

```javascript
ngOnInit() {
    const startTime = new Date();
    let numberSolved = 0;

    this.mathForm.statusChanges.pipe(filter(value => value === 'VALID'), delay(300)).subscribe(() => {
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
Now when I try to solve as quickly as possible I see how many seconds it takes me:

<img width="323" alt="Screen Shot 2021-01-03 at 6 58 46 AM" src="https://user-images.githubusercontent.com/13081018/103479161-654bdf80-4d91-11eb-9b9e-70546237febf.png">

