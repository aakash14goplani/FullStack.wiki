* `this` works on the context of execution. Execution context is some group of data or environment which helps in execution of JavaScript code. Example call stack - where you have a environment filled with variables and its references which helps you to execute the underlying method.

* The contents in execution context depends on the way in which method is called. One of the variable/argument of that execution context is `this`. Anytime you write a function, you'll have `this` variable and value of `this` variable, depends on the way you call a function.

* There are four ways of defining functions:

   1. **Regular Functions**
         ```js
         function foo() {
            console.log(this); // window reference
         }
         foo();
         ```
      * value of `this` keyword is global object

   2. Function Expression
         ```js
         var obj = {};
         obj.foo = function() {
            console.log(this); // {foo: ƒ}
         }
         obj.foo();
         ```
      * value of `this` keyword is referring to object itself

   3. Constructor Function
         ```js
         function foo() {
            console.log(this); // foo {}
         }
         new foo();
         ```
      * value of `this` keyword is referring to newly created object

   4. ? Functions
   ```js
   
   ```