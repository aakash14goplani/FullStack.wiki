### What are Directives

* Directives are set of instructions for DOM. There are 4 types of Directives
   1. [Components directives](Angular-Directives#components-directives)
   2. [Structural directives](Angular-Directives#structural-directives)
   3. [Attribute directives](Angular-Directives#attribute-directives)
   4. [Custom Directive](Angular-Directives#custom-directive)

* **The difference between a component and a directive in Angular 2 is that a component is a directive with a view whereas a directive is a decorator with no view.**

#### Components directives

* The component directive is used to specify the template/HTML for the Dom Layout.
* It is decorated with the `@component` decorator. E.g. 
```js
@Component({
    selector: 'app-component',
    templateUrl: './app.component.html',
    styles: ['./app.component.css']
})
```

#### Structural directives

* The structural directive is used to add or remove the HTML Element in the Dom Layout, typically by adding, removing, or manipulating elements.

* Structural directives are always appended with an asterisk (*) so that Angular recognizes that it may expect a change in structure of DOM.

* Its built-in types are `*ngIf`, `*ngFor`, `*ngSwitch`.

1. **`*ngIf`**

2. **`*ngFor`**

3. **`*ngSwitch`**

#### Attribute directives

* Attribute directive is used to change/modify the behavior of the HTML element in the Dom Layout. It is used to change the attributes of the existing HTML element. 

* `ngClass`, `ngStyle` are the most used attribute directives.

1. **`ngClass`**

2. **`ngStyle`**

#### Custom Directive 

* We can create custom attribute directives and custom structural directives using a `@Directive` decorator