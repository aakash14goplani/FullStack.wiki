### Topics Covered

[Introduction](#introduction)   
[REPL](#repl)   
[Creating Server](#creating-server)   
[Life Cycle](#life-cycle)   

***

#### Introduction

* We have our users using a client computer with a browser, their mobile phone with a browser and there we can use html, css javascript in the browser to create webpages. Now they visit a page, mypage.com and they send a request to do so, for example by entering a url in the browser, a request is sent to that url. Now there, this server comes into play.

* We got our server, some computer running in the Internet which has the IP associated with that domain which is automatically resolved for us and on that server, we then want to execute some code that does something with the incoming request which the browser then in turn can display.

* Now on the server, we typically do tasks that we can't or don't want to do from inside the browser for performance or security reasons.
   * We connect to databases for example to fetch and store data.
   * We do user authentication which we obviously can only do on a place the user can't access to make it more secure and avoid it being hacked.
   * We do it for input validation to see if a user entered a correct e-mail address, the browser can always be tricked, users can even edit their browser side code. You can open the developer tools and start working on that page you're on but the server is of course sheltered from that, the user can't access it.
   * And in general, we have our business logic on the server. Everything our user shouldn't see which takes too much time to run in the browser, where we obviously want to deliver a fast user experience or anything of that kind and that is where we use nodejs.

* This is where we use the many features nodejs gives us and this is how we indirectly allow our users to work with the server through that request response pattern, the direct access is not available.

![Image_1](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Node/introduction_1.png)

* One important side note at this point of time, nodejs is not limited to running code on a server, we can execute any javascript code with nodejs and often that is code that runs on a server and is executed upon incoming requests but you also often use nodejs for other code, for example for local utility scripts or build tools.

* If you worked with let's say react or angular or vue or anything of that kind, you actually used nodejs indirectly a lot for all the build processes these languages or frameworks needed because nodejs is a great tool for writing utility scripts.

* You have access to the file system so you can write and read and manipulate files and this allows you to do a lot of utility stuff on your computer that is never exposed to the public.

* In general and that is the most popular thing you do with nodejs though, you use it in the context of web development and server side code. So you use it to run a server and actually and that is an important difference to PHP for example, with nodejs you don't just write the code that is running on your server, you also write the server yourself, so the code that takes the incoming requests and routes them to your well other code. In PHP, you have extra tools like apache or nginx which run the servers which listen to incoming requests and then execute your php code, here nodejs does both.

* We also use it or we therefore also use it to run all our business logic, so not just to listen to incoming requests but to then work with the requests data, work with files, work with databases.

* Alternatives to nodejs would be things like Python, also with frameworks like flask or Django or PHP with frameworks like laravel maybe or standalone vanilla PHP of course and more, asp.net, Ruby on Rails, all that stuff, these basically are all replacements for nodejs or nodejs can be a replacement for them.

***

#### REPL

* There are two different ways of executing your node code.

* One way of executing it is the REPL. The REPL is what you use if you just type node into your terminal. REPL stands for:
   * Read => reading user input
   * Eval => evaluating user input
   * Print => outputting a result
   * Loop => returning and waiting for new input

* The alternative to running codes is that you execute files.

* When you execute files, we write our code in advance and we can always execute it and when we build a real app, we want to save our code of course in files which we can then deploy in the end which we could share with other developers and where we can also pause our work and pick up later and where we never lose the code we write. But the REPL is a great playground because we can use that to run some commands, to try out certain things because we execute code as we write it.

***

#### Creating Server

* Now I want to create a server through nodejs. We need to import some functionality because the way javascript works both for the browser and nodejs, there is a handful of functions and objects we can use globally without importing anything into the file but generally, most functionalities aren't available by default, to not pollute our global namespace with all these reserved keywords and names basically and also to make it very obvious in each file on which functionalities this file depends and thus far, this file does not depend on anything.

* Now there are a couple of core modules nodejs ships with and as you can also install third party modules which do not ship with node. We'll use that http module and to use it, we need to import it. We do this by creating a new constant and you could create a var or use let too.
```js
const http = require('http');
```
* Now this is simply the way you import files in nodejs, `require` either takes a path to another file. By the way, a path to one of your files always has to start with `./` for relative path or `/` if it's an absolute path. Core module imports do not need slash. If you omit `./` or `/` at the beginning, it will not look for a local file, so even if you had a file named `http.js`, it would not import this file.

* So now we got this imported and now we can start using functionalities from that global module
```js
const server = http.createServer();
```

* Most importantly, it has the `createServer()` method which creates a server. This method takes a `RequestListener` as an argument. A `RequestListener` simply is a function that will execute for every incoming request so let's define such a function. 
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

***

#### Life Cycle

In the last lecture we wrote our first little nodejs server.

Now this server is not doing all it should do,

it's not returning a response for example but it's generally showing us how we do create server side

code with nodejs and how we do create our own servers.

Now let's understand what happened there,

we executed that file with node app.js

because our file was named app.js and this essentially started the script where nodejs went through

the entire file, parsed the code, registered the variables and functions and so on,

so it basically read our entire code and started executing it.

But then something important happened,

we never left that program, right.

The reason for this is an important concept in nodejs called the event loop, this is basically

a loop process which is managed by nodejs which keeps on running as long as there is work to do

you could say, it keeps on running as long as there are event listeners registered and one event listener

we did register and we never unregistered is that incoming request listener we passed or we set up with

the help of create server.

We passed a function to create server

and that is basically an ongoing event

listener, one we didn't unregister from and we shouldn't because our server should of course stay up

and running.

So our core node application basically is managed by this event loop, all our code is managed by this

and as I mentioned, nodejs uses such an event driven approach for all kinds of stuff, not just for managing

that server but that is of course a crucial part

but you will see it a lot throughout this course,

for example when we later access a database, you will see that there we also basically send that please

insert some data request and then we register some function that should be executed

once it's done. And nodejs uses this pattern because it actually executes single threaded javascript. So the

entire node process basically uses one thread on our computer it's running on.

Now as you might guess if we create a server with nodejs, it should of course be able to handle multiple,

thousands, tens of thousands or hundreds of thousands of incoming requests

and if it would always pause and then do something with that request, this would not be that great

hence it uses this event loop concept where in the end it always keeps on running and just executes

code when a certain event occurs

so that in general it's always available. And whilst this might still sound like ok but if I got two incoming

requests, it needs to handle two events,

well it is super fast in handling these requests and actually behind the scenes, it does some multi-threading

by leveraging the operating system. But this event loop is a core thing you have to keep in mind that

nodejs basically has an ongoing loop as long as there are listeners and create server creates a listener

which never stops

but if you eventually were to unregister and you can do this with process.exit, it would end and

we can see that too.

If we go back to our code and after this line, we type process.exit and execute this function and

we clear our console and we now repeat node

app.js, you see

it's now still running because this function never executed,

we had no incoming request yet. But if we now reload this page, localhost 3000, you see we still log

that request but then we're back in a new line in the terminal because now it did quit that process,

it didn't before but now it did.

It did quit that process with the help of process.exit.

Now typically you don't call that in your code because you don't want to quit your server, if it quits

people will not be able to reach your webpage anymore but this is important for understanding how this

works.

Process.exit basically hard exited our event loop and therefore the program shuts down because there

was no more work to do,

nodejs saw that there is no more work to do

and it basically closed the program and gave control back to our terminal here.

So this is how we execute such a nodejs file and how we generally create such a server and what nodejs

does behind the scenes,

let's see how we can now also work with the request and with the response object we have in that anonymous

function here.