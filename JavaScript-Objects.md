**Topics Covered**

* [Object Literals](#object-literals)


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

```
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
```
function initializeObject(firstName, lastName) {
   let person = {
      firstName,
      lastName
   }
   console.log(person);
}

initializeObject('aakash', 'goplani'); // aakash goplani
```