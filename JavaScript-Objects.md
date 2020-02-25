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