### Topics Covered

[Taking input from user](#taking-input-from-user)   
[Shadow DOM]()   
[View Encapsulation]()   
[`ng-content`]()   

#### Taking input from user

1. **Template Reference Variable**
   * A template reference variable is often a reference to a DOM element within a template. It can also refer to a directive (which contains a component), an element, TemplateRef, or a web component.
   * Use the hash symbol `#` to declare a reference variable. The following reference variable, `#player`, declares a player variable on an `<input>` element.
   * You can refer to a template reference variable anywhere **within the component's template**. Here, a `<button>` further down the template refers to the player variable.
   ```html
   <input #player placeholder="player name">
   <button (click)="playerDetails(player.value)">Call</button>
   ```
   ```js
   playerDetails(playerName: HTMLInputElement) {
      this.playerName = playerName.value;
   }
   ```
   [More on template Reference](#template-reference-variables-var)

2. **Event Binding**
```html
<form (ngSubmit)="onSubmit($event)">
    <input name="player" value="Name">
</form>
```
```js
onSubmit(event: any) {
    return event.target.player.value;
}
```   
**Without Form**

1. **Event Binding**
```html
<input (keyup)="onKey($event)">
```
```js
onKey(event) {const inputValue = event.target.value;}
```

2. use `ngModel` i.e 2-way data binding
```html
<input type="text" [(ngModel)]="someString">
```
```js
someString: string = '';
```

3. [Must read article](https://codippa.com/how-to-get-value-of-input-box-in-angular/)

***


#### Shadow DOM




#### View Encapsulation



#### `ng-content`



