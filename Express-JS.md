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
   ```js
   router.get('/add-product', (req, res, next) => {
    ...
   });

   router.use(bodyParser.urlencoded({extended: false}));

   router.post('/product', (req, res, next) => {
    ...
   });
   ```

* We can then import these routes in our main file `app.js`
   ```js
   const adminRoutes = require('./routes/admin');
   const shoppingroutes = require('./routes/shop');
   ...
   app.use('/admin', adminRoutes);
   app.use(shoppingroutes);
   ```
Like before, the order matters. You should be very thoughtful with placements of middlewares.

***

### Add 404 Page

* The request goes from top to bottom so if it finds some middleware that handles it, it will go in there. But if we got no fitting middleware and we don't have one here, then we make it all the way to the bottom (of the file) and eventually we don't handle that request.

* To send a 404 error page, we simply have to add a catch-all middleware at the bottom of our main file.
   ```js
   router.get('/add-product', (req, res, next) => {
    ...
   });

   router.use(bodyParser.urlencoded({extended: false}));

   router.post('/product', (req, res, next) => {
    ...
   }); 

   ...

   app.use('/', (req, res, next) => {
      res.status(404).send(`
        <html>
            <head><title>404</title></head>
            <body>
                <h2>Page Not Found</h2>
                <a href="/admin/add-product">Back to Shopping Page</a>
            </body>
        </html>
      `);
   });
   ```

***

### Filter Path

* Sometimes these outsourced routes have a common starting path, so let's say all the admin routes actually are triggered with `admin/add-product`
   ```js
   router.get('/admin/add-product', (req, res, next) => {
    ...
   });
   router.post('/admin/product', (req, res, next) => {
    ...
   });
   ```

* If we have such a setup where our paths in such a router file start with the same part or with the same segment, we can take that segment out of route and then go to the `app.js` file or main routing file and add it here, which will act as a filter.
   ```js
   app.use('/admin', adminRoutes);
   ```

* Now only routes starting with `/admin` will go into the admin routes. Expressjs will also omit or ignore this `/admin` part in the url when it tries to match these routes, so now `/add-product` will match the `/admin/add-product` route because `/admin` was already stripped out
   ```js
   /* ALL routes in router files changes to */
   router.get('/add-product', (req, res, next) => {
    ...
   });
   router.post('/product', (req, res, next) => {
    ...
   });
   ```

***

### Serving HTML pages

* Instead of sending some text as response using `send()` method, we can send file as a response using `sendFile()` method. It also automatically sets the `contentType` response header field.
   ```js
   router.post('/product', (req, res, next) => {
      res.sendFile(file_name);
   });
   ```

* Now we just need to point at that file we want to send, the question is how does the path look like? The file is in the other (views) folder. Well we could try using `../views/fie_name`, this won't work. The reason for this is - the slash i.e. `/`, refers to our root folder on our operating system not to this project folder.

* So in order to construct the path to this directory, we can use a feature provided by nodejs, we can import the `path` core module and then send a file where we create a path with the help of `join()` method that yields us a path by concatenating the different segments.
   ```js
   const path = require('path');
   res.sendFile(path.join(__dirname, '../', 'views', 'add-product.html'));
   OR
   res.sendFile(path.join(__dirname, '..', 'views', 'add-product.html'));
   ```
* The first segment passed here is a global variable made available by nodejs `__dirname` that holds the absolute path on our operating system to this project folder and now we can add a comma and simply add views here and then the third segment will be our file.

* Important: we just write the file name without any slash e.g. `add-product.html` because we use `path.join()` method  detects the operating system you're running on and then it will automatically  build the path in a way that works on both Linux systems and Windows systems. As the paths on both systems are different e.g. on Linux systems you have paths like `/abc/pqr` and on Windows `\abc\pqr`, so if you manually construct this with slashes, it would not run across OS. 

***

### Navigation

* We can create a utility that provides us the path for the file and we can then reference that path in our `sendFile()` method or other such operations.
   ```js
   const path = require('path');
   module.exports = path.dirname(process.mainModule.filename);
   ```
   * `path.dirname()` returns the directory name of a path.
   * `process` is the global variable which has `mainModule` property that refers to module that started your application, that `mainModule` has `filename` property that describes which file this module was spun up. Together they help in finding out which directory or for which file we want to get the directory name.

* So put in other words, this gives us the path to the file that is responsible for the fact that our application is running and this file name is what we put into `dirname()` to get a path to that directory.

* With this we can import this file in our main `app.js` file and use that path to send file as response to user:
   ```js
   const path = require('path');
   const rootDirectory = require('./util/path');
   ...
   res.sendFile(path.join(rootDirectory, 'views', 'add-product.html'));
   ```
   * Note: we are omitting `../` here as entire path is constructed by our utility and we don't need to traverse path manually any further. 

***

### Serving static files

* In the last lectures I added some styles and please just take these three html files which you find attached

to this lecture and replace your existing views with them because I don't just, I didn't just add some

styling,

I also added some css classes.

Now the page will look something like this,

you can tweak the styles if this is not your style, obviously this course is about the logic, the nodejs

logic

and we will continue working on this project, the html

and the styling too.

One issue we have though is right now all the styles are defined in the html files and I want to use

external css files.

Now the problem is right now we can't easily import them

but let's see how we at least theoretically would want to do that.

Now typically, you would have some css files somewhere and would point at them

when your app gets served, now you can create a new subfolder and you can name it whatever you want but

the convention is to call it public because you want to indicate that this is a folder that holds content

which are always exposed to the public crowd or which is always exposed to the public,

so where you don't need any permissions to access it and that's important.

All your files here are not accessible by your users,

if you ever tried to enter localhost and then something like views, shop.html, that will not work because

this is simply accepted by express and it tries to find a route that matches this.

It tries to find it here in app.js

basically

and also of course in shop routes and so on. It doesn't find that route and therefore it doesn't give

you access, you can't access the file system here

and that is of course good and what you want.

But now I actually want to make an exception,

I want that some requests

can just access the file system because ultimately let's say in shop.html, I want to have something

like a link in here where I simply point at something like css, main.css, anything like that

and my imagination would be that in public, I have a css folder with a main.css file

in there and that is the file I want to serve with this link.

Now right now, this wouldn't work

but let's take that code already,

that style code, cut it out of shop.html and move it in there because that pretty much is the main

styling we use in all our pages,

the header and the body.

Let's remove the style tags here

and obviously if I now save and reload my main page, all the styling is gone now because it can't find

the main css file as far as you can see here in the developer tools because we can't access the file system.

Now you could say yeah the path is incorrect right,

it's public

css but even if I change it to this path, you will see that if I reload this file, it will never work

and now it does look in the public folder. For this we need a feature

expressjs offers us, we need to be able to serve files statically and statically simply means not handled

by the express router or other middleware but instead directly forwarded to the file system.

And for this, we register a new middleware with app use

and this this one expressjs ships with,

therefore we use the express object itself,

so this object we're importing there and this does have a static method and this is a built-in middleware

as you can read on the right,

it serves static files. So we can execute this function.

and now we just have to pass in a path to the folder which we want to serve statically,

so basically a folder which we want to grant read access to,

it's only read access but that's still more than what we normally have.

And here again we can construct this path with path join and then simply our dir name,

so our root folder and then public because I want to grant access to the public folder in our current

folder here,

so in the dir name, so in the root folder. With this, user should be able to access the public path and

now if I save this and I reload shop.html, still doesn't work.

The reason for that is that the path with public at the beginning here is wrong.

Instead here, we should omit this and directly act as if we are in the public folder already

because this is basically what express will do here,

it will take any request that tries to find some file and that's important,

it looks at the extension,

so anything that tries to find a .css or a .javascript files, if we have such a request, it automatically

forwards it to the public folder and therefore then the remaining path has to be everything but that

public,

so therefore we strip the public out of this path and just act as if we already are in the public

folder because this is where file requests will be forwarded to.

So now if I reload here,

this looks much better

right, now we find that main.css file because now this path can be resolved because we request a file

here and if I omit .css, it therefore will fail

but if I add it again, this is handled by the static middleware and forwards the request to the

public folder.

And by the way, you could register multiple static folders and it will funnel the request through all of

them until it has a first hit for the file

it's looking for

But here I'll just go with the public folder.

Now with that, we can of course take that link and also add it in add product in our head section,

now there we just have to watch out in the style text, I got more than what I set up in main.css so

I'll also add a product.css file and move the extra styling code which begins here with product

form, we'll move all that into product.css and the other part in the style tags here can now simply

be removed and therefore I now also have to add an import here to css, product.css.

And in the 404 page, I of course also want to import

my main css code and there I got no extra code, so we can remove the style tags and simply import

the link here.

Now with that if we save that and we reload this page, it works,

add product is looking good.

Let's add a book here,

looking good

and let's visit a route that does not exist,

also looking good

regarding the styling at least. So this is now how we can serve files statically

and you're not just limited to css and javascript files,

you can also serve images and so on.

So this is the last important piece for now,

how you can serve content statically, in the next modules we'll then dive deeper into actually doing something

with that user data

we can submit there and we'll dive into a very interesting concept,

the concept of templates because that will allow us to turn our static html code,

so basically the code which is hardcoded which doesn't have any dynamic element into more dynamic elements

where we can inject data we have in our javascript code in the html templates

we return to the user.

Pretty interesting, we'll dive into all of that in the next modules.

***