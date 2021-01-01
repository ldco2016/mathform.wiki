After generating my new project I ran `cd mathdorm` and inside there ran `ng generate component equation`. That is my main form where I will be writing out equations.

I did a bit of setup inside the App component and the App module.

Anytime you use Reactive forms you have to do a bit of setup inside the App module.

At the top I imported `ReactiveFOrmsModule` like so:

```javascript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { ReactiveFormsModule } from '@angular/forms';

import { AppComponent } from './app.component';
import { EquationComponent } from './equation/equation.component';

@NgModule({
  declarations: [
    AppComponent,
    EquationComponent
  ],
  imports: [
    BrowserModule,
    ReactiveFormsModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
Then I ensured that my App component displays the Equation component that I just generated. So inside of `src/app.component.html` I replaced the boilerplate with:

```html
<app-equation></app-equation>
```

