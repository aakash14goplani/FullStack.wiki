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

WEBVTT

00:02.270 --> 00:06.070
Are now let's see how we can test strings and arrays.

00:06.560 --> 00:09.740
So in a second folder arrays and strings.

00:09.740 --> 00:12.820
Let's take a look at this great function.

00:12.850 --> 00:16.640
So a very simple function would give it a name and it returns.

00:16.660 --> 00:18.200
Welcome plus that name.

00:19.320 --> 00:26.720
So once again I'm going to create a new file greet that spec the Ts and to save time I'm going to copy

00:26.720 --> 00:26.810
it.

00:26.810 --> 00:28.150
Describe block here.

00:29.550 --> 00:31.280
Now what are we going to test here.

00:32.470 --> 00:40.680
Well we want to ensure that the name that we give to this function is in the outputs so it should include

00:41.010 --> 00:47.330
the name in the message or the output.

00:47.360 --> 00:51.370
Once again I'm going to import the function of the are OK.

00:51.450 --> 01:03.770
Now back here call greets KOS-MOS to it and then we expect the result to be Welkom Marsh.

01:03.770 --> 01:05.820
Now there is a problem with this test.

01:05.900 --> 01:09.130
This test is too specific.

01:09.200 --> 01:13.940
So if one day I come back here and I decide to add an exclamation mark here.

01:15.980 --> 01:18.050
This test is going to break.

01:18.050 --> 01:21.740
We don't want fragile tests that break often.

01:21.760 --> 01:26.620
So instead of checking for the exact message I'm going to check for the existence of my name in the

01:26.620 --> 01:27.940
output.

01:27.940 --> 01:34.920
So I'm going to replace this with to contain.

01:35.100 --> 01:39.960
Now this test is a little bit more general and if I change the message from Wellcome to high in the

01:39.960 --> 01:46.540
future this test will still pass the same principle applies when testing arrays.

01:46.540 --> 01:48.580
Let's take a look at another example.

01:49.500 --> 01:52.140
So here we have good currencies.

01:52.370 --> 01:56.220
A simple function that returns an array of three strings.

01:56.220 --> 02:01.920
If I want to write a test for this function I just want to assert that the result includes these items.

02:01.920 --> 02:04.540
U.S. dollars Australian dollars and euro.

02:04.800 --> 02:10.440
But I don't care about their exact position because if in the future I decide to change the order of

02:10.440 --> 02:13.660
these items in disarray and sort them alphabetically.

02:13.710 --> 02:17.240
I don't want my test to Brekke.

02:17.270 --> 02:25.110
So once again it currencies that spank the Ts.

02:25.120 --> 02:28.810
Now once again I'm going to copy paste some code from the next lecture.

02:28.810 --> 02:31.060
You're going to have a spec file ready for you.

02:31.120 --> 02:32.990
So you don't have to type it from scratch.

02:34.500 --> 02:35.990
Here's our test suite.

02:35.990 --> 02:42.510
Now almost right to test it should return the support to currencies

02:46.440 --> 02:52.520
I'm going to import to function on the top and then call it your get currencies.

02:53.370 --> 02:54.620
Store the results here.

02:56.640 --> 03:07.840
Now I'm going to expect this result to contain U.S. dollars duplicate Australian dollars and Euro order

03:07.900 --> 03:09.420
does not matter.

03:09.440 --> 03:09.630
All right.

03:09.660 --> 03:13.210
From the next lecture you're going to start testing angular components.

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