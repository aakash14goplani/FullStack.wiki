### What is Data Binding

* Data Binding is the process of communication between your Component and the View. It is the process of transfer of data from Component to View.

* There are three types of Data Binding: **String Interpolation**, **Property Binding** and adding **`bind-`** before the element property.

#### String Interpolation

* Display "string" only data in HTML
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

#### Property Binding

* Bind DOM property with value from TypeScript. E.g.   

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

#### String Interpolation v/s Property Binding



***

### What is Event Binding

* Data Binding is the process of communication between your HTML and the Component. It is the process of triggering of event from HTML to Component in order to perform a specific action.

***

### What is Two Way Data Binding

* Two Way Data Binding is the process of to-and-fro communication between your HTML and the Component. It is combination of Data Binding and Event Binding.