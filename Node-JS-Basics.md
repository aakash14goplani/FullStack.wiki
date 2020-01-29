### Topics Covered

* [Introduction](#introduction)   
* [REPL](#repl)   
* [Global Objects](#global-objects)
* [Creating Server](#creating-server)   
* [Event Loop](#event-loop)   
* [Request](#request)
   * [Request Structure and Methods](#request-structure-and-methods)
   * [Sending Response](#sending-responses)

***

### Introduction

**What is Node JS**   
* Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine.

**Why Node JS**   
* Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient.
* Node.js’ package ecosystem, npm, is the largest ecosystem of open source libraries in the world.

**Advantages of using Node JS**   
* One important side note at this point of time, nodejs is not limited to running code on a server, we can execute any javascript code with nodejs and often that is code that runs on a server and is executed upon incoming requests but you also often use nodejs for other code, for example for local utility scripts or build tools.

* If you worked with let's say react or angular or vue or anything of that kind, you actually used nodejs indirectly a lot for all the build processes these languages or frameworks needed because nodejs is a great tool for writing utility scripts.

* You have access to the file system so you can write and read and manipulate files and this allows you to do a lot of utility stuff on your computer that is never exposed to the public.

* In general and that is the most popular thing you do with nodejs though, you use it in the context of web development and server side code. So you use it to run a server and actually and that is an important difference to PHP for example, with nodejs you don't just write the code that is running on your server, you also write the server yourself, so the code that takes the incoming requests and routes them to your well other code. In PHP, you have extra tools like apache or nginx which run the servers which listen to incoming requests and then execute your php code, here nodejs does both.

* We also use it or we therefore also use it to run all our business logic, so not just to listen to incoming requests but to then work with the requests data, work with files, work with databases.

**Alternatives to nodejs**   
* That would be things like Python, also with frameworks like flask or Django or PHP with frameworks like laravel maybe or standalone vanilla PHP of course and more, asp.net, Ruby on Rails, all that stuff, these basically are all replacements for nodejs or nodejs can be a replacement for them.

***

### REPL

There are two different ways of executing your node code:

1. Executing code written in Files

2. Executing code  by writing scripts in CMD (REPL). The REPL is what you use if you just type node into your terminal. REPL stands for:
   * Read => reading user input
   * Eval => evaluating user input
   * Print => outputting a result
   * Loop => returning and waiting for new input

***

### Global Objects

* Nodejs provides handful of functions and objects we can use globally without importing. E.g. `require()`, `__dirname` etc. [complete list](https://nodejs.org/docs/latest-v11.x/api/globals.html)

* If we need any other modules apart from global objects but those modules are part for core Node JS environment, we can always import them. This is how we import packages/modules in Node:
```js
const http = require('http');
```

* **For importing files**: Now a path to one of your files always has to start with `./` for relative path or `/` if it's an absolute path. Core module imports do not need slash. If you omit `./` or `/` at the beginning, it will not look for a local file, so even if you had a file named `http.js`, it would not import this file.
```js
const http = require('http'); // importing core module
const http = require('./http'); // importing a file name `http`
```

***

### Creating Server

*  We'll use that http module and to use it, we need to import it. We do this by creating a new constant and you could create a var or use let too.
```js
const http = require('http');
const server = http.createServer();
```

* `http` has the `createServer()` method which creates a server. This method takes a `RequestListener` as an argument. A `RequestListener` simply is a function that will execute for every incoming request so let's define such a function. 
```js
const server = http.createServer((req, res) => {
    console.log('req :', req);
    console.log('res :', res);
});
```
* The `RequestListener` receives a request which is of type incoming message and a response object, so in short nodejs automatically gives us some object that represents the incoming request and allows us to read data from that request and it gives us an object response which we can use to return a response to whoever sent that request.

* We pass that function to create server and therefore, node will execute this function whenever a request reaches our server. **This is an event driven architecture** nodejs uses heavily.
   * You work a lot with such setups or such code snippets where you tell node if X happens, do Y, so in this case if a request comes, please execute this function.

* To reach that server, we can call and one method is `listen()` that actually starts a process where nodejs will not immediately exit our script but where nodejs will instead keep this running to listen, that's why the method is named like this for incoming requests.
```js
server.listen(4200, 'localhost');
```
* Now `listen()` as you can see takes a couple of arguments, optional arguments, the first one is the port on which you want to listen. Second one is a hostname, by default, this will be the name of the machine this is running on, so for our local machine, this is `localhost` by default.

* By calling `createServer()` method we have registered an event and if you eventually were to unregister and you can do this with `process.exit()`, it would end and we can see that too.
```js
const server = http.createServer((req, res) => {
    console.log('req :', req);
    console.log('res :', res);
    process.exit();
});
server.listen(4200, 'localhost');
```
* Now typically you don't call that in your code because you don't want to quit your server, if it quits people will not be able to reach your webpage anymore but this is important for understanding how this works.

***

### Event Loop

* The **event loop**, this is basically a loop process which is managed by nodejs which keeps on running as long as there is work to do you could say, it keeps on running as long as there are event listeners registered.

* It uses such an event driven approach for all kinds of stuff because it actually executes single threaded javascript. So the entire node process basically uses one thread on our computer it's running on. Now as you might guess if we create a server with nodejs, it should of course be able to handle multiple, thousands, tens of thousands or hundreds of thousands of incoming requests and if it would always pause and then do something with that request, this would not be that great hence it uses this event loop concept where in the end it always keeps on running and just executes code when a certain event occurs so that in general it's always available. 

* It is super fast in handling these requests and actually behind the scenes, it does some multi-threading by leveraging the operating system.

* [Must read article on Event Loop](https://blog.risingstack.com/node-js-at-scale-understanding-node-js-event-loop/)

* [Event Loop Phases](https://medium.com/the-node-js-collection/what-you-should-know-to-really-understand-the-node-js-event-loop-and-its-metrics-c4907b19da4c)

***

### Request

Request object is the object nodejs generated for us with all the data of the incoming request.

#### Request Structure and Methods
   
*  It has several methods, of which three are important: `method`, `url` and `headers`
   ```js
   const server = http.createServer((req, res) => {
      console.log('req url :', req.url);
      console.log('res headers :', req.headers);
      console.log('req method :', req.method);
   });
   ```

#### Sending Responses

* We need to set headers to sent response:
```js
const server = http.createServer((req, res) => {
    res.setHeader('Content-Type', 'text/html');
    res.setHeader('Aakash', 'Goplani');
    res.write('<html>');
    res.write('<head><title>Node JS Basics</title></head>');
    res.write('<body>');
    res.write('<h1>Node JS Tutorial</h1>');
    res.write('</body>');
    res.write('</html>');
    res.end();
});
server.listen(4200, 'localhost');
```
* Now if we go to `http://localhost:4200` we'll see the corresponding response.

* Note: We now also need to tell node once we're done with creating that response and we do this by calling `end()`. We can still call write but this will result in an error because we must not change the response after we ended it because this is basically the part where we will send it back to the client, nodejs will send it back to the client.

* [List of request and response headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)

#### Routing Requests

* Let's say for `/` or `/aakash`, we want to load a page and perform some action. We can do this by parsing the url.
```js
const server = http.createServer(req, res) => {
   const url = req.url;
   if (url === "/" || "/aakash") {
        res.write('<html>');
        ...
        res.write('</html>');
        return res.end();
    }
   ...
}
```
to be precise

and then we define the method,

the http method that should be used and there we previously saw if we expand this, that we get a get request

which is the default if we enter a url,

well here we are not entering a url instead we want to send a so-called post request. There is a limited

set of http words you can use, get and post are the two most important ones. A get request is automatically

sent

when you click a link or enter a url, a post request has to be set up by you by creating such a form,

there also are some other ways by using javascript but we'll ignore them for now.

So in html we create such a form and we defined that the method should be post and this will send a

post request to /message and the cool thing about form is it will not just send such a request,

it will also look into the form, detect any inputs or related elements like selects

we might have

and if we give that input a name which we should, message, it will also automatically put that message

into the request it sends to our server.

So now here when we visit just localhost 3000 slash nothing, we will return a response where

we render this html code.

Now let's also put a return statement in front of res end. This is not required to return a response

but to return from this anonymous function and to not continue this code because we return prior to

it

and this will quit the function execution. And we must do this because I told you that after res end,

we must not call any other res writes or res set headers

but this what happens if we not return because then it would just continue execution with these lines.

I don't want that,

if we make it into the if statement,

we should also quit here,

we should exit out of this function. With this let's restart the server by quitting it with control c and

restarting it with node app.js

and let's reload this page on localhost 3000 slash nothing

and we see my input and the send button here.

Again not super pretty but it's working.

Now let's make sure that if we enter something and we hit send,

we see this, that we now not only see this but that something else happens.

By the way we do see this because now the url is /message and /message does not make

it into this if statement and therefore this code runs.

But we want to do something else

so let's do that in the next lectures.