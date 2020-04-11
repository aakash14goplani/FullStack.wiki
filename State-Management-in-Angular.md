**Topics Covered**

* [Application State](#application-state)
* [NgRx Redux](#ngrx-redux)
* [Creating Reducer](#creating-reducer)
* [Adding Action](#adding-action)
* [Adding NgRx Store](#adding-ngrx-store)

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

### NgRx Redux

- The RxJS driven approach has some issues like:
   - your state can be updated from anywhere because you maybe failed to set up a clear flow of data.
   - your application state is mutable i.e. there might be cases where your state is intended to change, your code in there might not update state of data like example if you only change a property of an object, the overall object didn't change and therefore such a state change might not get picked up.
   - handling side effects i.e. things like HTTP requests, it's unclear where this should happen - should you write the code for sending them in a component? Should you do it in a service?
   - It does not enforces a specific strict pattern which we should follow to avoid above problems

- That is where NgRx: Redux will be helpful. Redux is a state management pattern, it's also a library that helps you implement that pattern into any application.

- The idea behind Redux is that you have one central **store** in your entire application that holds your application state. So think of that as a large JavaScript object that contains all the data and different services and components, can still interact with each other but they receive their state from that store, so that store is the single source of truth that manages the entire application state.

- State is not just received, you sometimes also need to change the state, and for that in the Redux world, you dispatch so-called **actions**. An action is the end also just a Javascript object with an identifier basically identifying the kind of action you want to perform and optionally if that action needs some extra data to complete then you can have that data in the action that is supported by Redux.

- Now that action doesn't directly reach the store, instead it reaches a so-called **reducer**. Now a reducer is just a function that gets the current state which is stored in the store and the action as a input, passed in automatically by the Redux library. 

- You can have a look at the action identifier to find out which kind of action it is, for example add a recipe or delete the recipe and then perform code on the state which you also got as an argument to update that state, however in an immutable way i.e. by copying it and then changing the copy because ultimately, the reducer returns a new state, so it returns a copy of the old state that will have been changed according to the action and that state which is returned by the reducer then is forwarded to the application store where this reduced state, again the state was edited immutably, so without touching the old state instead copying it and then editing the copy, so where this reduced state is then overwriting the old state of the application.

![Redux Flow](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Angular/redux_flow.png)

- That is the Redux pattern and as you can see, it enforces a pretty clean and clear flow of data. We only have one place in the app where we store our data and we only edit it through actions and reducers and we received the state through subscriptions which we can setup.

- Now if you were using Angular, you could also use the Redux library, it's not restricted to be used with ReactJS only but NgRx is in the end just Angular's implementation of Redux.

- NgRx for Redux comes with 
   - injectable services so that you can easily access your application store in any part of your app by simply injecting it.
   - it also embraces RxJS and observables, so all the state is managed as one large observable
   - it handles side effects i.e. helps in managing HTTP requests 

![NgRx flow](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Angular/ngrx_flow.png)

**Point to Remember**
*In Redux, you only may execute synchronous code, so you must not and you can't send any asynchronous HTTP requests from inside a reducer function*.

***

### Creating Reducer

* Installing core NgRx package: `npm install @ngrx/store`

* Reducer is a simple function that takes initial state and action to be performed on state as input.
   ```js
   export function shoppingListReducer(state, action) {}
   ```

* Initial state is basically data present when the app loads initially. We could have some default values stored in an array as initial state of data:
   ```js
   const initialState = {
      ingredientsModelArray: [
        new Ingredients('paneer', 4),
        new Ingredients('paratha', 1),
        new Ingredients('mix-veggies', 4),
        new Ingredients('spices', 3)
     ]
   };
   ```

* We can assign this initial state to reducer function
   ```js
   export function shoppingListReducer(state = initialState, action) {}
   ```
   * This is ES6 syntax wherein you can assign a default/initial value to an function parameter if it is set to empty or null.

* Now we need to perform operations based on input action type. So we can associate action to type `Action` from `@ngrx/store` and perform multiple operations based on action type.
   * Action should always be performed on copy state and not the original state and after performing operation we should always return the updated state.
   ```js
   import { Action } from '@ngrx/store';
   ...
   export function shoppingListReducer(state = initialState, action: Action) {
      switch (action.type) {
        case 'ADD_INGREDIENT': 
            return {
                ...state,
                ingredientsModelArray: [...state.ingredientsModelArray, action]
            };
      }
   }
   ```
***

### Adding Action

* Actions always needs to be dispatched to the Reducer with certain identifier that states the type of action that needs to be performed on State and optionally a payload i.e. additional data that will be required to update state.

* So we need to first define our Action with all required parameters. In the newly created file, the first step would be to export all identifiers. In our example that will be 'ADD_INGREDIENT':
   ```js
   export const ADD_INGREDIENT = 'ADD_INGREDIENT';
   ```
   and make adjustments in the Reducer accordingly:
   ```js
   import { ADD_INGREDIENT } from './shopping-list.actions';
   ...
   case 'ADD_INGREDIENT': ...
   ```

* The second step is to export something that describes our Action. So here we can create a class `AddIngredient`, this name specifies what our Action actually does and implement the interface `Action` from `@ngrx/store`
   ```js
   export class AddIngredient implements Action {}
   ```

* The `action` interface forces you to add variable `type` of string. This will act as the identifier of your action. You can append this with `readonly` property which ensures that this is read-only and cannot be over-written.

* We can add second property called `payload` that will hold the additional data required to update state.
   ```js
   export class AddIngredient implements Action {
    readonly type: string = ADD_INGREDIENT;
    payload: Ingredients;
   }
   ```
***

### Adding NgRx Store

With the action added, back to the shopping list reducer. Here I'm already handling the

add ingredient case which I'm importing from the shopping list actions.

Now we can also rewrite this import which is not a must but kind of a convention you also see in a lot

of demos and tutorials. Since we export more than just this constant here,

we also export this class here, this add ingredient class into action file, we can import everything from

that file with the star and I don't just want to import it like this but we always have to add an as

keyword and give this an alias to group all the things that are imported from that file into one object

under which we can access them in this file

and here, I'll simply name this shopping list actions.

So this is my shopping lists actions object here,

of course you could name this differently if you wanted to and now we get an error here for add ingredient

because I'm not directly importing this anymore,

so here we can now just say shopping list action.

add ingredient, this is the case we want to check for, this is the constant that holds this identifier.

We also can be more specific about the action we're getting here now,

the action here would be our add ingredient action, so we can set this equal to the type of shopping

list actions.

add ingredient and therefore we can get rid of that action import here in the reducer,

so now we changed the type of the action.

And now here when we want to add a new ingredient, that's not just the action,

instead our action now has a payload and we get auto completion here in TypeScript support because

we are pretty clear about the type of our action.

It's not just the action interface NgRx forces because that only requires us to have a type,

we are more specific,

we have an action which is of type add ingredient which does not just have the type but which also has

a payload and therefore we can access this here without TypeScript yelling at us.

So now with that all done, how can we now use the reducer and our nice setup action to finally setup

that application store which it is all about

to then also use that? Because thus far, we spend a lot of work on implementing something which has no

effect,

well that's about to change. To add our application store,

let's go to our app module and in there, I can remove the login service by the way but that does not

matter too much,

let's import something from @ngrx/store and that something is the store module, that helps

us with setting up that application-wide @ngrx/store. Now store module as the name suggests is an Angular

module and therefore we should add it here, maybe below the other Angular modules we add the store module.

We don't just add it like this though, we also need to tell the store module, we need to tell NgRx

what makes up our store, which reducers are involved and for that, we call for root here and to for root,

we pass a so-called action reducer map. Now that sounds more complicated than it is, in the end it's a Javascript

object where you can define any identifier of your choice, so maybe shopping list and then the reducer

that belongs to that identifier and in my case that's the shopping list reducer function which needs

to be imported from the shopping list folder, there the store folder and there, the shopping list reducer

file, so that shopping list reducer function we worked on over the past lectures. This function is now

assigned as a value to this shopping list key and that key name is totally up to you but of course it

should be descriptive about which feature of the app this reducer belongs to and it is the reducer

for our shopping list part of the app, therefore it makes sense to name this shopping list as well.

With that, we told NgRx where to find our reducer and therefore now when the app restarts, even though

we don't see it yet, NgRx will take that reducer into account and set up an application store

for us where it registers this reducer,

so now any actions that are dispatched will reach that reducer and to see that initial application

state, we can now start fetching some data from that state.