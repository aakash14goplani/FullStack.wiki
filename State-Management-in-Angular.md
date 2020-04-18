**Topics Covered**

* [Application State](#application-state)
* [NgRx Redux](#ngrx-redux)
* [Creating Reducer](#creating-reducer)
* [Adding Action](#adding-action)
* [Adding NgRx Store](#adding-ngrx-store)
* [Selecting State](#selecting-state)
* [Dispatching Action](#dispatching-action)
* [Dispatching Multiple Actions](#dispatching-multiple-actions)
* [Updating and Deleting Items](#updating-and-deleting-items)
* [Type Definition for State](#type-definition-for-state)
* [Subscribing and Pushing Data to State](#subscribing-and-pushing-data-to-state)
* [Creating One Root State for Entire Application](#creating-one-root-state-for-entire-application)
* [Note on using Actions](#note-on-using-actions)
* [NgRx Side Effects](#ngrx-side-effects)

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
      ingredients: [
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
                ingredients: [...state.ingredients, action]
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

* Fix the imports as per newly prepared Action
   * Since we are exporting more than 1 thing in action class which needs to be imported here, look mat the syntax of multi-export, here `ShoppingListActions` will act as object that holds all the exports.
   * The `action: Action` will be changed to `action: ShoppingListActions.AddIngredient` to specify our custom action
   * case `case 'ADD_INGREDIENT'` will be changed to `case ShoppingListActions.ADD_INGREDIENT`
   * When we add ingredients to the array, we have new property `payload` in our Action that deals with additional data to be handled, so `action` will be replaced with `action.payload`
   ```js
   import { Ingredients } from '../../shared/ingredients.model';
   import * as ShoppingListActions from './shopping-list.actions';
   ...
   export function shoppingListReducer(state = initialState, action: ShoppingListActions.AddIngredient) {
      switch (action.type) {
         case ShoppingListActions.ADD_INGREDIENT: 
            return {
                ...state,
                ingredients: [...state.ingredients, action.payload]
            };
      }
   }
   ```

* Now to add Store, we go to `app.module.ts` file and import `StoreModule` from `@ngrx/store`. This module
   ```js
   import { StoreModule } from '@ngrx/store';
   ```

* We later add this to `imports` section specifying which Reducers are involved so-for using valid JavaScript object.
   ```js
   StoreModule.forRoot({shoppingList: shoppingListReducer})
   ```
   * Here `shoppingList` is the label/key describing the Reducer
   * Here `shoppingListReducer` is the name of our Reducer

* With this, NgRx will take that reducer into account and set up an application store for us where it registers this reducer, so now any actions that are dispatched will reach that reducer.

***

### Selecting State

* In shopping-list-component, we first create instance of Store from `@ngrx/store`:
   ```js
   constructor(
     private shoppingListService: ShoppingListService,
     private store: Store<{ shoppingList: { ingredients: Ingredients[] } }>
   ) { }
   ```
   * here we are supposed to provide key which will be the label we used in app.module.ts while defining Store module `StoreModule.forRoot({shoppingList: shoppingListReducer})`
   * its type will be the label we used for defining initial state i.e. `const initialState = { ingredients: [] }`

* Now we define a variable that will hold data return from state
   ```js
   ingredientsModelArray: Observable<{ ingredients: Ingredients[] }>;
   ngOnInit(): void {
      this.ingredientsModelArray = this.store.select('shoppingList');
   }
   ```

* As the state returns Observable, we can make use of `async` pipe to fetch details. Here the `async` will to return the state object which in turn has property `ingredients` which can be used to loop and fetch values
   ```html
   <a class="list-group-item" style="cursor: pointer" *ngFor="let ingredient of (ingredientsModelArray | async).ingredients; let i = index" (click)="onEditIngredient(i)">
      {{ ingredient.name }} ({{ ingredient.amount }})
   </a>
   ```

* Finally we add a default case to our Reducer so that it return initial state when there is nothing in place to return. When the app gets loaded first time, action defaults to `"@ngrx/store/init"`
   ```js
   export function shoppingListReducer(state = initialState, action: ShoppingListActions.AddIngredient) {
      switch (action.type) {
         case ShoppingListActions.ADD_INGREDIENT: 
            return {
               ...state,
               ingredients: [...state.ingredients, action.payload]
            };
         default: return initialState;
      }
   }
   ```

*** 

### Dispatching Action

* We need to dispatch actions to the places that modify state of data like add/update. So we edit `shopping-edit-component` that deals with insertion and updating of data

* We first create instance of Store
   ```js
   import { Store } from '@ngrx/store';
   import * as ShoppingListActions from '../store/shopping-list.actions';
   ...
   constructor(
     private shoppingListService: ShoppingListService,
     private store: Store<{ shoppingList: { ingredients: Ingredients[] } }>
   ) { }
   ```

* While adding ingredients we dispatch the Action
   ```js
   this.store.dispatch(new ShoppingListActions.AddIngredient(new Ingredients(name, Number(amount))));
   ```

* For above statement to work we need to modify our Action such that the `payload` property should now be accepted as constructor so that we can pass Ingredients as parameter like above. Note it should be public else it won't be accessible.
   ```js
   export class AddIngredient implements Action {
     readonly type: string = ADD_INGREDIENT;
     constructor (public payload: Ingredients) {}
   }
   ```

***

### Dispatching Multiple Actions

* A use case we can add multiple ingredients i.e. dispatching multiple actions.

* First step will be to modify our Action so that it can accept multiple inputs:
   ```js
   export const ADD_INGREDIENTS = 'ADD_INGREDIENTS';
   ...
   export class AddIngredients implements Action {
      readonly type = ADD_INGREDIENTS;
      constructor (public payload: Ingredients[]) { }
   }
   ...
   export type ShoppingListActions = AddIngredient | AddIngredients;
   ``` 
   * **Pay Attention:** we have removed `string` type from our const [because](https://github.com/ngrx/platform/issues/31#issuecomment-307632357)
      ```js
      export const ADD_INGREDIENTS: string = 'ADD_INGREDIENTS';
      /* changes to */
      export const ADD_INGREDIENTS = 'ADD_INGREDIENTS';
      /* other valid option */
      export const ADD_INGREDIENTS: 'ADD_INGREDIENTS' = 'ADD_INGREDIENTS';
      ```

* Second step is to update Reducer,
   ```js
   export function shoppingListReducer(state = initialState, action: ShoppingListActions.ShoppingListActions) {
      switch (action.type) {
      ...
      case ShoppingListActions.ADD_INGREDIENTS: 
      return {
         ...state,
         ingredients: [...state.ingredients, ...action.payload]
      };
   ...
   ```
   * Above `case` statement will result into error. The reason is we tell TypeScript that the action type of the action we're getting in the reducer is `ShoppingListActions ADD_INGREDIENTS`.
   * Now that was true when we only had only one action but now we have two actions `ShoppingListActions ADD_INGREDIENT` and `ShoppingListActions ADD_INGREDIENTS` and we can't tell whether the action that reaches this reducer is actually the `ADD_INGREDIENT` or the `ADD_INGREDIENTS` action.
   * To resolve this, In Actions, we export a union type `export type ShoppingListActions = AddIngredient | AddIngredients;`
   * Now `action.payload` here should not be added like this because it will be an array of ingredients, so if we add it like this, then we add a array to an array and hence we have a nested array. I want to add the elements of that payload array to the outer array and therefore here, we should also use the spread operator to pull these elements in  `action.payload` out of this array and add them to this ingredients array.

* Last step is to dispatch action in our service
   ```js
   import { Store } from '@ngrx/store';
   import * as ShoppingListActions from '../shopping-list/store/shopping-list.actions';
   ...
   constructor(
        private shoppingListService: ShoppingListService,
        private store: Store<{ shoppingList: { ingredients: Ingredients[] } }>
   ) {}
   ...
   this.store.dispatch(new ShoppingListActions.AddIngredients(ingredientsArray));
   ```
***

### Updating and Deleting Items

* First step is to modify actions to include identifiers for both the actions
   ```js
   export const UPDATE_INGREDIENTS = 'UPDATE_INGREDIENTS';
   export const DELETE_INGREDIENTS = 'DELETE_INGREDIENTS';
   ...
   export class UpdateIngredients implements Action {
      readonly type = UPDATE_INGREDIENTS;
      constructor (public payload: {index: number, ingredient: Ingredients}) { }
   }
   export class DeleteIngredients implements Action {
      readonly type = DELETE_INGREDIENTS;
      constructor (public payload: number) { }
   }
   ...
   export type ShoppingListActions = AddIngredient | AddIngredients | UpdateIngredients | DeleteIngredients;
   ```

* Then modify reducer
   ```js
   case ShoppingListActions.UPDATE_INGREDIENTS:
      // fetch current ingredient
      const oldIngredient = state.ingredients[action.payload.index];
      // immutable change - create new object, copy existing data, add new data from payload so the updatedData consist data to be updated
      const updatedIngredient = {
         ...oldIngredient,
         ...action.payload.ingredient
      };
      // we need array in template, fetch existing ingredients
      const updatedIngredients = [...state.ingredients];
      // update array with new ingredient
      updatedIngredients[action.payload.index] = updatedIngredient;
         return {
            ...state,
            ingredients: updatedIngredients
         };

   case ShoppingListActions.DELETE_INGREDIENTS:
      return {
         ...state,
         // filter returns a new array with filtered items
         ingredients: state.ingredients.filter((currentIngredient, currentIngredientIndex) => {
            return currentIngredientIndex !== action.payload;
         })
      };
   ```

* Finally Dispatch the actions
   ```js
   this.store.dispatch(new ShoppingListActions.UpdateIngredients({ index: this.editedIndexNumber, ingredient: new Ingredients(name, Number(amount)) }));
   ...
   this.store.dispatch(new ShoppingListActions.DeleteIngredients(this.editedIndexNumber));
   ```

***

### Type Definition for State

* Initial State is:
   ```js
   const initialState = {
     ingredients: [
        new Ingredients('paneer', 4),
        new Ingredients('paratha', 1),
        new Ingredients('mix-veggies', 4),
        new Ingredients('spices', 3)
     ]
   };
   ```
   * This state does not have any type definition also if we add any new properties to initial state we need to make update to multiple component and services where we are using this state.

* To make it more verbose we should add a type definition to our state at one place and use that everywhere. One advantage would be if we want to change the contents within state, we need to update that only in one place and not across the project.

* For this we create an interface and assign that as type to the initial state:
   ```js
   export interface State {
     ingredients: Ingredients[];
     editedIngredient: Ingredients;
     editedIngredientIndex: number;
   }
   ...
   const initialState: State = { ... }
   ```

* As of now we just have one state in our project and that is also defined in our app.module
   ```js
   StoreModule.forRoot({shoppingList: shoppingListReducer})
   ```
   * In future we could have many such states associated, so we can create one common application wide interface to handle type definitions if all state (be careful with the name, use same name as used in app.module)
      ```js
      export interface AppState {
         shoppingList: State
      }
      ```

* We can later use this across our components and services:
   ```js
   // below initial snippet
   private store: Store<{ shoppingList: { ingredients: Ingredients[] } }>
   // changes to...
   import * as fromShoppingList from '../store/shopping-list.reducer';
   ...
   private store: Store<fromShoppingList.AppState>
   ```
***

### Subscribing and Pushing Data to State

```js
/* subscribing from service */
this.subscription = this.shoppingListService.ingredientEdit.subscribe((index: number) => {
   this.editedIndexNumber = index;
   this.editMode = true;
   this.editedItem = this.shoppingListService.getIngredient(index);
});

/* subscribing to state */
this.subscription = this.store.select('shoppingList').subscribe(stateData => {
   if (stateData.editedIngredientIndex > -1) {
      this.editedIndexNumber = stateData.editedIngredientIndex;
      this.editMode = true;
      this.editedItem = stateData.editedIngredient;
   }
});

/* pushing data to service */
this.shoppingListService.ingredientEdit.next(id);

/* pushing data to state */
this.store.dispatch(new ShoppingListActions.StartEdit(id));

/* unsubscribe */
ngOnDestroy(): void {
   this.subscription.unsubscribe();
   this.store.dispatch(new ShoppingListActions.StopEdit());
}
```

***

### Creating One Root State for Entire Application

Initial Project had just one State and one corresponding declaration in App Module file
```js
/* State */
export interface State {
    ingredients: Ingredients[];
    editedIngredient: Ingredients;
    editedIngredientIndex: number;
}
...
/* App Module declaration */
StoreModule.forRoot({
   shoppingList: shoppingListReducer
})
```

When the number of states increases, corresponding entries also increases
```js
/* State 1: within shopping-list.reducer.ts */
export interface State {
    ingredients: Ingredients[];
    editedIngredient: Ingredients;
    editedIngredientIndex: number;
}
/* State 2: within auth.reducer.ts */
export interface State {
    user: User;
}
...
/* App Module declaration */
StoreModule.forRoot({
   shoppingList: shoppingListReducer,
   auth: authReducer
})
```

This increases overall complexity and makes it tough to maintain them as well. We can create a single state application wide that will control states of all components and services. For this
   1. We first create a separate file and define interface that hold the state of all the components and services
      ```js
      import * as fromShoppingList from '../shopping-list/store/shopping-list.reducer';
      import * as fromAuth from '../auth/store/auth.reducer'
      import { ActionReducerMap } from '@ngrx/store';

      export interface AppState {
         shoppingList: fromShoppingList.State,
         auth: fromAuth.State
      }

      export const appReducer: ActionReducerMap<AppState> = {
         shoppingList: fromShoppingList.shoppingListReducer,
         auth: fromAuth.authReducer
      };
      ```
   2. We then create a Reducer of type `ActionReducerMap<T>` and pass-in our interface as its type. This reducer is basically an object that needs list of reducers in our application. Here key is the thing that you defined in your `AppState` interface and its value is the corresponding Reducers associated with those components/services
   3. We then update our App Module with newly created Reducer type
      ```js
      import * as fromAuth from './store/app.reducer';
      ...
      StoreModule.forRoot(fromAuth.appReducer)
      ```
   4. We then use this particular state in all our components and services
      ```js
      import * as fromApp from '../store/app.reducer';
      ...
      constructor(
         private store: Store<fromApp.AppState>
      ) { }
      ngOnInit(): void {
         this.ingredientsModelArray = this.store.select('shoppingList');
         this.authentication = this.store.select('auth');
      }
      ```
***

### Note on using Actions

* Before we tackle side effects and how we handle such effects with NgRx, two important things.

First, let's have a look at our reducer real quick and there, at this default return state case.

Thus far, I mentioned that this is important for initializing the state

and that is true. When NgRx starts up, thanks to us initializing the store module in the app module,

it essentially sends one initial action to all reducers and since this action has an identifier we

don't handle anywhere here and we'll soon see which identifier this is, no worries.

Since this is an identifier we don't explicitly handle, we make it into the default case,

therefore we return the state and since we have no prior state when this first action is emitted, we therefore

take this initial state.

So that's one important note but another thing about what I just said is also important.

This initial action dispatched automatically reaches all reducers. Well that is not just a case for

the initial action,

any action you dispatch, even your own ones, not just that initial one,

so any action you dispatch by calling dispatch always reaches all reducers.

It does not just reach the auth reducer because you are dispatching it in the auth service,

how would NgRx know that this is your intention?

It would be dangerous if that would be the result because that means you could never reach another

reducer with actions dispatched here in the auth service and there certainly are scenarios where you

might want to reach another reducer. So therefore, any action you dispatch always reaches all reducers.

This has an important implication,

it's even more important

that you always copy the old state here and it's super important that you return this default state here,

so the unchanged state because if a shopping list related action is dispatched, it still reaches the

auth reducer. In there of course, we have no case that would handle that action,

hence all these code snippets here don't kick in but therefore the default case kicks in and handles

this

and there, we absolutely have to return our current state,

otherwise we would lose that or cause an error and I can simply show that by adding a console

log here where I just print the state, so that we can see what's inside there.

And now let's go back to the application,

let's wait for it to reload

and please note I added console log in the auth reducer,

now let me do something related to the shopping list,

clear my console first then I delete.

You see I get my user printed here from the auth reducer but what we see here is that this is our auth

state slice.

Now this does not contain any information about the shopping list because the state slices,

so these state objects are managed on a per global state slice level, so the auth reducer is only caring

about its state which has a user property,

the shopping list reducer only cares about its state but actions reach all reducers and therefore,

it is important that we return our default state for this state slice here,

otherwise if we wouldn't do that, if we would return null here or anything like that, we would basically

drop our state here in the auth reducer when something is dispatched in another part of the app.

So that's the first important thing,

the next important thing is that since our dispatched actions reach all reducers, you really have to

ensure that your identifiers here are login across the entire application because these auth related

actions here are not just handled by the auth reducer,

they also reach the shopping list reducer.

Now of course, we in this application we have identifiers that don't really interfere,

add ingredient and login are quite different but for bigger applications, it is of course possible that

you have duplicate identifiers across different parts of your app.

Now since they have to be unique for the entire application because actions reach the entire application,

I would recommend a technique called prefixing.

That means you edit your identifiers here a little bit to have one extra piece of information that

really makes them unique. In NgRx world,

you typically use square brackets and then you add the name of the feature you are dealing with, so in

this case, that would be shopping list and then you could still use the uppercase notation here or you

also use a normal text casing here

so to say. Now I will convert like this, it's not a must do but it is recommended especially for bigger

apps to avoid clashes,

now of course any prefix that ensures uniqueness would be fine

but here I'll just implement a pattern

you'll also find in the official NgRx docs.

So here I'll always use the feature name in square brackets first and then basically a plain English

description of what it does.

So let's quickly do that for all these actions here,

it's especially interesting here for start and stop edit because we could probably imagine that we

have different parts in the app where we also start and stop editing,

so that's my shopping list actions file updated

and now let's also be consistent and do the same for the auth actions even though it's very unlikely

that we use login and logout anywhere else in the app but still, doesn't hurt.

You don't need to change your constant name, so that stays uppercase login and uppercase logout,

it's really just about the values you store inside of these constants. And with that, we now enhance this

a little bit more,

now let's focus on these side effects.

***

### NgRx Side Effects

* 