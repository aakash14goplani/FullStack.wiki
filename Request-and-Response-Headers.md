Request object is the object nodejs generated for us with all the data of the incoming request. Similarly Response object is the object that you can update/manipulate per requirements and send to end source.

### Topics Covered

* [Request Structure and Methods](#request-structure-and-methods)
* [Sending Response](#sending-responses)
* [Routing Requests](#routing-requests)
* [Redirecting Requests](#redirecting-requests)
* [Parsing Request Data](#parsing-request-data)

***

### Request Structure and Methods
   
*  It has several methods, of which three are important: `method`, `url` and `headers`
   ```js
   const server = http.createServer((req, res) => {
      console.log('req url :', req.url);
      console.log('res headers :', req.headers);
      console.log('req method :', req.method);
   });
   ```

***

### Sending Responses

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

***

### Routing Requests

* Let's say for `/` or `/aakash`, we want to load a page and perform some action. We can do this by parsing the url.
```js
const server = http.createServer(req, res) => {
   const url = req.url;
   if (url === "/" || url === "/aakash") {
        res.write('<html>');
        ...
        res.write('</html>');
        return res.end();
    }
   ...
}
```

* If we want to intercept a request at `/` and the method must be POST
```js
const server = http.createServer(req, res) => {
   const url = req.url;
   const method = req.method;
   if (url === "/" && method === "POST") {
        res.write('<html>');
        ...
        res.write('</html>');
        return res.end();
    }
   ...
}
```

* **Importance of return statement:** 
   * This is not required to return a response but to return from this anonymous function. 
   * And we must do this because we must not call any other `res.write()'s` or `res.setHeader()'s` but this what happens if we not return because then it would just continue execution with remaining lines.

***

### Redirecting Requests

* To redirecting a request, we set the response code to 302 and set the header `Location` to the target URL where the user should be redirected to, in this case, it is `/`.
   ```js
   const server = http.createServer(req, res) => {
      const url = req.url;
      const method = req.method;
      if (url === "/" && method === "POST") {
          res.statusCode = 302;
          res.setHeader('Location', '/');
          return res.end();
       }
      ...
   }
   ```
* And important, as before return this so that we don't execute remaining lines otherwise we will get an error.

***

### Parsing Request Data

* The incoming data is basically sent as a stream of data. The request is simply read by Node in chunks in multiple parts and in the end at some point of time it's done/completed then we can start working on these individual chunks.

* To work with these incoming chunks, you use a buffer which is simply a construct that allows you to hold multiple chunks and work with them. 

* We do this by going to our request and registering an event listener. The event I want to listen to here is the **data event** that will be fired whenever a new chunk is ready to be read. The second argument here is a function that should be executed for every data event i.e. for every incoming data piece.
```js
const body = [];
req.on('data', (chunk) => {
   body.push(chunk);
});
```

* Now we need to register another event listener and that is the **end listener**, this will be fired once it's done parsing the incoming requests data or the incoming requests in general. Here it will again execute a function we define as a second argument and in this function, we can now rely on all the chunks being read in and they're all stored in the body now.
```js
return req.on('end', () => {
   const parsedBody = Buffer.concat(body).toString();
   fs.writeFile('message.txt', parsedBody.split('=')[1], (error) => {
      if (!error) {
         res.statusCode = 302;
         res.setHeader('Location', '/');
         return res.end();
      } else {
         console.log('error occurred: ', error);
      }
   });
});
```

* Now to interact with this we now need to buffer them. So here I'll now create a new constant, `parsedBody` and there I will use the buffer object which is available globally, to concat my data chunks. So this will in the end create a new buffer and add all the chunks from inside my body to it.

***

We already achieved a lot in this section.

And I noted all this code looks kind of intimidating and no worries it will become much easier but I

find it super important to learn it the hard way first so that you'll never forget what's happening

behind the scenes.

Now one crucial thing which I note that people often struggle with is that the order of execution of

your code here is not necessarily the order in which you write it.

For example this year will actually execute after this code so it will even execute after we already

sent the response.

This has two important implications for one sending the response does not mean that our event listeners

here our debt.

They will still execute even if the response is already gone.

But it also means that if we do something in the event listener that should influence the response this

is a wrong way of setting it up.

We should then also move the response code into the event listener.

If we had such a dependency.

But it also means that it's super important to understand that we request on or code like HTP create

server.

These are some examples where no chase uses a pattern where you pass a function to a function and node

will execute DS passed in functions at a later point of time which is called asynchronously.

Now it's not always the case that a passed in function is necessarily executed at a later point of time

but no J has used this pattern heavily and for the course of course lets you know when this is to case

and when node executes something asynchronously in such cases.

No chance won't immediately run that function.

Instead what it does when it first encounters this line is it will simply add a new eventless listener

internally it manages all these listeners internally.

In this case for the end event on the request which will be triggered automatically once no change is

done.

Parsing the request so does this something no chase does for you.

And it will then call that function for you.

Once it is done so in the end you can think of this like no chase having some internal registry of events

and listeners to these events and a function like this is such a listener and when served something

happens so when no chance is done parsing your request it will go through the registry and see.

I'm done with the request so I should now send the end events.

Let's see which listeners I have for that and will then find this function and any other functions you

might have registered for that and will now call them but it will not posti average code execution and

that is so important to understand.

So for example here now since I moved the return response and into this function the flow is like this.

It will now reached as if statement and if these conditions are met it will go inside of it.

It will then register DS to handlers and not immediately execute these two functions.

Instead the functions are just registered internally in it's event emitter registry and then it will

jump straight away to the next line and therefore right now if I would restart my server and save to

code and restart my server here.

You will see that if I enter something here I actually get redirected to this page or not even redirect

it as you can see.

There is no 300 status code instead of just Lote's this page because it executes these lines because

as I'm now mentioned multiple times it will not execute just right away.

And this return statement will therefore not quit this overarching function here.

Instead it just registers this callback and immediately moves onto the next lines.

And it would eventually execute this line but that is already too late.

Which is also why we get the cannot set hetero's error here because it already moved the long and executed

this code.

When all of a sudden the parsing of the request finished and it executed this code and tried to again

send a response which obviously is too late because it already did here.

Now I know that this is hard to wrap your head around but it is a crucial concept that you can register

code functions which run sometime in the future but not necessarily right now.

And therefore the next line of code this code here can run or will run before this code simply because

it is just a callback to be called sometime in the future.

And this set up is important because otherwise node would have to pause until it's done pause until

it wrote the file and if it does that it will simply slow our server down and it's not able to handle

our incoming requests or do anything of that kind until it's done.

And that is not what we want.

We don't want to block our code execution.

We always want to be in that wait for new events loop the event loop and then only execute code once

it's to be executed and never block that event loop for too long of a time.

And this is why we have this setup and this has one implication for this line and for this line application

for design is that we reach a too early.

So to a white this we should actually return here.

We simply return request on so that this gets executed.

But the line thereafter doesn't.

And the important application about this line will be discussed in the next lecture.