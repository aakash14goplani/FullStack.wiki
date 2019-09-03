### Topics Covered

[What are Observables](#what-are-observables)   
[Build-in Observables](#build-in-observables)   
[Custom Observables](#custom-observables)   
[Operators](#operators)   
[Subjects](#subjects)   

***

### What are Observables

* Observables provide support for passing messages between publishers and subscribers in your application. Observables offer significant benefits over other techniques for event handling, asynchronous programming, and handling multiple values.

* Observables are declarative - that is, you define a function for publishing values, but it is not executed until a consumer subscribes to it. The subscribed consumer then receives notifications until the function completes, or until they unsubscribe.

* An observable can deliver multiple values of any type - literals, messages, or events, depending on the context. The API for receiving values is the same whether the values are delivered synchronously or asynchronously. Because setup and teardown logic are both handled by the observable, your application code only needs to worry about subscribing to consume values, and when done, unsubscribing. Whether the stream was keystrokes, an HTTP response, or an interval timer, the interface for listening to values and stopping listening is the same.

* [More Reading](https://angular.io/guide/observables).

[^ Back to Top ^](#topics-covered)

***

### Build-in Observables

1. **router.params.subscribe()**

   * Observables are constructs to which you subscribe to be informed about the changes in data because remember, observables are that stream of data and whenever a new data piece is emitted, our subscription will know about it.

      ```js
      this.route.params.subscribe(
         (param: Params) => {
           this.server.id = +param.id;
         }
       );
      ```

   * In this case, `params` is the observable, it's a stream of route parameters and that stream gives us a new route parameter whenever we go to a new page, whenever that parameter in the URL changes and then here in this function we pass to subscribe, we get the new params and we can extract our relevant param, in this case the ID param from that.

2. **interval.subscribe()**

   * I want to build my own observable here in `ngOnInit()` and for that, we can import from `RxJS` package. `RxJS` package gives us different ways of creating a new observable and one of them is the `interval()` method.

   * You can just import `interval` from `RxJS`, you can call interval and pass in a number and that is a bit like the set interval where you pass a number in milliseconds that will fire an event every x milliseconds. So if I pass 1000 here, then every second, a new event will be emitted.

      ```js
      import { interval, Subscription } from 'rxjs';
      ...
      incrementerSubscription: Subscription;
      ...
      ngOnInit(): void {
         this.incrementerSubscription = interval(1000).subscribe(
            (count) => {
               console.log('count: ', count);
            }
         );
      }
      ```

   * Now this gives us an observable and therefore, we can subscribe to the observable, I'm passing an anonymous function here to subscribe, that's the first argument we can pass to subscribe, it's the handler for all the data values that are emitted.

   * So here, we have interval which will fire a new value every second and in this function here, I will simply console log count.

   * Now when I navigate away to other component, you see that this keeps on counting and that is something you have to be aware of, observables don't necessarily stop emitting values just because you're not interested in them anymore.

   * There are certain observable that emit a value once and they're done, like for example an HTTP request where you get back a response, but there are other observables that keep on emitting values and to stop that and therefore to prevent memory leaks, which you would otherwise introduce if that keeps on emitting whilst you're not interested in it anymore, you should unsubscribe from any observable in which values you are no longer interested.

   * That's really important because before we do that, watch what happens if I go back to the main page. I'm on component 2, I was on main component before, now I go back to main page and what you now see is a new observable started. So we have the old one going on and a new one and of course we can repeat that. We get more and more of observables counting and that of course is very bad. If that happens behind the scenes, you quickly run out of resources and you slow down your app, you introduce a memory leak here because your memory gets occupied a lot by data you don't need.

      ```js
      ngOnDestroy(): void {
         this.incrementerSubscription.unsubscribe();
      }
      ```

   * We clear that subscription and therefore we prevent memory leaks because we're not keeping old subscriptions around. Now if you save that and reload the app, you see our observable starts again but if I navigate away, we get no new values. If I go back, it starts at zero again but the old observable is dead because we unsubscribed and that's an important step.

   * Common Question - We unsubscribe here, why don't we unsubscribe in the `params` observable, here where we also set up a subscription? - Angular does that for you. For the observables provided by Angular, you don't need to unsubscribe mnually here,

[^ Back to Top ^](#topics-covered)

***

### Custom Observables

So I promised you a custom observable, to understand its internals and what I gave you was interval.

Now it's closer to a custom observable because it's not coming from some Angular feature but still, this

of course is kind of a utility function that gives us a predefined observable that fires a number every

second.

Well actually, we can rebuild this manually.

Let's comment out this code and let's build a real custom observable now.

I'll store that in a constant and I'll name it custom observable or custom interval observable,

you can of course pick any name you want and to create a new observable,

we can simply import observable, the type itself from RxJS.

Now you can use observable and call a create method on that and this will do what it sounds like,

it creates a new observable.

Now create actually takes a function and I'll pass in an anonymous arrow function here, like this which

will get an argument automatically, RxJS will pass in that argument for us

and that argument is a so-called observer.

Now what's an observer?

Now you heard about the observer in the first video of this module. The observer in the end is a part

that is interested in being informed about new data, about errors or about the observable being completed.

Now our job here is to tell the observer about new data, about an error or about the observable being

completed. Here,

we're not responsible for listening because the observer is the listener, here

we get that listening part as an argument and we need to tell it

once we're done, once new data is there and so on.

So in this anonymous function, we can now use the regular set interval method and set an interval of

one second let's say as before.

Now this again receives an anonymous function,

it's the normal set interval method, nothing special about that and inside of set interval here, we can now

call console log or do whatever we want

or simply use our observer

and there, we now got methods like next. We can call next here to emit a new value

and that is important.

The observer has a couple of important methods,

next is one of them,

error is another of them, so that would be the one you use to throw an error and complete is one

to let the observer know that you're done. Here however, we use next and to also have an incrementing

number here,

we can simply introduce a variable, count which starts at 0, inside of our set interval,

we then simply pass this on to next and we then increment count by 1.

So now here count starts at zero, we increment it by 1 whenever set interval fires and we let our observer

know about that new data here.

Now we can also subscribe to our custom observable and I'll do this in the same place here,

in ngOnInit,

of course you could do this in other places too

if this were stored in a service or in a property of that component simply. So here I can call subscribe

and to subscribe,

you pass the same thing as before, a function that simply accepts that data we're emitting.

So in this case, we could name it count again or to avoid naming confusion, simply name it data, whatever

you want

and here I will now console log that data, just as before.

Now let's save that all and let's wait for this page to reload

and again you see the same result as before

but now we built our own interval observable and this is roughly what's happening under the hood here

for the built-in interval observable too.

It's giving us an observable, which will essentially fire for every x milliseconds we defined and it

lets our observer know about that new data and that's what's happening here too

and if I navigate away, then we got a problem here because I tried to call unsubscribe of undefined

because I don't store my subscription of course that should be done here,

so in my firstObsSubscription, I'll now store that subscription again, simply by storing the result of

subscribe and its subscription again.

So now with that, if that reloads and I navigate away,

that works without issues again,

if I go back, a new observable starts.

So this is working and this is a real custom observable and this shows us how to emit new data

but what about errors and completing the observable?

I mentioned this as well.


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ERRORS & COMPLETE

Emitting new data is arguably the most important thing observables do and in I'd say 99% of all

cases, when you subscribe,

you'll pass that first argument where you are interested in the data you are getting

or maybe it's 90% because there is one other important use case too, especially when we think

about things like HTTP requests and that is error handling. This counter here can't fail,

there is no error that could occur here

but that's a different story

if you're sending HTTP request which we will later do. So here of course we can also fake an error,

we can simply throw one and define our own condition when we want to do that.

Now to do that, we could for example check if count is greater than three,

so if that occurs, then we'll first of all still emit that new data with the next method but then

we'll also use the error method to throw a new error here.

So here, I'll create a new error object, count is greater three, which of course is a horrible event that

definitely is worth an error.

Now if we do that and I save everything, let's see what happens,

it starts counting again and as soon as we exceed three, we get an error here right,

we get our error that

we defined and you see that the observable now stops emitting.

It actually gives us four which makes sense because that's the last value it emits

before this condition is true but there are no other values emitted because whenever an observable throws

an error, it cancels, it's done,

it will not emit any other values, it dies

so to say and therefore in that case, you also don't need to unsubscribe.

You still can unsubscribe if you navigate away,

you'll not get an error but it's not necessary because it was dead anyways but you might not have

known that when you unsubscribed,

so unsubscribing is not an issue.

Now this is how you can throw an error

and of course, it's more important to not just throw them, that most of the time will be done for you

when you're using some built-in Angular functionality that can fail, like HTTP requests but it's important

to know how to handle that and for that, you can pass another argument to subscribe.

Thus far, we passed the first argument which is this data function,

the second argument would be our function that gets called when an error occurs and we'll get the error

as an argument there.

Now of course the simplest thing we can do here is that we log that error to the console but obviously

you could do way more than that,

you could send it to your own back-end and store it in a database there, you can show an error message

and alert to the user.

Let's actually do that,

let's show an alert and let's show the error message here in the alert.

So that's what we're doing here,

we're logging it to the console, we're showing an alert and now it starts counting again and as soon as

we exceed three,

here you go,

now we get our alert and you see we don't have that red error here on the right anymore,

instead it's now a regular console log because that's what we're doing.

So now we're handling that error and that of course is also an important part. Now handling errors is

nice

but what about completing the observable? I told you that throwing an error actually cancels the

observable and lets it die

but completing it is something different,

completing can be a normal process in an observable. Now our interval by default doesn't complete, it

will emit new values until the end of time and HTTP requests on the other hand will complete,

it completes whenever a response by the server is there

and of course here when we're building our own observable from the ground up, we can also complete

this manually. In the end,

we are defining how our observable behaves, our event source is the set interval

we have wrapped in our observable and therefore before we throw an error let's say, we can also add another

condition, say if count is equal to two,

well then we simply call observer complete and there, you don't need to pass any arguments. Now when you

call complete, the observable will really come to a halt and you can see that if you now reload, it logs

zero, it logs one, it logs two and that's it, doesn't log anything else, doesn't reach our error condition

because we complete the observable before it gets there and that is important to understand and

to keep in mind, whenever an observable completes, it really is done,

there are no other values emitted thereafter, which kind of makes sense because it completed.

Now if you want to react to that completion, you can add a third arguments to the subscribe method and

that is your completion handler function.

It's a function that gets no arguments because completing doesn't pass any arguments and it's simply

a function where you can do some cleanup work or whatever you need to do

and here I'll just log completed. Also important,

you don't need to unsubscribe

if your observable did complete but again, you might not know that here in ngOnDestroy

so you can still do that without getting errors. So if I reload,

now we see our logs again and after the two, we see completed. Now also worth noting though and important

to keep in mind,

you might think that complete, so that complete function here also fires when you're getting an error,

after all the observable does finish after throwing an error,

right?

Well that's not the case.

If we change the complete condition here temporarily to let's say to 5 let's say

and therefore, this will happen after this condition which actually will throw an error,

you will see something that might surprise you.

We see our normal output here and then we get that error

and that's it.

What you don't see anywhere is our completed log,

so this here never gets logged and that's just one important characteristic you have to keep in mind

about observables. When it cancels due to an error, then that's a different thing than when it completes.

An error cancels the observable,

it does not complete it, technically in both cases, no new values are emitted but regarding the functions

that get called here, there is a difference.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

MORE

That was a lot of talking about observables but now we have an example of an observable and how

it behaves under the hood.

However I know that this can look even more confusing and you might ask yourself, well when do I write

this code

because that's nice about the interval but come on, I don't need that interval that often

in my application and you would be right and by the way if you needed one, you'd of course use the built

in interval function and not build your own one.

So what's the idea behind that example?

The idea is that you understand what happens inside of an observable. Whenever you subscribe and you

set up your different handler functions here, RxJS in the end merges them all together into

one object and passes that object, the observer to the observable and inside of the observable, it will

then interact with the observer and let the observer know about new data and errors and so on

and that is how your functions get called.

However, you rarely, very very very rarely build your own observables.

More often, you use observables that come with libraries like Angular, like the route params observable

we already used. Under the hood, that in the end is a custom observable built by the Angular team but

of course you just use it like that.

You rarely build your own ones but still, it's super important to understand how they work under the

hood and in the end, they all work a bit like that.

They wrap some event source,

in this case it's set interval,

in other cases it could be an Ajax request or a click listener or whatever it is and they give you data

or possibly also errors or the complete event and you will mostly use subscribe and pass in functions

that deal with that data or those errors.

[^ Back to Top ^](#topics-covered)

***

### Operators

* Operators are the magic feature of the `RxJS` library and they are the thing that really turn observable into awesome constructs, as it allows you to transform it or filter out certain data points.The data points first of all reach these operators that transforms the data and then you can use this processed data in your subscription/ function.

* Example - Let's say here in our application, we get our values - 0, 1, 2, 3. Now I am not interested in these values but I want to have some text, e.g 'Round 0', 'Round 1'... i.e. I want to use that count add one and add the word 'Round ' in front of it.

* Here we can use Operators. You can use them on any observable, like our custom interval observable, by calling a method called `pipe()`. Every observable has a `pipe()` method, the `pipe()` method is built into `RxJS`.

* Here we will demonstrate use of map operator. We simply call map as a function inside of pipe here and map in turn takes a function as an argument. 

* In map, we now have to return new data, that can of course be the unchanged old data in which case that map operator is totally useless but it can also be transformed data, like for example `'Round ' + count`.

   ```js
   this.customSubscription = customObservable.pipe(map(
      (data: string) => {
        return 'Round ' + data;
      }
    )).subscribe(
      (data: string) => {
        console.log('data: ', data);
      }
   );
   ```

* With pipe, we can add one or more operators, if you have more than one, you simply add them as arguments here to the pipe method, so the pipe method takes an unlimited amount of arguments and each argument would be an operator imported from `rxjs/operators` and you can add as many as you want and they will execute after each other and do different kinds of stuff on the data.

* Let's take example of filter, we would simply add it here separated by a comma in front of map as an extra argument here and filter also gets the data inside of that anonymous function, and finally we now have to return `true` or `false` which decides whether that data point will continue in that chain, so whether it will reach map and thereafter, the subscription or whether it will be dropped, in which case it will neither reach map nor the subscription.

   ```js
   this.customSubscription = customObservable.pipe(filter(
      (data: string) => {
        return (data !== undefined && data !== null && data.length() > 0);
      }), map(
      (data: string) => {
        return 'Round ' + data;
      }
    )).subscribe(
      (data: string) => {
        console.log('data: ', data);
      }
   );
   ```

* [More on Operators](https://www.learnrxjs.io/operators/)

[^ Back to Top ^](#topics-covered)

***

### Subjects

* I want to communicate or pass data between two components, what methods do I have? - Well with a service and an event emitter for example, this works but this is the old approach better one, a more recommended one and that new approach, the better approach uses a subject. 

* Subject is something we import from `RxJS`, instead of `EventEmitter`, you now create a subject here. Other than that, it's pretty similar though, it's a generic type where you define which data will eventually be emitted.

   ```js
   import { Subject } from 'rxjs';
   ...
   // userStatus = new EventEmitter<boolean>();
   userStatus = new Subject<boolean>();
   ```

* We also use it very similarly, in the component we don't call `emit()`, you call `next()`. We know observables, we can subscribe but they're rather passive. A subject is different, you can subscribe to it but it's more active because you can actively call `next()` on it from outside. In the last section, in observable, we also called `next()` but that was from inside the observable when we created it.

   ```js
   // this.userService.userStatus.emit(this.userActive);
   this.userService.userStatus.next(this.userActive);
   ...
   subjectSubscription: Subscription;
   ngOnInit() {
     this.subjectSubscription = this.userService.userStatus.subscribe(
       (userStatus: boolean) => {
         this.activateUser = userStatus;
       }
     );
   }
   ```

* A subject is recommended way for component communication. Don't use event emitter, use subjects they are in the end a bit more efficient behind the scenes. 

* You can also now incorporate all these operators because a subject in the end also is kind of an observable.

* One important note, just as with your own observables, you should unsubscribe to your subjects though whenever you don't need them.

   ```js
   ngOnDestroy(): void {
     this.subjectSubscription.unsubscribe();
   }
   ```

* Now one important note about subjects as a replacement for event emitters, this only counts if you're using them as cross component event emitters, where you manually call next or previously emit. You don't use subjects instead of event emitter when you're using `@Output`. So in a component if you're using `@Output` here with your own event, you still use the Angular event emitter, you're not using subject there because the subject is not suitable for that, there you need the Angular event emitter.

[^ Back to Top ^](#topics-covered)

***

### Reference

[Official Docs](https://rxjs-dev.firebaseapp.com/)   

[RxJS Series](https://academind.com/learn/javascript/understanding-rxjs/)   

[Updating to RxJS 6](https://academind.com/learn/javascript/rxjs-6-what-changed/)   