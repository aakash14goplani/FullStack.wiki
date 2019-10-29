Dynamic components are essentially components which you create (programatically) dynamically at runtime. Example, let's say you want to show an alert, a modal or some overlay which should only be loaded upon a certain action, for example you have an error and you want to show an overlay on the entire screen or something like that, could be done using dynamic components. 

* Lets add an Alert pop-up that displays if we encounter any error in our app:   
`AlertSharedComponent.ts`
   ```js 
   TypeScript
   ...
   @Input() message: string = '';
   @Output() closePopUp = new EventEmitter<void>();
   ...
   closeAlertBox(): void {
      this.closePopUp.emit();
   }
   ```
   ```html
   HTML
   <div class="backdrop" (click)="closeAlertBox()">
      <div class="alert-box">
         <p>{{ message }}</p>
         <div class="alert-box-action">
            <button class="btn btn-danger" (click)="closeAlertBox()">Close</button>
         </div>
      </div>
   </div>
   ```
   ```css
   CSS
   .backdrop {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vw;
      background: rgba(0, 0, 0, 0.75);
      z-index: 50;
   }
   .alert-box {
      position: fixed;
      top: 30vw;
      left: 20vw;
      width: 60vw;
      padding: 16px;
      z-index: 100;
      background: white;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.26);
   }
   .alert-box-action {
      text-align: right;
   }
   ```

* We can use this Alert functionality in 3 different ways:

**Approach 1:** Not to use external component and display error message using local property variable

```js
errorMessage: string = '';
...
this.authObservable.subscribe(
   responseData => {
      this.errorMessage = '';
      ...
   },
   errorMsg => {
      this.errorMessage = errorMsg;
      ...
   }
);
```
```html
<div class="alert alert-danger center-align">
    <p>An error occured:</p>
    <span>{{ errorMessage }}</span>
</div>
```

***

**Approach 2:** Using `*ngif` to display dynamic components. RECOMMENDED.

```js
// same lines from approach-1 plus
closePopUp(): void {
    this.errorMessage = '';
}
```
```html
<app-alert-shared [message]="errorMessage" *ngIf="errorMessage.length > 0" (closePopUp)="closePopUp()"></app-alert-shared> -->
```

***

**Approach 3:** Creating component programatically