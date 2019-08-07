### Topics Covered

[What is Service](#what-is-service)   
[What is a Dependency Injector?](#what-is-a-dependency-injector)   
[Injecting dependency into a service](#injecting-dependency-into-a-service)   
[Creating Data Service](#creating-data-service)   
[Hierarchical Injector](#hierarchical-injector)   
[Injecting Service into Service](#injecting-service-into-service)   
[Component Communication using Services](#component-communication-using-services)   

***

### What is Service

* A service is basically just another class you can add which acts as a central repository, something where you can store, where you can centralize your code in. Services in Angular is used to avoid:
   1. **Duplication of code**
      * where multiple components are performing same logic, we can share data instead of copying same code to multiple components
   2. **Data Storage**
      * It provides central storage system to store data. This is useful when multiple components want to access centralized data.

***

### What is a Dependency Injector?

* Dependency is something a class of ours will depend on, for example the component depends on the logging-service because we want to call a method in that service and the dependency injector simply injects this dependency, injects an instance of this class into our component automatically.

***

### Injecting dependency into a service

* I have a LoogingService which needs to be injected within other components
   ```js
   export class LoggingService {
      loggingStatusChange(log: string) {
        console.log(log);
      }
   }
   ```

* To inject a dependency all we need to do is we need to inform Angular that we require such an instance.

* So how do we inform Angular that we require such an instance? We add a constructor to the class, to the component in this case where we want to use our service and pass the property (e.g. `loggingService`) with the type assignment of service (e.g. `LoggingService` which is name of service class to be injected) as an argument
   ```js
   constructor(private loggingService: LoggingService) { }
   ```

* This simple task here informs Angular that we will need an instance of this `loggingService`. 

* Why does this matter if we write this in the constructor?
   - Think about who gives us the instance of this component here. The TypeScript class, in the end, needs to get instantiated so that something happens in our app.
   - Who is responsible for creating our components? Angular is of course because we are placing selectors (like `@Component`, `@Directive`) in our templates and when Angular comes across these selectors, it gives us instances of our components. Now since Angular is responsible for instantiating our components, Angular will need to construct them correctly.
   - So if we define in the constructor that we require some argument, Angular will recognize this and now it tries to give us that argument, it tries to give us `this` type in this case. 
   - So it knows we want an instance of the loggingService class because we defined a type,

* Next we need to provide a service. Provide simply means we tell Angular how to create it. All we have to do is add one extra property to the `@component` decorator - the **`providers`** property here. This takes an array and here we just have to specify the type of what we want to be able to get provided e.g.
   ```js
   providers: [LoggingService]
   ```

* Now with that, Angular when analyzing the component, recognizes that it should be able to give us such a loggingService and it will set itself up to be able to do so and when it then actually builds the component, constructs it, it sees that we want to have such an instance and it will know how to give us such an instance and now we can simply in our component, anywhere in this component, access our loggingService property.

* This is how our components looks like after injecting dependency
   ```js
   import { Component } from '@angular/core';
   import { LoggingService } from '../logging.service';

   @Component({
     selector: 'app-account',
     templateUrl: './account.component.html',
     styleUrls: ['./account.component.css'],
     providers: [LoggingService]
   })
   export class AccountComponent {
      constructor(private loggingService: LoggingService) { }
      onSetTo(status: string) {
        this.loggingService.loggingStatusChange('Server status: ' + status);
      }
   }
   ```

***

### Creating Data Service

***

### Hierarchical Injector 

***

### Injecting Service into Service

***

### Component Communication using Services
