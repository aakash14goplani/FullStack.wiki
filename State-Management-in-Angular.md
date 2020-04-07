**Topics Covered**

* [Application State](#application-state)
* [NgRx](#)
* [Reducers](#)
* [](#)
* [](#)
* [](#)
* [](#)
* [](#)

***

### Application State

- A state is just the representation of your data at a given time i.e. status of your data at time t. 

- Example: You've an application in which a service would be there to manage the core data. You have multiple components that produces or utilized that data. This data is important for your application as it is controlling what's visible on the screen, that is your application state and this application state is lost whenever your application refreshes

- You can resolve this by adding a backend service which is persistent and stores the state of your application at regular intervals. Each time your app loads or gets refreshed it could pull the data from persistent service and display that to user.

- Now what's the problem with this approach? Simpler / smaller apps are fine with how we already manage state, by using components and services. If you have an app that becomes bigger and bigger and your state depends on many components at the same time and many components depend on the service and so on, then you could end up in state management nightmare.

- It's hard to maintain the app because it's hard for you to tell where exactly am I managing this piece of information and maybe even changing a piece of information could accidentally break your code.

- One solution is to use RxJs: Observables that allows us to create a streamlined state management experience. With RxJS:
   - we can react to user events or to application events like some data fetching
   - we can react to state changing event like an event where we want to update some data or some information in our app by using observables 
   - we can emit or next a new data piece there and maybe use operators to even transform data in the way we want it and then listen to such state changes in other parts of the application where we need it to then update the UI.

***

### NgRx

- 