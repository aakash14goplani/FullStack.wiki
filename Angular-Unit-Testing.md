**Topics Covered:**   
[Fundamentals](#fundamentals)   
[Strings and Arrays](#strings-and-arrays)   
[Setup and Tear down](#setup-and-tear-down)   
[Forms](#forms)   
[Event Emitters](#event-emitters)   
[Spies](#spies)   
[Interaction Testing](#interaction-testing)   
[Confirmation Boxes](#confirmation-boxes)   
[Limitations](#limitations)   
[Code Coverage](#code-coverage)   

***

### Fundamentals

* The first thing you need to know is that tests are first class citizens, so all the practice as you have learned about writing clean and maintainable code applies to your tests as well.

* Here are some examples:
   * Your functions or methods should be small preferably less than 10 lines of code.
   * They should have proper names and they should have a single responsibility.
   * You should test only one thing.

* To run unit test you need to execute following command: `ng test`: this is going to build application and then it launches karma which is the test runner.

* Example: a `compute()` function, a very simple function, to which if we give it a negative number it returns 0 otherwise it increments the number way 1.

* Name of ts file: `compute.ts`, name of unit test file: `compute.spec.ts`. All our test files should have `.spec.ts`, this is the pattern that karma our test runner is looking for. Anytime we find files that match this pattern it looks at the tests in this files and runs those tests for us.

* We use Jasmine as our testing framework which provides a bunch of functions that we use to write tests that two functions that we use most of the time are `describe()` and `it()`, we use `describe()` to define a suite which is a group of related tests and we use `it()` to define a spec or a test.

* So here we are writing tests for the `compute()` function.
   ```js
   export function compute(num: number) {
      if (num < 0) {
         return 0;
      }
      return num + 1;
   }
   ```

* I'm going to call this `compute()`. Now the second argument here is a function that are test runner is going to call. Here we have one or more tests or specs to define a test. So this is the body of our test. This is what we're going to write and our test runner is going to call this function and then it will tell us if the test succeeds or not.
   ```js
   describe('compute', () => {
      ...
   });
   ```

* We need to test all execution paths, here we have two execution paths. One is for a negative number and the other is for a positive number. So we need to write two tests here.

* First test here will be, _It should return 0 if input is negative_. Let's test this. So first I'm going to call it with -1 and get the result. Now we need to assert that this result is zero. To do that we use the `expect()` function that comes with Jasmine, so we expect this result to be zero.
   ```js
   it('return 0 if negative input provided', () => {
      const result = compute(-1);
      expect(result).toBe(0);
   });
   ```

* Now let's run this test. So when you run `ng test` this will launch a browser window connected to karma. Now here if you click this debug on and open chrome developer tools on the console tab you can see the list of all tests and their status. Here we have one test compute should return 0 if input is negative and you can see that this test is successful.

* Second test here will be, _increment number if positive input provided_, the test name should increment the input if it is positive. Now I'm going to give it a positive number like 1 and we expect the result to be to save back here.
   ```js
   it('increment number if positive input provided', () => {
      const result = compute(1);
      expect(result).toBe(2);
   });
   ```

* This will be our final code for `compute.spec.ts` file
   ```js
   describe('compute', () => {
      it('return 0 if negative input provided', () => {
         const result = compute(-1);
         expect(result).toBe(0);
      });
      it('increment number if positive input provided', () => {
         const result = compute(1);
         expect(result).toBe(2);
      });
   });
   ```

***

### Strings and Arrays

**Testing Strings**

* So a very simple function would give it a name and it returns "Welcome" plus that name.
   ```js
   export function greet(name: string) {
      return 'Welcome ' + name;
   }
   ```

* Now what are we going to test here - well we want to ensure that the name that we give to this function is in the outputs so it should include the name in the message or the output.
   ```js
   describe('greet', () => {
      it('should return Welcome with string appended', () => {
         const variableName = 'Aakash';
         expect(greet(variableName)).toBe(variableName);
      });
   });
   ```

* Now there is a problem with this test. This test is too specific. So if one day I come back here and I decide to add an exclamation mark here. This test is going to break. We don't want fragile tests that break often. So instead of checking for the exact message I'm going to check for the existence of my name in the output.  So I'm going to replace this with `toContain()`.
   ```js
   expect(greet(variableName)).toContain(variableName);
   ```

* Now this test is a little bit more general and if I change the message from Welcome to hi in the future this test will still pass the same principle applies when testing arrays.

**Testing Arrays**

* So here we have `getCurrencies()`, a simple function that returns an array of three strings.
   ```js
   export function getCurrencies() {
      return ['USD', 'INR', 'EUR'];
   }
   ```

* If I want to write a test for this function I just want to assert that the result includes these items, but I don't care about their exact position because if in the future I decide to change the order of these items in this array and sort them alphabetically, I don't want my test to break my tests.

* Now I'm going to expect this result to contain U.S. dollars, India Rupees or Euro. Order does not matter.
   ```js
   describe('getCurrencies', () => {
      it('return length', () => {
         const currency = getCurrencies();
         const searchElemet = 'INR';
         expect(currency).toContain(searchElemet);
      });
   });
   ```

***

### Setup and Tear down

* We have vote component that has a property `totalVotes` and methods that modify the value of this property. The pattern we have here is state change. So in a lot of components we have methods that modify the state of the components. 
   ```js
   @Component({
      selector: 'app-vote',
      templateUrl: './vote.component.html',
      styleUrls: ['./vote.component.css']
   })
   export class VoteComponent {
      totalVotes = 0;
      voteChanged = new EventEmitter<number>();

      upVote() {
         this.totalVotes++;
         this.voteChanged.emit(this.totalVotes);
      }

      downVote() {
         this.totalVotes--;
      }
   }
   ```

* Note that the name of our suite is `VoteComponent`, that's the system under test. Now let's write a couple of specs. So this `VoteComponent` should increment totalVotes when up voted.

* So here I am going to create an instance of the `VoteComponent`, call the `upVote()` method and then expect that component that total votes to be 1.
   ```js
   describe('VoteComponent', () => {
      let component: VoteComponent;

      it('should increment vote counter when upvoted', () => {
         component.upVote();
         expect(component.totalVotes).toBe(1);
      });
   });
   ```

* This is how we test this method. Now this really is you see here represent a structure that you see in a lot of unit tests we call the structure Triple A which stands for **Arrange-Act-Assert**.

* So the first line here is there any part where we initialize the system under test. In this case we are creating an instance of the vote component.
   ```js
   let component: VoteComponent;
   ```

* The second part is the act which often involves calling a method or a function.
   ```js
   component.upVote();
   ```

* And the third part is the assertion.
   ```js
   expect(component.totalVotes).toBe(1);
   ```

* Now let's write the second test. So it should decrement `totalVotes` went down voted
   ```js
   it('should decrement vote counter when downvoted', () => {
     component.downVote();
     expect(component.totalVotes).toBe(-1);
   });
   ``` 

* However there is a problem with this test. If you run this test the second one is going to fail because in the first one we're up voting. So the value of total votes is going to be 1.  And this means in the second test the value of total votes is going to be zero not negative one.

* So the problem we have here is that our tests have side effect the execution of one test can impact the execution of other tests. And with this our test will break quite often which is really painful. We don't want fragile tests remember. So how can we solve this problem.

* These two tests these two tests have something in common - The initialization of our vote components and this initialization is only one line of code so it's not a big deal but sometimes when working with more complex objects the initialization may involve a few lines of code.

* We can refactor these tests and move this initialization to a single place so we are not duplicating it in each test. The solution is to use the `beforeEach()` function. So in Jasmine We have another function called `beforeEach()` as the argument we pass a function here and our test runner is going to call this function before each test.
   ```js
   describe('VoteComponent', () => {
      let component: VoteComponent;

      beforeEach(() => {
         component = new VoteComponent();
      });

      it('should increment vote counter when upvoted', () => {
         component.upVote();
         expect(component.totalVotes).toBe(1);
      });

      it('should decrement vote counter when downvoted', () => {
         component.downVote();
         expect(component.totalVotes).toBe(-1);
      });
   });
   ```

* We also have `afterEach()` and it has the same signature. It takes a function that will be called after each test and this is a place where you do cleanup.

* So in automated testing terms we refer to what we write in the `beforeEach()` function as the set up and what we write in the `afterEach()` function as the tear down.

***

### Forms

* Now let's take a look and an example of a form.
   ```js
   export class FormsComponent {
      form: FormGroup;
      constructor() {
         this.form = new FormGroup({
            name: new FormControl(null, Validators.required),
            email: new FormControl(null, [Validators.required, Validators.email])
         });
      }
   }
   ```

* Now what should we test here, well there are two things that we need to assert.
   * One is then when this component is initialized we'll have a form group with to form control objects and they should be called name and email because this is what our template expects.
   * The second test is around the validator for this name & email control. We want to ensure that this name & email fields or this name control is required.

* Now the first test: form component should create a form with two controls. So we should expect this to be true or we can use another function here `toBeTruthy()`.
   ```js
   describe('FormsComponent', () => {
      let component: FormsComponent;

      beforeEach(async(() => {
         component = new FormsComponent();
      }));

      it('should create a form with two controls', () => {
         expect(component.form.contains('name')).toBeTruthy();
         expect(component.form.contains('email')).toBeTruthy();
      });
   });
   ```

* Now for second test this component should make the name & email control required.
   ```js
   it('should make name control required', () => {
      expect(component.form.get('name').setValue('')).toBeFalsy();
   });
   ```

***

### Event Emitters

WEBVTT

00:02.040 --> 00:06.640
OK now let's take a look and an example of a component that uses an event meter.

00:06.770 --> 00:11.450
So open up this folder and look at the vote component.

00:11.620 --> 00:15.800
And here's a slightly modified version of the vote component from The Last Lecture.

00:15.880 --> 00:20.580
So we have this property here vote change which is an event ometer.

00:20.770 --> 00:26.000
So often we use that as an output property in angular components.

00:26.010 --> 00:30.610
But in this section we don't worry about this decorator because we're not working with templates so

00:31.270 --> 00:32.980
let's simplify the code.

00:33.040 --> 00:38.140
Now when we vote this component should raise an event called for change.

00:38.290 --> 00:41.490
And in the event data we should have the total votes.

00:41.800 --> 00:42.560
Let's test it.

00:43.930 --> 00:46.530
So let's go to the spec file.

00:46.670 --> 00:50.860
I've initialized the component in the before each function.

00:50.910 --> 00:53.080
So let's go straight to the test.

00:53.130 --> 00:59.980
This component should raise vote changed event when a voter.

01:00.080 --> 01:01.100
How do we do that.

01:01.550 --> 01:04.310
Well component that vote changed.

01:04.340 --> 01:09.320
This is an event S-meter and even amateurs are observables.

01:09.320 --> 01:10.780
So we can subscribe to them.

01:12.140 --> 01:17.710
And here we can get the event that is raised in the event we have the total votes.

01:17.780 --> 01:19.100
So here we can add a function.

01:19.100 --> 01:24.930
TV as in total votes goes to that we can declare a variable here.

01:26.880 --> 01:29.400
And initialize it to No.

01:29.470 --> 01:36.380
Now when you subscribe to this observable we can set this total vote variable to what we get from the

01:36.380 --> 01:38.290
event.

01:38.300 --> 01:40.770
So this is our arr. part.

01:40.970 --> 01:47.410
Now this act component darte a vote and analysts assert.

01:47.640 --> 01:53.860
So one way to do that is to expect total votes dot.

01:54.030 --> 02:00.540
Now here we have a property called not and all the functions you have seen so far like to be to be falsie

02:00.540 --> 02:05.230
to be true to be greater than and so on all of them are available here as well.

02:05.250 --> 02:15.450
So here we can use to be no so expect total vote not to be not that this is a little bit generic and

02:15.450 --> 02:20.310
sometimes I prefer it to be a little bit more specific because there might be a bug in our component

02:20.730 --> 02:23.050
that would send the total votes in favor.

02:23.120 --> 02:26.490
It may send a different value with this assertion.

02:26.490 --> 02:29.920
This test would still pass even though we have a bug in our component.

02:30.180 --> 02:32.570
So I prefer it to be a little bit more specific here.

02:33.560 --> 02:38.920
So I'm going to change this assertion to expect total votes to be won.

02:39.800 --> 02:44.440
So this is how we test Outwood properties which are event ammeters.

02:44.560 --> 02:49.920
Next we're going to take a look and an example of a component that uses a service to call back an API.

***

### Spies

***

### Interaction Testing

***

### Confirmation Boxes

***

### Limitations

***

### Code Coverage