**Topics Covered**   
[What are Modules](#what-are-modules)   
[Analyzing App Module](#analyzing-app-module)   
[](#)   
[](#)   
[](#)   

***

### What are Modules

* Modules are ways of bundling Angular building blocks together, that would be components, directives, services, pipes. You have to group that all together into such Angular modules so that Angular is aware of these features because Angular doesn't automatically scan all the files in your project, instead you need to tell Angular what is a component, which components do you have and you can then bundle them together into modules. 

* Every Angular app needs to have at least one module, that app module, you can't have an Angular app without it.

* So Angular analyzes these `NgModules` to understand your application and its features, you use them to define all the core building blocks - components, directives, services, pipes and so on and I just mentioned requires at least to one such module, the app module but you may split it into multiple modules.

* You also have core Angular features that are wrapped into modules, things like the forms module, so Angular itself also provides certain features grouped together into such modules, so that you don't have to declare like 10 different forms directives, instead that forms module gives you all these directives. 

* And important also, you can't use a certain feature or building block without including it in a module. How you include it if you add it to declarations or providers depends on the feature you are talking about.

***

### Analyzing App Module

1. `declarations[]`: 
   * `declarations` is in the end an array of all the components, directives and custom pipes you're using in your application.
   * So all these things have to go into declarations, otherwise you can't use them in your templates or in your routes.

2. `imports[]`: 
   * The `imports` array allows you to import other modules into this module, it is important to split your app into multiple modules.
   * We can import our custom modules plus the ones that ships with Angular like the forms module, the reactive forms module and so on.

3. `providers[]`:
   * The providers array here is where we define all the services we want to provide.

4. `bootstrap[]`:
   * The bootstrap array is important for starting your app.
   * It defines which component is available right in that `index.html` file and typically, you only have one component there.
   * You could have multiple components which is why bootstrap is also an array, you could define multiple components but each component would then kind of be detached from the other components.

5. `entryComponents[]`:
   * The entry components is important for components you create in code that allows Angular to be aware of this component when it needs to create it programmatically.

**Routing Module**   
   * We do have one other module right and that's the app-routing.module which is simply there to hold our route configuration.
   * We could absolutely add this into our app module, we only outsourced it because that's quite a lot of code and it keeps our app module a bit leaner.
   * The app-routing module simply imports the router module Angular offers us and uses a special method offered by that module, which then takes our route configuration to configure the Angular router with our route config and then something important happens, we export that router module here from the app routing module.
   * We need to do that because **every module works on its own in Angular, they don't communicate with each other. If you declare a component in a certain component, in a certain module like app module, then we can only use it in here, nowhere else**. 
   * So we can use the selector in our other components we declared here but if we would have another module with other components, then we could not use selectors of components defined here in components of that other module.
   * And therefore here, we have to export the router module with our route configuration, so that it really is not just available in this module which would not be helpful at all but that it is available in the app module.

* For smaller applications, you can absolutely leave app the way it is, i.e. with just one module, it's certainly manageable but the bigger your application grows, you might want to split your code to have leaner modules that are easier to manage, easier to understand and also to enhance performance.

***

### 