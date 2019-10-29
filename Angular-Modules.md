**Topics Covered**   
[What are Modules](#what-are-modules)   
[](#)   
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

### 