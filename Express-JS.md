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

* Middleware to handle url `/`
   ```js
   app.use('/', (req, res, next) => {
      console.log("handling `/` requests");
   });
   ```
   * the first argument, which is optional, is path that we're looking for, this allows us to filter out certain requests. 
   * then we have the callback.

* Middleware to handle url `/add-product`
   * we simply duplicate our middleware and  place it BEFORE the first middleware (i.e. the one with `/`) and replace the first argument with the required path:
      ```js
      app.use('/add-product', (req, res, next) => {
         console.log("handling `/add-product` requests");
      });
      ```
   * Now why before this middleware and not after it? Because the request goes through the file from top to bottom and if we don't call `next()`, it's not going to the next middleware.
   * The `/` middleware handles all the request that starts with `/`, `/add-product` also starts with `/`. This means we'll never reach the middleware designed for `/add-product`.
   * Only way to reach is to place `/add-product` above `/`.
   * **ORDERING of middleware in your file is very crucial**  
   * if we have a middleware that should be applied to all requests, we would simply add it on top of all the other middlewares, otherwise middleware's should be placed keeping in mind the order of execution

***

### Parsing incoming requests

**Extract data from incoming requests**

* Middleware that sends data via POST request:
   ```js
   app.use('/add-product', (req, res, next) => {
      res.send(`
        <html>
            <head><title>Add Product</title></head>
            <body>
                <form method="POST" action="/product">
                    Product Name: <input type="text" name="productName">
                    <button type="submit">Submit</button>
                </form>
            </body>
        </html>
      `);
   });
   ```

* Middleware that parses data from POST request
   ```js
   const bodyParser = require('body-parser');
   
   app.use(bodyParser.urlencoded({extended: false}));

   app.use('/product', (req, res, next) => {
     console.log('Product Added: ', req.body.productName);
     res.redirect('/');
   });
   ```

* The important part here is we can place `/product` middleware prior or after `/add-product`?- They won't clash because they have nothing in common regarding the path.

* To redirect the request you can manually set the status code and location header OR  you can use `response.redirect()` method provided by express which internally sets status code and header for you! 
   ```js
   res.statusCode = 302;
   res.setHeader('Location', '/');
   OR
   res.redirect('/');
   ```

* Request provides `body` property which is raw in nature as it doesn't try to parse the incoming request body. To do that, we need to register a parser and we do that by adding another middleware and you typically do that before your route handling middlewares because the parsing of the body should be done no matter where your request ends up. 

* Now for that we can install a third party package **Body Parser**, `npm install --save body-parser`, and we can import that.
   ```js
   const bodyParser = require('body-parser');
   ```

* We can call `urlEncoded({extended: false})` method on `bodyParser` and you should pass the config options here and set extended to false. This function registers a middleware, which call `next()` internally in the end, so that the request also reaches our middleware but before it does that, it will do that whole request body parsing.

***

### Conditional implementation of Middleware

* Like `app.use()`, which is generic, we also have `app.get()`, `app.post()`, `app.put()`, `app.delete()`. These methods only get invoked if the incoming request is of their type, e.g. `app.post()` only executes if incoming request is a POST request.
   ```js
   app.get('/', (req, res, next) => {
     // EXECUTED ONLY IF INCOMING REQUEST IS GET
   });

   app.post('/product', (req, res, next) => {
     // EXECUTED ONLY IF INCOMING REQUEST IS POST
     console.log('Product Added: ', req.body.productName);
     res.redirect('/');
   });
   ```

***

### Express Routes

* One convenient feature offered by expressjs is the router. To create router we use `Router()` method.
   ```js
   const router = express.Router();
   ```

* This router is like a mini express app tied or pluggable into the main express app which we can export,
   ```js
   ...
   module.exports = router;
   ```

* The router can be used to define a `use()` function for all requests, a `get()` function for get, `post()` for post and so on...

So basically we can go back to the app.js file, cut these two admin routes from there, put them in

here in the admin.js file and simply replace app with router here.

Now the router gets exported, so the router now has these two routes registered because we exported here

and this is the object on which we registered these routes, the other code can stay as it is because the

router functions here basically work in exactly the same way as the app use function does or the app

get and so on function does,

I'll rename this to get though because I only want to handle get requests to add product and return

this form

and with that, with this exported here, we can now import that into the app.js file.

Now for this, I'll add an import at the top separated from express to make sure or to make clear that

this is my own file and I'll name it admin routes, the name is totally up to you

but I do require a relative path to the routes folder and that in there, the admin file and you can

omit the .js as I already explained, this will be added automatically. So now this is

importing this router object here and this router object in turn has these routes registered and

the nice thing is about this router that it is actually a valid middleware function.

So we can take admin routes and just call app use and put our admin routes in there, just like this,

not calling it like a function,

so without parentheses but simply just the object itself, the router object we're exporting in this file.

We can use this here and now this will automatically consider our routes in the admin.js file when filing

the request through this middleware here.

Now just before, the order matters so if we put this after this middleware, we will never reach that

so this hasn't changed.

Now we can do the same for our front facing route here,

let's go to the shop.js file and there again, feel free to pause the video and try this on your own,

try to implement this with the express router as we just did in the admin.js file. Were you successful?

Let's import express first of all by requiring express, then let's create that router object by calling

express.router as a function,

let's export the router here

and let's then use app use or paste in what I copied but replace app with router and maybe use with

get. You don't have to do that, the use method would exist too but now we only handle get requests here.

Now we can go back to admin.js, excuse me, to app.js and import all routes there too, the order of the

imports doesn't matter,

so my shop routes I require them from the routes folder and there from the shop.js file

and now here again, the order matters, we should register this second.

Now if I save this and I reload add routes, add product, this works.

Now actually here's one important thing to understand,

even if I would switch the position here and have shop routes first and I reload, it would work and we

would not end up in this route

but this only happens because I have get here. Get, post and so on will actually do an exact match here.

If I would use use here as I did before to handle any incoming http method, then if I reload here we see

hello from express again.

So this exact matching is not achieved by using the router but because we use get here and that would

have been the same if we stick to the app way of doing this in the app.js file we had previously.

So get,

also make sure that it's not just a get method but this exact path and therefore

now if I enter some random stuff, I actually get an error because now I got no single middleware that

would handle this

but I do have my route set up here now and split up and then registered here

and as I mentioned, it's not the worst practice to still care about the order here

even though at the moment, it'll work fine no matter what the order is

but if you ever change something back to use, it would matter and therefore why don't we just care about

it right from the start.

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