### Topics Covered

* [Express JS- Intro](#express-js-intro)
* [Middleware](#middleware)
* [Listening to Request and Sending Response](#listening-to-request-and-sending-response)
* [Handling different routes](#handling-different-routes)
* [Parsing incoming requests](#parsing-incoming-requests)
* [Conditional implementation of Middleware](#conditional-implementation-of-middleware)
* [Express Routes](#express-routes)
* [Add 404 Page](#add-404-page)
* [Filter Path](#filter-path)
* [Serving HTML pages](#serving-html-pages)
* [Navigation](#navigation)
* [Serving static files](#serving-static-files)

***

### Express JS Intro

* Express is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications.

* **Install**:
   `npm install --save express` (as production dependency)

* **Import and Initialize**:
   ```js
   const express = require('express');
   const app = express();
   ```
   * The express package exports a function and therefore we execute it and this will initialize a new object, you can create an express application and store it in a constant named `app`. The framework will store and manage a lot of things for us behind the scenes.
   * Now the `app` here actually also happens to be a valid request handler, so you can pass `app` here to create server.
      ```js
      const server = http.createServer(app);
      ```

***

### Middleware

* Expressjs is all about middleware. Middleware means that an incoming request is automatically funneled through a bunch of functions by expressjs, so instead of just having one request handler, you will actually have a possibility of hooking in multiple functions which the request will go through until you send a response.

* This allows you to split your code into multiple blocks or pieces instead of having one huge function that does everything and this is the pluggable nature of expressjs, where you can easily add other third party packages and add certain functionalities.

![middleware](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Node/middleware.png)

* More reading: 
   * [Article 1](https://hackernoon.com/middleware-the-core-of-node-js-apps-ab01fee39200)
   * [Article 2](https://medium.com/@jamischarles/what-is-middleware-a-simple-explanation-bb22d6b41d01)

* **Using Middleware**:

   * To define a middleware function we call the `use()` method on our `app`
      ```js
      app.use((req, res, next) => {
         console.log("Inside middleware");
      })
      ```
   * `use()` accepts an array of request handlers which is simply a function that will be executed for every incoming request and this function will receive three arguments viz the request, the response object and next function.

   * `next` is actually a function that will be passed to this `use` function by expressjs nad helps to travel on to the next middleware.
      ```js
      app.use((req, res, next) => {
         console.log("Inside middleware 1");
         next();
      })
      app.use((req, res, next) => {
         console.log("Inside middleware 2");
      })
      ```
   * In the above example the output is "Inside middleware 1" followed by "Inside middleware 2". If we would have omit the `next()` in first middlware, we would NEVER reach the second middleware, the reason for that is that we have to call next here to allow the request to travel on to the next middleware in line.

   * So it basically goes from top to bottom through that file, through all the middleware functions but only if we call next, if we don't call next it just dies!

   * You should call `next()` if you want to allow the request to go to the next function/middleware OR you should send a response, **YOU SHOULD NOT DO BOTH** i.e. sending response plus calling `next()`, **this will result in error**! 

***

### Listening to Request and Sending Response

* Express has `send()` method to send response to end user. The `send()` method does couple of stuff behind the scenes:
   * it set default header of `text/html`, only if we haven't set it, otherwise it would leave our default.
   * it does a bunch of checks to see if we're using outdated versions of that function.
   * it basically analyzes what kind of data you are sending. If it's a string data, it sets the `contentType` to html but only if we haven't set it yet, otherwise it would leave our default. If we have other values like a number, a boolean and so on, it would actually set it to binary or JSON data.

*  We can pass app to that create server method but instead we can also just use app and call listen and this will do both these things for us, it calls `http.createServer()` and passes itself as handler.
   ```js
   const server = http.createServer(handler);
   server.listen(4200, 'localhost');

   /* CAN BE REPLACED  BY */
   const app = express();
   app.listen(4200, 'localhost');
   ```

***

### Handling different routes

* 

***

### Parsing incoming requests

* 

***

### Conditional implementation of Middleware

* 

***

### Express Routes

* 

***

### Add 404 Page

* 

***

### Filter Path

* 

***

### Serving HTML pages

*

***

### Navigation

* 

***

### Serving static files

*

***