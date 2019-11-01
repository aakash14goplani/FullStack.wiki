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

***

### Setup and Tear down

***

### Forms

***

### Event Emitters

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