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
<app-alert-shared [message]="errorMessage" *ngIf="errorMessage.length > 0" (closePopUp)="closePopUp()"></app-alert-shared>
```

***

**Approach 3:** Creating component programatically

1. Create a placeholder/dummy directive
   ```js
   import { Directive, ViewContainerRef } from '@angular/core';
   @Directive({
      selector: '[appPlaceholder]'
   })
   export class PlaceholderDirective {
      constructor(public viewContainerRef: ViewContainerRef) { }
   }
   ```

2. Create component programatically:
   * You need to use `ComponentFactoryResolver` to create component programatically and use `resolveComponentFactory(<component-name>)` method to create desired component.
   * This method will return a component factory, not the component itself.
   * Now with that factory, we can use that factory to create a concrete component but for this, we also need a place where we can attach it in our DOM.
      * we can think of adding div with a local reference add here and with `@ViewChild`, we could get access to that but this is not how it works.
      * Angular needs a `ViewContainerRef` which is essentially an object managed internally by Angular, which gives Angular a reference/pointer to a place in the DOM with which it can interact
   * We can create a helper directive and now this directive needs to do one important thing, it needs to inject the `ViewContainerRef` and this automatically gives you access to the reference/pointer at the place where this directive is then used.
      * **Note**: we need to turn this into a public property, so that we can access that `ViewContainerRef` from outside.
   ```js
   constructor(
    private authService: UserAuthService, private router: Router, private componentFactoryResolver: ComponentFactoryResolver) { }
   ...
   @ViewChild(PlaceholderDirective, { static: false }) alertHost: PlaceholderDirective;
   alertSubscription: Subscription;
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
   private showAlertError(errorMessage: string): void {
      const alertComponentFactory = this.componentFactoryResolver.resolveComponentFactory(AlertSharedComponent);
      const hostViewContainerRef = this.alertHost.viewContainerRef;
      hostViewContainerRef.clear();
      const componentRef = hostViewContainerRef.createComponent(alertComponentFactory);
      componentRef.instance.message = errorMessage;
      this.alertSubscription = componentRef.instance.closePopUp.subscribe(() => {
         this.alertSubscription.unsubscribe();
         hostViewContainerRef.clear();
      });
   }

   ngOnDestroy(): void {
     if (this.alertSubscription) {
        this.alertSubscription.unsubscribe();
     }
   }
   ```

3. Register Component in `app.module`
   ```js
   @NgModule({
      declarations: [
         ...
         CustomAlertElementComponent
      ],
      imports: [...],
      providers: [...],
      bootstrap: [AppComponent],
      entryComponents: [CustomAlertElementComponent]
   })
   ```

4. Use this in template
   ```html
   <ng-template appPlaceholder></ng-template>
   <!-- Adding ng-template anywhere in template won't work, it has to be at top of HTML file i.e. line # 1 -->
   ```