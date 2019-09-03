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


[^ Back to Top ^](#topics-covered)

***

### Operators


[^ Back to Top ^](#topics-covered)

***

### Subjects


[^ Back to Top ^](#topics-covered)

***

### Reference

[Official Docs](https://rxjs-dev.firebaseapp.com/)   

[RxJS Series](https://academind.com/learn/javascript/understanding-rxjs/)   

[Updating to RxJS 6](https://academind.com/learn/javascript/rxjs-6-what-changed/)   