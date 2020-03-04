* `this` works on the context of execution. Execution context is a concept in the language spec that—in layman's terms—roughly equates to the 'environment' a function executes in; that is, variable scope (and the scope chain, variables in closures from outer scopes), function arguments, and the value of the this object.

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