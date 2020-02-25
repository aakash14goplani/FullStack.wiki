**Topics Covered**

* [Object Literals](#object-literals)
* [Object Constructor functions](#object-constructor-functions)
* [Object Properties](#object-properties)

***

### Object Literals

```js
let person = {
   firstName: 'aakash',
   lastName: 'goplani'
}

person.age = 25;
person.isAdult = function() { return this.age >= 18; }

console.log(person); // {firstName: "aakash", lastName: "goplani", age: 25, isAdult: ƒ}
console.log(person.isAdult()); // true
```

**Dynamic allocation of properties**

```js
function initializeObject(firstName, lastName) {
   let person = {
      firstName: firstName,
      lastName: lastName
   }
   console.log(person);
}

initializeObject('aakash', 'goplani'); // aakash goplani
```

* If property name and method parameters are same, we can omit R.H.S.
```js
function initializeObject(firstName, lastName) {
   let person = {
      firstName,
      lastName
   }
   console.log(person);
}

initializeObject('aakash', 'goplani'); // aakash goplani
```

* Object `==` It is **Not Type Safe**
   * `'42' == 42`
   * `0 == false`
   * `null == undefined`
   * `'' == 0`
   * `[1,2] = '1,2'`

***

### Object Constructor functions

```js
function Person(firstName, lastName) {
   this.firstName = firstName;
   this.lastName = lastName;
}

const person = new Person('aakash, 'goplani');
```

***

### Object Properties

* **Dot Notation**
   ```js
   obj.abc = prq;
   ```

* **Bracket Notation**
   ```js
   obj['abc'] = prq;
   ```
   * Special Scenarios:
      * when you want to access properties with special characters. e.g.
         ```js
         obj['hello world'] = abc;
         ```
      * when you want to access property at runtime
         ```js
         const varName = 'hello world'
         obj[varName] = abc;
         ```