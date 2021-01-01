<img width="718" alt="Screen Shot 2021-01-01 at 1 05 52 AM" src="https://user-images.githubusercontent.com/13081018/103434927-8f54a480-4bcd-11eb-9a26-0d861cd1de25.png">

Here is where I think about the different kinds of variables or form controls that this application needs.

Right now there is one very obvious form control to create. A form control to govern the text input. The text input will handle whatever answer the user types in, but there is also the question of whether or not the two values on the left should be created as form controls as well.

Those are not going to be editable by a user so we might think that we do not want to create those as form controls.

Below is a possible design:

<img width="910" alt="Screen Shot 2021-01-01 at 9 51 44 AM" src="https://user-images.githubusercontent.com/13081018/103441917-02ced400-4c17-11eb-9d4e-b3b50b1425c3.png">

So the above is one possible design but perhaps it is not the best. You could make everything work with the above approach, but I took a different approach. I share this diagram to demonstrate one way you might try to approach this. I might take my equation component and assign it three different properties such as a **Form Group** and the **Form Group** would have one Form Control that I would call `answer` and the `answer` Form Control would be whatever the user types inside the input to the right.

I might then have two other properties on that **Equation Component**. One called `A` and one called `B`. So the first number would be `A` and the second number would be `B`. 

So I have some randomly generated numbers, I have the **Form Group** with that one Form Control, but as I start to think about how to decide whether or not the form is valid, in other words whether or not the user entered a correct answer, life gets challenging. How would I add in validation to ensure the user gets the correct answer inside the Form Control? There is no built-in validator inside of Angular that will allow me to validate the correct solution.

So instead, I will have to create something called a Custom Validator:

<img width="918" alt="Screen Shot 2021-01-01 at 5 22 21 PM" src="https://user-images.githubusercontent.com/13081018/103447826-f3bb4680-4c55-11eb-92f4-2f241c6e3e93.png">

This Custom Validator might try to look at that Form Control and ensure that whatever I enter inside there is equal to the sume of `A + B`.

When I start to think about the actual implementation of this validator, its pretty clear that to decide whether or not answer is correct, I would need to also get access to property `A` and property `B` off my component, because only by knowing those two numnbers there can I decide whether the entered answer is actually valid or not.

Now this gets challenging because normally any custom validator I create will be pretty decoupled from a component. In other words, it will be challenging to allow this Custom Validator to see both the Form Control of the `answer` and the two randomly generated numbers that are properties on my equation component.

Thats why this approach is more challenging in nature, getting access to those two randomly generated numbers inside this Custom Validator is not the easiest thing in the world. Instead I took a slightly different approach:

<img width="1010" alt="Screen Shot 2021-01-01 at 5 34 05 PM" src="https://user-images.githubusercontent.com/13081018/103447934-9e803480-4c57-11eb-9add-9f8849152c02.png">

I am going to say that on my **Form Group** I am going to have these two extra Form Controls. I will have a Form Control for `Number 'A'` and for `Number 'B'`. Now a user is not going to actually edit these values, only myself as a developer will update those values when a user answers the question successfully.

I am not going to take these two Form Controls inside of **Form Group** and bind then to any text input. No binding whatsoever. Only the answer of Form Control will be bound to some input that will be displayed to the user. The benefit to this approach is that I can now write a Custom Validator function to ensure that `A + B` equals `answer` and I can apply that to the entire form. So rather than trying to write some custom validator and apply it to just one Form Control I can write a Custom Validator that will apply to all the different builds or Form Controls on the **Form Group**. This approach was easier to implement.

I created one **Form Group** and inside of it I made three different Form Controls. One will be called `A`, another one `B` and those will be two random numbers I generate and finally I am going to have a third one called `answer` and that is the Form Control that will govern whatever text the user is typing into the text input.





