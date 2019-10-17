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
      /* same as: https://angular-practice-166c4.firebaseio.com/posts.json?print=pretty&custom-param=aakash */
   });
   OR
   let searchParams = new HttpParams();
   searchParams = searchParams.append('print', 'pretty');
   searchParams = searchParams.append('custom-param', 'aakash');
   return this.http
   .get<{[key: string]: Post}>('https://angular-practice-166c4.firebaseio.com/posts.json', {
      params: searchParams
      /* same as: https://angular-practice-166c4.firebaseio.com/posts.json?print=pretty&custom-param=aakash */
   });
   ```
* Important, `searchParams`, this object is immutable, so you actually need to append the results using `append()` method.

***

### Response Types

***

### Changing Response Body

***

### Interceptors

***

### Request Interceptors

***

### Response Interceptors

***

### Multiple Interceptors