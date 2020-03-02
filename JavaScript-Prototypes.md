**Topics Covered**
* [Introduction](#introduction)
* [Changing Prototype Reference](#changing-prototype-reference)
* [Multiple Inheritance](#multiple-inheritance)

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

* An function's prototype is the Object **instance** that will become the prototype for all objects created using this function as constructor
   ```js
   var a = new abc();
   console.log(abc.prototype === a.__proto__) // true

   abc.prototype.name = 'test'
   console.log(abc.prototype) // {name: test, constructor: ƒ}
   console.log(a.__proto__) // {name: test, constructor: ƒ} AUTOMATICALLY CHANGED

   a.__proto__.name = 'test 2'
   console.log(abc.prototype) // {name: 2, constructor: ƒ} AUTOMATICALLY CHANGED
   ```

* An Object's prototype is the Object **instance** which the object is inherited from.

* If a property is not found on an object, it checks its corresponding prototype to fetch the value
   ```js
   a.name // true -> fetches from prototype
   a.__proto__.name // true

   a.name = 1 // sets new property on a
   a.__proto__.name // test

   a.__proto__.name === a.name // false i.e. (test != 1)
   a.__proto__.name === a.__proto__.name // true (test === test)
   ```

![protoype graph](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/JavaScript/prototype_graph.png)

***

### Changing Prototype Reference

* Now `a` points to the prototype of `abc`. If we change the prototype reference of `abc` to point to a new object
   ```js
   abc.prototype = { name: 'xyz' };
   ```

* Now `a.__proto__` is not equal to `abc.prototype`. `a.__proto__` holds value `test` whereas `abc.prototype` holds value `xyz`.

* If we create new object from `abc` now
   ```js
   var b = new abc();
   console.log(abc.prototype === b.__proto__) // true
   console.log(a.__proto__ === b.__proto__) // false
   ```

* `a` and `b` both point to different object instances in the memory. When we changes the prototype reference, we actually changes the reference in memory so new objects created henceforth will be pointing to this new memory reference. And hence new memory reference will not be equal to the object instance at old memory instance.


![protoype graph](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/JavaScript/prototype_graph_2.png)

***

### Multiple Inheritance

* Object referes to its parent prototype which in turn points to its own parent. This goes on till top level `Object` which finally points to `null`
   ```js
   a.__proto__ === abc.prototype
   a.__proto__.__proto__ === Object.prototype
   a.__proto__.__proto__.__proto__ === null
   ```