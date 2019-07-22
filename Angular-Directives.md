### What are Directives

* Directives are set of instructions for DOM. Whenever Angular renders a directive, it changes the DOM according to the instructions given by the directive. Directive appears within an element tag similar to attributes.

* The Directives can be written in both UpperCamelCase and lowerCamelCase. This is because `NgIf` refers to the directive class & `ngIf` refers to the directive’s attribute name. When we talk about its properties and what the directive does, we will refer to the directive class. Whereas we will refer to the attribute name when describing how you apply the directive to an element in the HTML template.

* There are 4 types of Directives
   1. [Components directives](Angular-Directives#components-directives)
   2. [Structural directives](Angular-Directives#structural-directives)
   3. [Attribute directives](Angular-Directives#attribute-directives)
   4. [Custom Directive](Angular-Directives#custom-directive)

* **The difference between a component and a directive in Angular 2 is that a component is a directive with a view whereas a directive is a decorator with no view.** A component is also a **directive-with-a-template**. A `@Component` decorator is actually a `@Directive` decorator extended with template-oriented features.

#### Components directives

* These form the main class having details of how the component should be processed, instantiated and used at runtime.
* It is decorated with the `@component` decorator. E.g. 
```js
@Component({
    selector: 'app-component',
    templateUrl: './app.component.html',
    styles: ['./app.component.css']
})
```

#### Structural directives

* The structural directive is used in manipulating the Dom Layout, typically by adding, removing elements.

* Structural directives are always appended with an asterisk `*` so that Angular recognizes that it may expect a change in structure of DOM. [Internal working](https://angular.io/guide/structural-directives#asterisk) of `*`.

* Its built-in types are `*ngIf`, `*ngFor`, `*ngSwitch`.

1. **`*ngIf`**: 
   * It takes a boolean expression and makes an entire chunk of the DOM appear or disappear. You can assume it similar as if statement in a programming language
   * The `ngIf` directive doesn’t hide elements. It adds and removes them physically from the DOM. You can confirm it by using browser developer tools to inspect the DOM. When the condition is false, `NgIf` removes its host element from the DOM, detaches the component from Angular change detection, and destroys it.
   * Syntax: `<div *ngIf="movie" >{{movie.name}}</div>`

2. **`*ngFor`**

3. **`*ngSwitch`**

#### Attribute directives

* Attribute Directives deal with changing the look and behavior of the dom element. 

* `ngClass`, `ngStyle` are the most used attribute directives.

1. **`ngClass`**

2. **`ngStyle`**

#### Custom Directive 

* We can create custom attribute directives and custom structural directives using a `@Directive` decorator