**Topics Covered**
* [Introduction](#introduction)


***

### Introduction

* Prototype is the property attached with functions and objects. By default functions has prototype property but object does not.
   ```js
   function abc() {}
   console.log(abc.prototype) // {constructor: ƒ} i.e. prototype object

   pqr = {}
   console.log(pqr.prototype) // undefined
   console.log(pqr.__proto__) // {constructor: ƒ} i.e. prototype object
   ```

* An function's prototype is the Object instance that will become the prototype for all objects created using this function as constructor

* An Object's prototype is the Object instance which the object is inherited from.

***

### 