#### Taking input from user:

**Within form**

1. **Template Reference Variable**
```html
<form (submit)="onSubmit(player.value)">
    <input #player placeholder="player name">
</form>
```
```js
onSubmit(playerName: string) {
   console.log(playerName)
}
```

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

