**Topics Covered**:   
[Sending POST Request](#sending-post-request)   
[GET Request](#get-request)   
[Transforming Output](#transforming-output)   
[Creating a Loading Spinner](#creating-a-loading-spinner)   
[Using service for HTTP Request](#using-service-for-http-request)   
[DELETE Request](#delete-request)   
[Handling Errors](#handling-errors)   
[Setting Headers](#setting-headers)   
[Adding Query Params](#adding-query-params)   
[Response Types](#response-types)   
[Changing Response Body](#changing-response-body)   
[Interceptors](#interceptors)   
[Request Interceptors](#request-interceptors)   
[Response Interceptors](#response-interceptors)   
[Multiple Interceptors](#multiple-interceptors)   

***

### Sending POST Request

* In the `app.module` file, add a new core Angular module `HttpClientModule` which is found in `@angular/common/http`.
   ```js
   imports: [
     BrowserModule,
     FormsModule,
     ReactiveFormsModule,
     AppRoutingModule,
     HttpClientModule
   ],
   ```
* This now unlocks the HTTP client and with that, we can now start sending requests in our app component here.

* Now inject our `HttpClient` in the component where you want to POST the request,
   ```js
   constructor(private http: HttpClient) {}
   ```
* We can use that injected HTTP service that offers couple of methods: GET, POST, PUT and DELETE

* We can call POST method the API endpoint and data that needs to be send:
   ```js
   this.http
      .post<{name: string}>('https://angular-practice-166c4.firebaseio.com/posts.json', postData)
   ```
* Note: **it is important to keep in mind that you never communicate directly with a database from inside your Angular app.** You always connect with an API hosted in backend which in turns communicate with database.

* You normally send JSON data when interacting with a RESTful API and actually, that will happen here as well, the Angular `HttpClient` will take our JavaScript object and automatically convert it to JSON data.

* If you try to submit the request here, it won't work. Angular heavily uses observable. HTTP requests are also managed via observable, so we have to `subscribe` to them to get informed about the response and to handle errors and so on.
   ```js
   this.http
      .post<{name: string}>('https://angular-practice-166c4.firebaseio.com/posts.json', postData)
      .subscribe(responseData => {
        console.log(responseData);
      });
   ```

* Let's have a look at the network tab, we actually see two requests send to the post endpoint. Now that's just a characteristic of browsers when sending post requests. 
   * The first one is of type options, that will first of all check whether the post request is allowed to be sent and if that gets a success response, it will send the actual request 
   * The second one is the actual request which will be send/cancelled based on response of first request

### GET Request

* We will use GET method to fetch data from API. We need just one argument which is URI of endpoint.
   ```js
   this.http
      .get<{[key: string]: Post}>('https://angular-practice-166c4.firebaseio.com/posts.json')
   ```

* All four methods of HTTP are generic, you can specify them what type of data is to be send/fetched. In example above, we receive data in key-value pair where key is of type string and value is of type Object (here POST is not the POST method but a custom obj. with name and id property).

* Like POST request, you need to subscribe to this request else it won't work
   ```js
   this.http
      .get<{[key: string]: Post}>('https://angular-practice-166c4.firebaseio.com/posts.json')
      .subscribe(posts => {
        console.log('data: ', posts);
      });
   ```

***

### Transforming Output

* Transforming data would generally not be a problem but it is a good practice to use observable operators because it simply allows us to write cleaner code with different steps we funnel our data through that can easily be swapped or adjusted, so that you have a lean subscribe function here and have other steps that focus on other parts. 

* Before we `subscribe()`, we can call `pipe()` because `pipe()` allows you to funnel your observable data through multiple operators before they reach the `subscribe()` method.

* We can use `map()` operator that allows us to get some data and return new data which is then automatically re-wrapped into an observable so that we can still subscribe to it, if it would not be wrapped into an observable again, we could not subscribe.

* Here the idea is that we return an array of posts instead of an object:
   ```js
   this.http
   .get<{[key: string]: Post}>('https://angular-practice-166c4.firebaseio.com/posts.json')
   .pipe(
     map(responseData => {
       console.log('data: ', responseData); //object
       const postArray: Post[] = [];
       for (const key in responseData) {
         if (responseData.hasOwnProperty(key)) {
           postArray.push({ id: key, ...responseData[key] });
         }
       }
       return postArray;
     })
   )
   .subscribe(posts => {
      console.log('data: ', posts); //array
   });
   ```

***

### Creating a Loading Spinner

* Create a property `isLoading` which initially is `false` i.e data fetching from service is off and as soon as we start fetching data from service, set it to `true`. We could have other logic running parallel which will keep track of this property which if set to `true` will display some loading message and as soon it switches to `false`, loading message will be overridden by actual response data.
   ```js
   loadedPosts: Post[] = []; // array to store and display data
   isFetching: boolean = false;

   fetchRequest() {
      this.http
      .get<{[key: string]: Post}>('https://angular-practice-166c4.firebaseio.com/posts.json')
      .pipe(
        map(responseData => {
          this.isFetching = true; // message is loading, show loading message
          ...
         })
      )
      .subscribe(posts => {
        this.isFetching = false; // message loaded successfully, show response data
        this.loadedPosts = posts; // store response in array, loop this in template
      },
      error => {
        this.errorMessage = error.message;
        this.isFetching = false; // message loaded unsuccessfully, show error data
        console.log('GET Error: ', this.errorMessage);
      });
   }
   ```

***

### Using service for HTTP Request

* In bigger applications, we already have a quite big component with a lot of code that is only indirectly related to the user interface.

* Of course, we want to send a request when a button is clicked then we want to display that response data but for example, transforming the result, transforming the data, we can do it here, it's not inherently bad but it is a nice practice to outsource that into services.

* So services are the parts in your Angular application that do the heavy lifting work and your components are relatively lean and are mostly concerned with template related work.

* We have two ways to process response data that is fetched from service

   1. The first alternative is that we use a `subject` in the service where we `next(responseData)` our response data when we got them and we subscribe to that subject in the component. This scenario would be perfect if we have multiple components interested in the response data.

   2. The second alternative is to simply return the result of our request (e.g. result from `get()`method) and that would be our observable. So I don't want to subscribe here in service, instead I only return the prepared observable here from service I have to subscribe in the app component. 

* So now we moved the result handling into the component but the more heavy lifting, the part detached from the template and from the UI which is the sending of the request and the transformation of the data, that now lives in the service. 

* This is a best practice when working with Angular and HTTP requests - **Move the part that is related to your template,  into the component and be informed about the result of your HTTP request by subscribing in the component but move the rest into the service and simply return the observable there so that you set up everything in the service but you can subscribe in the component**. 

* If your component doesn't care about the response and about whether the request is done or not, then there is no reason to subscribe in the component, then you can just subscribe in the service. But if it does care about the response and the response status, then having that service component split is great.

***

### DELETE Request

* This method requires a URL to which it should send the request:
   ```js
   this.http
   .delete('https://angular-practice-166c4.firebaseio.com/posts.json')
   .subscribe(responseData => {...});
   ```
   OR
   ```js
   return this.http
   .delete('https://angular-practice-166c4.firebaseio.com/posts.json');
   
   // IN COMPONENT
   deleteServiceMethod().subscribe(responseData => {...});
   ```

* Now if I want to be informed about that deletion process in the component, I will return my observable and I will not subscribe here in the service but instead now in the app component. Else we can simply subscribe that in service.

***

### Handling Errors

* **Scenario:** You're not allowed to read, you can still write.

* If you make a GET request now, you will have multiple console errors. It is good practice to handle errors so that users will know that something went wrong, usually they don't check console for any errors or delay in response, so it is us to handle error and display error/descriptive message. 

* **Approach 1**: Handle error after subscription:
   ```js
   errorMessage = null;
   ...
   private fetchPost(): void {
      this.isFetching = true;
      this.postService.fetchPost()
      .subscribe(
      posts => {
         this.isFetching = false;
         this.loadedPosts = posts;
      },
      error => {
         this.errorMessage = error.message;
         this.isFetching = false;
      });
   }
   ```
   * We can use this variable `errorMessage` to display message in UI
      ```html
      <div class="col-xs-12 col-md-6 col-md-offset-3">
          <ul class="list-group" *ngIf="loadedPosts.length > 0 && !isFetching; else error">
              <li class="list-group-item" *ngFor="let post of loadedPosts">
                  <h3>{{ post.title }}</h3>
                  <p>{{ post.content }}</p>
              </li>
          </ul>
          <ng-template #error>
              <p *ngIf="loadedPosts.length < 1 && !isFetching">No posts available!</p>
              <p *ngIf="isFetching && !errorMessage">Loading...</p>
          </ng-template>
          <div class="alert alert-danger" *ngIf="errorMessage">
              <h3>Error Occured</h3>
              <p>{{ errorMessage }}</p>
          </div>
      </div>
      ```

   * Note: I have used Firebase here, the Firebase server is sending back a customized error response. Now the important thing is you will get that HTTP error response object by Angular and it will have an error key but the detailed content of what's in there depends on the API you're talking to!
   * Firebase gives you an object with another error key and that permission denied message. Your own API might not be sending this or might be sending different data, so it's always important to understand which API you're working with and what this API sends back in the case of a success message or in the case of an error. 
   * If you need more information about the error and not just a generic message, then you can dive into that error object you're getting. You can also get information about the headers, exact status code that was thrown which can be very helpful in showing a more useful message and so on.

* **Approach 2**: Using Subjects to handle errors
   * This approach is useful in cases like when you send a request and don't subscribe to it in your component. You can react to error in service itself wherein you could use a `subject()` and that is especially useful if you have multiple places in the application that might be interested in your error.
   ```js
   errorMessage = new Subject();
   ...
   createAndStorePost(post: Post) {
      this.http
      .post<{name: string}>('https://angular-practice-166c4.firebaseio.com/posts.json', post)
      .subscribe(
        responseData => {
          ...
        },
        error => {
          this.errorMessage.next(error.message);
        }
      );
   }
   ```

   * Now the remaining step is that we subscribe to that subject in all the places we're interested in that error message.
   ```js
   errorSubscription: Subscription = null;
   ...
   ngOnInit(): void {
     this.errorSubscription = this.postService.errorMessage.subscribe(message => {
       console.log('POST Error: ', message);
       this.errorMessage = message;
     });
   }
   ...
   ngOnDestroy(): void {
     this.errorSubscription.unsubscribe();
   }
   ```
* **Approach 3**: Using `catchError`
    * Let's say when we fetch posts, where we already pipe some data, we got an error and we want to handle that. Now we can simply add the `catchError` operator, in here you could now do stuff like send to analytics server or some generic error handling task you might want to do that maybe is not related to the UI
   * Although you could use the `subject()` and `next()` the error message here too but maybe you have some behind the scenes stuff you want to do when an error occurs, log it somewhere, send it to your own server, your analytics server, anything like that.
   * And once you're done handing that error, you should pass it on though, it definitely needs to be able to reach subscribe, just as you need to pass something here in map as well.
   ```js
   return this.http
   .get<{[key: string]: Post}>('https://angular-practice-166c4.firebaseio.com/posts.json')
   .pipe(
      map(responseData => {
         ...
         return responseData;
      }),
      catchError(errorMsg => {
         console.log('catchError: ', errorMsg.message);
         return throwError(errorMsg);
      })
   );
   ```

* **Exit From Error Message in UI**
   * In the error message block, we could add a button, where we say OK or anything like this and this is simply there for the user to get rid of that error message
   ```html
   ...
   <div class="alert alert-danger" *ngIf="errorMessage">
      <h3>Error Occured</h3>
      <p>{{ errorMessage }}</p>
      <button class="btn btn-danger" (click)="handleError()">Exit</button>
   </div>
   ```
   ```js
   handleError(): void {
      this.errorMessage = null;
   }
   ```
***

### Setting Headers

* When configuring these HTTP requests, you set things like the URL you send the request, set the data you want to attach to your request, set some special headers, for example when you have a back-end that requires authorization and looks for an authorization header or if you want to set your own content type or you need to attach a custom header because your API you are sending the request to needs it.

* Now setting your own headers is extremely simple, any HTTP request method, no matter if it's POST or GET or DELETE or PUT or whatever, any of these methods has an extra last argument, which is an object where you can configure that request.

* To configure headers, you need to import a HTTP headers object from `@angular/common/http`, and this allows you to create a new instance of this object with the `new` keyword and to this object, you can pass a JavaScript object here with the object literal notation where you can have key-value pairs of your headers and headers are of course key-value pairs.
   ```js
   this.http
   .post<{name: string}>('https://angular-practice-166c4.firebaseio.com/posts.json',
      post, {
         headers: new HttpHeaders({ 'Custom-Header': 'Aakash', 'Access-Control-Allow-Origin': '*'})
      }
   )
   ```

***
 
### Adding Query Params

* You set parameters by adding the `params` key here in that same config object where you added `headers` and you set `params` equal to `new HttpParams()`. Just as HTTP headers, you import `HttpParams` from `@angular/common/http`. 
   ```js
   return this.http
   .get<{[key: string]: Post}>('https://angular-practice-166c4.firebaseio.com/posts.json', {
      params: new HttpParams().set('print', 'pretty').set('custom-param', 'aakash')
   });
   /* same as: https://angular-practice-166c4.firebaseio.com/posts.json?print=pretty&custom-param=aakash */
   ```
   OR
   ```js
   let searchParams = new HttpParams();
   searchParams = searchParams.append('print', 'pretty');
   searchParams = searchParams.append('custom-param', 'aakash');
   return this.http
   .get<{[key: string]: Post}>('https://angular-practice-166c4.firebaseio.com/posts.json', {
      params: searchParams
   });
   /* same as: https://angular-practice-166c4.firebaseio.com/posts.json?print=pretty&custom-param=aakash */
   ```
* Important, `searchParams`, this object is immutable, so you actually need to append the results using `append()` method.

***

### Response Types

* There can be scenarios where you need access to the entire response object and not just to the extracted body data, sometimes you need to find out which status code was attached or you need some response headers and in such cases, you can change the way the Angular `HttpClient` parses that response and you can basically tell Angular, "hey, please don't give me the unpacked, the extracted response data you found in the body, give me the full response instead" 

* One such example is the `observe` that takes a couple of values (`body`, `response`, `events` etc.)
   * the default and `body` means that you get that response data extracted and converted to a JavaScript object automatically.
   * `response` option gets back the full HTTP response object.
      ```js
      this.http
      .post<{name: string}>('https://angular-practice-166c4.firebaseio.com/posts.json',
        post, {
          headers: new HttpHeaders({ 'Custom-Header': 'Aakash', 'Access-Control-Allow-Origin': '*'}),
          observe: 'response'
      })
      ```
   *  With observe set to `events`, it gives you very granular control over how you update the UI and in which phase your request currently is!

* **Working with events**

* Let's simply have a look at this events thing by using one other operator which we can chain in here and we import that from `rxjs/operators` and that's the `tab()` operator and that simply allows us to execute some code without altering the response, so that we basically just can do something with the response but not disturb our subscribe function and the functions we passed as arguments to subscribe.

   ```js
   return this.http
   .delete('https://angular-practice-166c4.firebaseio.com/posts.json',
   {
      observe: 'events',
      responseType: 'text'
   }).pipe(
      tap(events => {
        console.log('Events from delete request: ', events);
        if (events.type === HttpEventType.Response) {
          console.log('tap response: ', events.body);
        }
        if (events.type === HttpEventType.Sent) {
          // update UI
        }
      })
   );
   ```

* If we console log events, we get two outputs - the first one logs an empty object or an almost empty object where we have type 0 and the second one is the HTTP response object. In the end, you have different type of events and they are encoded with numbers.

* However here in code, you don't have to use these numbers, you have a more convenient way. We can check event type and compare this to `HttpEventType` which is an `enum` you can import from `@angular/common/http`. 

* More on this [topic](https://angular.io/api/common/http/HttpEventType)

***

### Changing Response Body

* You can not only configure the observe mode here, you can also configure the response type. The default is JSON. You could however configure response type to be text or blob etc.
   ```js
   return this.http
   .get<{[key: string]: Post}>('https://angular-practice-166c4.firebaseio.com/posts.json', {
      responseType: 'json',
      params: new HttpParams().set('print', 'pretty').set('custom-param', 'aakash')
   })
   ```

***

### Interceptors

* We're nearing the end but I won't leave this module without touching on one very important and very

useful concept or feature that is also supported by the Angular HttpClient

and that would be interceptors.

Now what our interceptors?

We're sending our HTTP requests here and whenever we want to configure something like search params,

we're doing this on a per request basis

and oftentimes, this is the way it should be because every request might need different headers.

But let's imagine we want to attach this custom header to all our outgoing requests and a more realistic

scenario would be that you want to authenticate your user and you need to add a certain param or a certain

header to every outgoing request therefore

so that the back-end can read that, you don't want to manually configure every request because that is

very cumbersome and for that, you can add interceptors.

Now how do interceptors work though? Let's create a new interceptor by adding a new file and I will

name this the auth interceptor because I kind of want to simulate that we there attach some header to every

request that is required for authentication on our back-end.

Of course, we're not really using authorization here but that's just an example.

So here, I will add a file and I'll name it auth-interceptor.ts or auth-interceptor.service

because it actually is basically an Angular service

and in there, you create such an interceptor by exporting a class and you give that a name which probably

should be auth interceptor service,

you can name it however you want but I will keep that general file naming convention which we also used

in the rest of the course and this will implement a certain interface and that is the HttpInterceptor

interface, which you need to import from @angular/common/http.

Now this interface forces us to add a intercept method and that intercept method here will actually

get two arguments and that will get that automatically by Angular when it applies our interceptor and

I'll show you how to apply it in just a second.

So here, we get two arguments and the first one is a request object, which is of type HTTP request

which you need to import from @angular/common/http as well.

This is a generic type, a generic object, so you can use the angled brackets to basically inform Angular

about the kind of data this request will yield

and I want to write a generic interceptor here, so I will use any because this will work for any data

that might be retrieved by a request and you have a second argument which is passed to intercept and

that is typically called next,

you could of course rename these arguments but the first one is a request object,

so req makes sense and this is a function which will forward the request because the interceptor will

basically run code before your request leaves your app, so before it really is sent and right before the

response is forwarded to subscribe,

so it steps into that request flow and next is a function you need to call to let the request continue

its journey but more on that in a second too.

Next is of type HttpHandler which also needs to be imported from @angular/common/http.

Now this intercept method now allows us to run code, that as I just mentioned, will run right before

the request leaves our application.

So for example here, we could for now just log request is on its way and thereafter we should return

the result that next yields us. Next

as I mentioned is a function or actually an object but an object with an important method that will

allow us to let the request continue its journey, to be precise

that's the handle method which you have to call to which you should pass that request object and by

calling this, you let the request continue and you should actually return the result to really let it

continue.

So that is the setup you need to use to have some code that is run right before the request leaves the

app and to still let the request leave the app.

If you don't return next handle and pass the request, then the request will not continue and therefore

your app will basically break,

you definitely have to return this here.

Now with that, we have to provide that service and we have to provide this in a special way.

So let's go to the app module and in there, add a new element to the providers array and that should

be a Javascript object now and not the name of that service where you have three keys -

the first key is the provide key and there, you have to use HTTP_INTERCEPTORS, all capital cases,

that is a type that is imported from @angular/common/http. So import that from this package

and use it here as a value for provide.

This is the token by which this injection can later be identified by Angular, so it will basically

know that all the classes you provide on that token,

so by using that identifier, should be treated as HTTP interceptors and should therefore run their

intercept method whenever a request leaves the application.

The second key you pass to that object is the use class key where you now point at your interceptor

class you want to add as an interceptor and here, that would be the auth interceptor service

which you of course also need to import.

And last but not least, you can have more than one interceptor and you inform Angular about that and

that it should not replace the existing interceptors with this one by adding multi and setting this

to true.

So this is just a dependency injection syntax supported by Angular that allows it to register a service

under a different identifier and to have actually multiple services under that identifier, which will

then all be provided and injected. Now Angular will do the rest, it will automatically grab all your

HTTP interceptors and run their intercept method whenever a request leaves the application. And

therefore with this setup, we should now be able to reload and we see request is on its way and if I

click fetch posts, you see it again and if I send a different request, like sending a new post, you see

it too because this code now runs for every request that leaves

the app

and if you want to restrict the requests for which this executes, you have to do that here in the interceptor.

You got that request object in the end and that request object has information like the URL to which

it sent.

So if you know you don't want a send this to a certain URL, then you can use the URL here

in an if check and compare it and so on,

so you can control that all in here in the interceptor.

***

### Request Interceptors

* Inside of an interceptor, you can not only log data,

you can also modify the request object.

However, the request object itself is immutable, so you can't set request URL to a new URL, that

will not work and you also get an error here.

Instead if you want to modify the request, you have to create a new one, like modified request sounds

like a fitting name for the constant, where you call request clone and inside of clone, you pass in

a Javascript object where you now can overwrite all the core things. You could set a new URL here

or you could add new headers, if you want to keep the old headers by the way, then you simply do that

by using the request headers and calling append or you add new params or whatever you want.

Now, I wanted to add a header here, so indeed I will access my headers and I will access the old headers

on the original request object and then simply call append and as you learned, this will return a new headers

object where I then have all the old headers but also the new headers and these will then be set here as

headers for this modified request. And here, I'll have my auth key

let's say, with xyz as a value, of course this just some made up header which doesn't really do anything.

And now the important thing here is, I do not forward the original request but my modified request and

that of course is a typical use case for an interceptor,

you change the request and then you forward that modified request and if you only wanted to append the

auth header for certain URLs, then you could use an if check with the request URL key for

example. Here I will indeed log request URL, so that we really see for which request the interceptor

ran

and now let's go back and let's fetch some posts for example,

you see the URL is being logged. If we have a look at the network, we fetch again and we inspect that request,

you'll see that there on the request headers, auth

xyz was indeed added and we should see the same if I now add a post. There

if we have a look at the request headers, we also see this.

So our interceptor is adding that for all outgoing requests and therefore, interceptors are a super important

and useful feature.

***

### Response Interceptors

* You're also not limited to interacting with the request in an interceptor,

you can also interact with the response.

You do this by adding something here to handle because handle actually gives you an observable, which

I guess makes sense because in the end, your request is an observable to which you subscribe in the end.

So this in the end is the request with the response in it

you could say, wrapped into an observable and therefore here, you can of course add pipe and do something

with the response if you want to.

You could add the map operator here, to change the response for example, of course you should be careful

with that and not change it in a way that the rest of your application breaks

or what I'll do here,

you use tap which you need to import from rxjs/operators to simply look into the response. Now here

in tap, you get an event and that's important,

you always get events here.

Remember I showed you that you can observe different kinds of responses with the Angular

HttpClient, no matter what you chose there,

here in the interceptor,

you always get an event so that you have the most granular access to the response you could possibly

have.

So here for example, we could check if the event type is equal to the HTTP event type which you

also need to import, of response, because here maybe I only care about that response,

I will log the event before that however, so that we can see all events

we got and then in here, we could say response arrived, body data and then simply console log the event body

which here is the response body of course.

Now here again, I'm just doing some logging but as I just mentioned, you could use other operators like

map here and even transform the response, that would be possible.

So now if we save that and we go back and we have a look at the console, we see a bunch of output there.

Let me clear that to make it a bit easier and fetch posts again

and now you see request is on its way,

then we have type 0 which is this,

the request is now sent event.

Then we got the response,

therefore we now got that response arrived log and there indeed, we now see the response body being

log because that is what I'm doing here.

So this is possible too,

you can not just interact with the request inside of your interceptor,

you can also interact with the response if you want to.

You can log it, you can manipulate it, whatever your requirements are.

***

### Multiple Interceptors

* Now to finish up this topic on interceptors

and by the way, we'll see interceptors again in the authentication section of this course

but to wrap it up for now, let's add a second interceptor because you're not limited to one, you can add

as many as you want.

I'll name this one logging interceptor because I only want to do some logging here

and therefore the file name is logging-interceptor.service.ts and

there

we now will create a new interceptor,

feel free to pause the video at this point and try it on your own of course.

You do create it by exporting a class, which you should name appropriately like logging interceptor

service,

this has to implement the HttpInterceptor interface which you import from @angular/common/http,

this forces you to add an intercept method which then in turn gets a request which is of type

HTTP request and which gets this next object function thing which is of type HTTP handler

and there, you should return next handle as you learned

and since HTTP request is generic, you should also add angled brackets there and define the type of data

it will eventually wrap.

Now to next handle, you also have to pass your request in.

This is a basic interceptor but of course, it's not doing any logging which it should if we have a look

at the name.

So here, I will now do some logging and of course log whatever you want here.

So here, I'll just log outgoing request and maybe also the URL, though you could of course also

log the headers or whatever you want

and on the response, I will now again pipe the tap operator which is imported from

rxjs/operators where I got the event

and here, we could now log all events again

but I only care about the response

so I'll compare the event type to HTTP event type response

and in there, we can console log incoming response and also console log the event body, so the response

body if you want to. Now it's a very simple logging interceptor. In the auth interceptor, I'll therefore

get rid of that extra logging I'm doing here,

so I'll get rid of that pipe method and just return the modified request,

I'll also not log these two statements here, so that I have a leaner interceptor here.

So this interceptor is now only attaching the auth header and the other interceptor is responsible

for logging,

now we just need to add them both

and now here it comes something super important, the order in which you provide them matters because

that will be the order in which they are executed.

So in the app module here, of course we provide the other interceptor, the logging interceptor by simply

repeating this object in that providers array

and here you now point at that logging interceptor service which you have to import

but now this auth interceptor will run first and thereafter comes the logging interceptor.

Now often, the order might not matter but if it does, be aware of that order and order your interceptors

accordingly so that the order in which they execute fits your use case and whatever you're doing in

your interceptors and to prove that order thing, in the logging interceptor, I'll actually also console

log the request headers because there, since the logging interceptor comes second, we should see that

custom key, this auth key being added.

So now if that if we save that, let me clear the console and fetch again, we see outgoing request

and URL, we see the headers and in there,

indeed we have that auth thing with the value of xyz and we have incoming response and we see the response

body and now to really prove that order thing, remember that

here we see auth xyz,

now I guess you can already imagine what will happen if I switch the order here and we log first and

thereafter, we add the key.

Well if we do that and I clear that and then I fetch, then of course you see we still log the same as

before

but if we inspect our headers, here we only got that custom header which we're not setting in an interceptor,

we're missing the auth header though.

So the order matters

but other than that, providing multiple interceptors is extremely simple as you can tell.

***

### Summary 

So that's it for the HTTP module,

quite a long module where you learned a lot about the Angular HttpClient.

Now the most common task you will do is of course that you send requests by using post, get

and so on by adding a URL, possibly a request body and maybe some request headers.

This will be your bread and butter thing and therefore this is the task you should practice and you

should feel confident about. Always remember that these methods, like get and post give you back an

observable to which you have to subscribe to actually kick of the request and to send it. Since it

is an observable, you can use operators, rxjs/operators to transform the data, log data, catch

errors or whatever you want to do but ultimately, you need to subscribe and you can do this in a service

or in a component depending on where you need to work with the response and in the subscribe method,

you pass in a function to handle the data you get back and possibly also an error handling function,

like this one.

This is how you generally work with HTTP requests.

Now you've got advanced features, like the possibility of setting what you want to observe if you are

interested in the response or just the body of the response or all the events, which type of data should

be returned,

you can set query params and you have that very useful features, auth interceptors which can really help

you save time and code if you have some header that needs to be appended to every outgoing request for

example

and as I already mentioned, we'll see interceptors in action again later in the course

once we add authentication. For now, this is it,

let's now move on to the course project and practice using these HTTP requests there.