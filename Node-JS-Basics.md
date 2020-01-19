### Topics Covered

[Introduction](#introduction)   
[REPL](#repl)   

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