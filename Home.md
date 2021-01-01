Welcome to the mathform wiki!

The focus of this application is using RxJS with Reactive Forms.

This is a math practice game for my sons' homeschool curriculum.

<img width="718" alt="Screen Shot 2021-01-01 at 1 05 52 AM" src="https://user-images.githubusercontent.com/13081018/103434927-8f54a480-4bcd-11eb-9a26-0d861cd1de25.png">

I am going to present a math equation and randomly generate two numbers like 5 and 8 and display it on the screen and to the right of it will be a text input. It will be up to my son or any user to figure out what the answer is and then write it out inside there.

Whenever a user writes out the correct answer, like thirteen in this case, I am going to automatically clear out that input. So essentially as soon as they type the correct answer I am going to delete whatever is inside and randomly regenerate the two numbers on the left and then it will be up to my son or any user to once again type in the correct answer and once again the answer will be cleared out and a new math equation will be generated. So essentially, its going to be a fast math game where my son will have to answer the equation as quickly as he possibly can.

I will add in to the bottom a metric or statistic to tell the user how many seconds they are taking per solution. So if the user is solving this very quickly they are going to see a low number down here.

Thats the general idea behind the app. I will also add in one or two other features to show some other aspects of handling forms and generally working with data inside of Angular.

I began by generating a new project `ng new mathform`.
