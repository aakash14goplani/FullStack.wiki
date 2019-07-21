[Data Binding](#what-is-data-binding)   
[Event Binding](#what-is-event-binding)   
[Two-way Binding](#what-is-two-way-data-binding)   

### What is Data Binding

* Data Binding is the process of communication between your Component and the View. It is the process of transfer of data from Component to View.

* There are three types of Data Binding: **String Interpolation**, **Property Binding** and **Canonical Form** i.e. adding  `bind-` before the element property.

1. #### String Interpolation

   * String Interpolation uses **template expressions** in double curly `{{ }}` braces to display data from the component, the special syntax `{{ }}`, also known as _moustache_ syntax. The `{{ }}` contains JavaScript expression which can be run by Angular and the output will be inserted into the HTML
   * Syntax `{{ type_script_expression }}`. 
   * Here `type_script_expression` must be an expression that always evaluates to String.   

   Correct way | Incorrect Way
   --- | ---
   **`.ts` file**<br>`name: string = 'Hello World'`<br>**`.html` file**<br>`<p>Output: {{ name }} </p>` |  **`.ts` file**<br>`flag: boolean = false`<br>**`.html` file**<br>`<p>Output: {{ flag }} </p>`

   * You can also use a method call, but that should always return a string
   * You cannot use any conditional statement or loop statements. You're allowed to use ternary expression though.   

   Correct way | Incorrect Way
   --- | ---
   **`.ts` file**<br>`name: string = 'Hello World'`<br>`getName() { return this.name; }`<br>`id: number = ['online', 'offline']; /* number can easily be converted to string in runtime */`<br>**`.html` file**<br>`<p>{{ 'Name' }} is <strong>{{ getName() }}</strong></p>`<br>`<p>Status: {{ (id%2 == 0) ? "online" : (id%2 == 1) ? "offline" : "" }}</p>` | **`.ts` file**<br>`name: string = 'Hello World'`<br>`getName() { return this.name; }`<br>`id: number = ['online', 'offline']; /* number can easily be converted to string in runtime */`<br>**`.html` file**<br>`<p>{{ 'Name' }} is <strong>{{ while(someCondition) { getName() } }}</strong></p>`<br>`<p>Status: {{ if(someCondition) { ... } else{ ... } }}</p>`

2. #### Property Binding

   * Bind DOM property with value from TypeScript i.e. by wrapping brackets around an element property and binding it to a component property. 

   * To set an element property to a non-string data value, you must use property binding. E.g.   

   **`.ts` file**
   ```javascript
      imageURL: string = 'https://www.google.com/someImage.png';
      width: number = 230;
      height: number = 230;
   ```
   **`.html` file**
   ```html
      <img [src]="imageURL" [width]="width" [height]="height" />
   ```

3. #### Canonical Form usinh `bind-`

   * Adding `bind-` before the element property also achieves the same thing as property binding. E.g.
```js
<img bind-src="imageURL" bind-width="width" bind-height="height" />
```

##### Angular Escape HTML
* Angular automatically escapes data if you use `ng-bind` or the `{{ curly brace syntax }}` when it encounters HTML, it will display them as string literals rather than interpreting them as HTML.
* Say for example when we have data like `<em>Hello World</em>`, it will be rendered as a string `<em>Hello World</em>` and not as _Hello World_
* This helps to protect us from malicious attacks such as XSS by sanitizing any data that may contain script tags

#### String Interpolation v/s Property Binding

1. Data Type
   * Angular evaluates all expressions in double curly braces, converts the expression results to strings, and concatenates them with neighboring literal strings. Finally, it assigns this composite interpolated result to an element or directive/component property.
   * Property binding does not convert the expression result to a string.
   *So if you need to bind something other than a string to your directive/component property, you must use property binding.

2. Example
   * We are disabling a button by binding to the Boolean property `isDisabled`.
`<button [disabled]='isDisabled'>Try Me</button>`
   * Interpolation instead of property binding, the button will always be disabled irrespective of `isDisabled` class property value is true of false. Because final value assigned would always be a string instead of a required boolean value.
`<button disabled='{{isDisabled}}'>Try Me</button>`

***

### What is Event Binding

* Data Binding is the process of communication between your HTML and the Component. It is the process of triggering of event from HTML to Component in order to perform a specific action.

***

### What is Two Way Data Binding

* Two Way Data Binding is the process of to-and-fro communication between your HTML and the Component. It is combination of Data Binding and Event Binding.