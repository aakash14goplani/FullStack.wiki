* In general we have three types of tests:
   1. unit tests
   2. integration test
   3. tests with unit tests with test component in isolation without external resources like file system database API endpoints and so on.




01:20.670 --> 01:26.810
Now I've simplified the code here but basically we have this property total votes and this method that

01:26.810 --> 01:29.130
would change the value of this property.

01:29.180 --> 01:32.000
Now we can test this component in isolation.

01:32.000 --> 01:36.560
So we think of it as a plain typescript class another an angular component.

01:36.560 --> 01:38.290
So we don't care that it has a template.

01:38.450 --> 01:41.720
We just look at it as a simple tax script class.

01:41.720 --> 01:47.600
So this method was responsible for changing the state of this class so we can call this method in our

01:47.600 --> 01:53.930
test and then inspect the value of the total votes property if it's updated properly.

01:53.930 --> 01:55.730
That means this method is working.

01:56.090 --> 02:00.050
So right in this test is very easy as you will see later in the section.

02:00.050 --> 02:05.780
However if there is a problem in the bindings in the template for this component we will not know until

02:05.780 --> 02:06.690
runtime.

02:06.710 --> 02:12.830
For example if you forget to bind the click event of this on to the upload method or component is not

02:12.830 --> 02:19.230
going to function properly and that's when we use an integration test with an integration test.

02:19.280 --> 02:22.620
We test a component with external resources.

02:22.640 --> 02:28.490
Once again this is the classic definition of integration tests in the angular world that means testing

02:28.490 --> 02:31.400
a component along with a template.

02:31.400 --> 02:36.470
So instead of looking at this class as a plain top secret class we need to look at it as an angular

02:36.470 --> 02:41.200
component and that means we need to run our test in an angular environment.

02:41.420 --> 02:47.870
So we need to instruct and Guler to compile this class along with a template as you might guess this

02:47.870 --> 02:52.410
kind of test requires a little bit more code than a simple unit test.

02:52.460 --> 02:57.110
There is some set of code because we have to put this class in an angular environment.

02:57.110 --> 02:59.810
We need to deal with modules dependency injection and so on.

03:00.580 --> 03:05.200
However we get more confidence about the functionality of our component.

03:05.200 --> 03:12.140
So this is integration tests knife our component is using a service to talk to an and point again similar

03:12.140 --> 03:13.430
to our unit tests.

03:13.430 --> 03:15.620
We want to give it a fake implementation.

03:15.830 --> 03:21.740
Now in some ways this looks a little bit like unit tests and some developers can argue that this is

03:21.740 --> 03:28.100
actually kind of unit test because we're still testing this component in isolation without a real service

03:28.300 --> 03:30.110
or a real router.

03:30.110 --> 03:36.560
However I still see this in the category of integration test because our tests involve testing a couple

03:36.560 --> 03:42.520
of pieces together a component and a template which is often in a separate file.

03:42.540 --> 03:48.590
So that's why I personally see this kind of task as an integration test because we're testing the integration

03:48.620 --> 03:51.820
of our component class this template.

03:51.830 --> 03:57.050
Now you may disagree with me and still think of this as a unit test and that's perfectly fine but let's

03:57.050 --> 03:59.390
not get hung up on the terminology.

03:59.510 --> 04:05.360
But for the rest of the Course I'm going to refer to the tests that involve the integration of a component

04:05.480 --> 04:12.170
and his template as integration tests and tests that work with a component in isolation with agas template

04:12.410 --> 04:13.790
as unit tests.

04:14.750 --> 04:19.550
Now we can write a few integration tests or just component and all this test may pass.

04:19.550 --> 04:25.730
However when you run the application and use it like an end user the application may still not work

04:25.820 --> 04:32.130
as we expect because we're still looking at individual components not the entire application as a whole.

04:32.150 --> 04:35.320
So that's when we use end to end tests.

04:35.600 --> 04:39.510
So we end to end tests we test the entire application as a whole.

04:39.620 --> 04:41.700
So we simulate a real user.

04:41.750 --> 04:46.680
We launched application in the browser or house we log in within the username password.

04:46.790 --> 04:49.520
Click here and there navigate to the target page.

04:49.520 --> 04:56.870
Click on this upward button and then ensure that the total vote is updated in our HDMI page properly.

04:56.870 --> 05:02.090
Now with this kind of test we get a lot more confidence about the functionality of our application.

05:02.150 --> 05:08.870
However these tasks are very slow because each test is going to launch the application and the browser

05:09.260 --> 05:14.510
navigate to the home page then perhaps do a few clicks here and there to get to a target page and do

05:14.510 --> 05:15.070
something.

05:15.230 --> 05:19.460
So that's why these tests are slow but they're also very fragile.

05:19.820 --> 05:27.040
A simple change in our HMO markup can easily break these tests even if the application is working properly.

05:27.200 --> 05:33.670
So ideally we want to spend most of our time writing unit and integration tests and right very few end

05:33.670 --> 05:37.450
to end tests only for the key functions of the application.

05:37.460 --> 05:43.280
But we're not going to test all the cases with end to end tests like something banal something being

05:43.280 --> 05:44.710
out of range and so on.

05:44.950 --> 05:47.290
We use unit tests for those scenarios.

05:47.750 --> 05:50.700
So here are the three main types of tests.

05:50.900 --> 05:53.730
Now as I told you Unit tests are easier to write.

05:53.750 --> 05:58.520
So in this section we're going to focus entirely on unit tests and then we'll cover integration tests

05:58.670 --> 06:00.280
in the next section.

06:00.280 --> 06:00.490
All right.

06:00.500 --> 06:03.320
Next we're going to look at the fundamentals of unit testing.





### Unit Testing

* Testing a component in isolation without its template and any other resources that touched the file system the database a plan points the browser and so on.

* So if our component is using a service to talk to an API endpoint you're going to give it a fake instance of that service. We assume that service is doing its job properly and we just want to focus on the functionality of the components.

* Similarly if the component is using a router. Again we're going to give it a fake router not a real router that works with the browser API to take the user to a different page.

* Unit tests are easiest to write. They are super fast but they don't give us much confidence about the functionality of our application.

***

### Integration Testing