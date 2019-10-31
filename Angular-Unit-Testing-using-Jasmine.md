* In general we have three types of tests:
   1. unit tests
   2. integration test
   3. end to end testing.

### Unit Testing

* Testing a component in isolation without its template and any other resources that touched the file system the database a plan points the browser and so on.

* So if our component is using a service to talk to an API endpoint you're going to give it a fake instance of that service. We assume that service is doing its job properly and we just want to focus on the functionality of the components.

* Similarly if the component is using a router. Again we're going to give it a fake router not a real router that works with the browser API to take the user to a different page.

* Unit tests are easiest to write. They are super fast but they don't give us much confidence about the functionality of our application.

* Now I've simple code here and we have this property total votes and this method that would change the value of this property. Now we can test this component in isolation. So we think of it as a plain typescript class another an angular component. So we don't care that it has a template. We just look at it as a simple typescript class.

* So this method was responsible for changing the state of this class so we can call this method in our test and then inspect the value of the total votes property if it's updated properly. That means this method is working.

***

### Integration Testing

* However if there is a problem in the bindings in the template for this component we will not know until runtime. For example if you forget to bind the click event of this on to the upload method or component is not going to function properly and that's when we use an integration test with an integration test, we test a component with external resources.

* Integration tests in the angular world that means testing a component along with a template.

* So instead of looking at this class as a plain top secret class we need to look at it as an angular component and that means we need to run our test in an angular environment.

* So we need to instruct and Angular to compile this class along with a template as you might guess this kind of test requires a little bit more code than a simple unit test. There is some set of code because we have to put this class in an angular environment. We need to deal with modules dependency injection and so on.

***

### End to End testing

* Now we can write a few integration tests or just component and all this test may pass. However when you run the application and use it like an end user the application may still not work as we expect because we're still looking at individual components not the entire application as a whole.

* So that's when we use end to end tests. With end to end tests we test the entire application as a whole. We simulate a real user. We launched application in the browser or house we log in within the username password. Click here and there navigate to the target page.

* Now with this kind of test we get a lot more confidence about the functionality of our application. However these tasks are very slow because each test is going to launch the application and the browser navigate to the home page then perhaps do a few clicks here and there to get to a target page and do something.