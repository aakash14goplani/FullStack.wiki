* Reactive Approach - you actually define the structure of the form in Typescript code, you also set up the HTML code and then you manually connect it. This gives you greater control over form, you can fine tune every little piece about your form.

* It is dependent on `ReactiveFormsModule`, so import this in `app.module` file
   ```js
   import { ReactiveFormsModule} from '@angular/forms';
   ...
   imports: [
      ReactiveFormsModule
   ]
   ```

* Topics Covered:
   * [Creating Form in Code](#creating-form-in-code)
   * [Sync HTML and Form](#sync-html-and-form)
   * [Submitting Form](#submitting-form)
   * [Adding Validations](#adding-validations)
   * [Getting access to controls](#getting-access-to-controls)
   * [Group Form Controls](#group-form-controls)
   * [Array of Form Control](#array-of-form-control)
   * [Custom Validators](#custom-validators)
   * [Setting and Patching form values](#setting-and-patching-form-values)
   * [Example](#example)

***

### Creating Form in Code

* I will create a new property which will hold my form in the end and name it `signupForm` which will be of type `FormGroup` in `ngOnInit()`. 

* In a template driven approach, we had `ngForm` that was automatically creating wrapper for form similarly for Reactive approach `FormGroup` creates the wrapper and provides a group of controls. Therefore, the overall form also is just a form group.

* You should initialize property before rendering the template, since property is of type `FormGroup`, default initialization should also be of `FormGroup`
   ```js
   signupForm: FormGroup;
   ngOnInit() {
     this.signupForm = new FormGroup({ });
   }
   ```
* This is JavaScript object and we can configure it to have controls. Controls are basically just key-value pairs in this object we pass to the overall FormGroup. Controls are set using `FormControl`
   ```js
   this.signupForm = new FormGroup({ 
      username: new FormControl(null),
      email: new FormControl(null),
      gender: new FormControl('male')
   });
   ```

* In `FormControl` constructor, we can pass a couple of arguments,
   * the first argument is the initial state, the initial/default value of this control.
   * the second argument will be a single validator or an array of validators we want to apply to this control.
   * the third argument will be potential asynchronous validators.

* For now, I want to set an initial state for username and email to null to have an empty field but you could also pass a string like default username. For gender, lets set the default values as 'male'.

***

### Sync HTML and Form

* Actual form is in the HTML template, so we somehow need to synchronize our HTML inputs and our own form. Right now, Angular doesn't know which of our TypeScript controls here relates to which input in our template code, it actually doesn't even know that our form, signupForm here should be attached to this form.

* Right now it is auto-detecting that this is a form and it creates a form for us. We don't want it to do that, so we have to add some directives to overwrite this default behavior to give Angular different instructions.

* The first directive we need to add via property binding is the `formGroup` directive. This simply tells Angular, hey please take my `formGroup`, don't infer one, don't create a form for me, use my `formGroup` and we need to set up property binding here because we need to pass our form as an argument to the directive. So here we should reference our `signupForm`, the property we created here which stores our form. We're passing this via property binding to the `formGroup`.
   ```html
   <form [formGroup]="signupForm">
   ```

* Now this form is actually synchronized with the form we created in TypeScript but we still need to tell Angular which controls should be connected to which inputs in the template code, for this we get another directive. 

* On this input, for example, the username, we add the `formControlName` directive to tell Angular, hey the name of this input in my TypeScript form is username, and that's the control I want to connect to this input, so I simply pass username here.
   ```html
   <input type="text" id="username" formControlName="username" class="form-control">
   ```

* If you're wondering why I'm not using property binding, I'm passing a string here. So if you want to use property binding, you can do this by wrapping this in square brackets and then enclosing the username in single quotation marks otherwise it would search for a property named username but this is overly complicated, if you just want to pass a string, simply omit the square brackets and you're good to go.
   ```html
   <input type="text" id="username" [formControlName]="'username'" class="form-control">
   ```

* So with this we're telling Angular hey my form should be connected to the form stored in the signupForm property and in this form, this input here should be connected to the control with the name username.

***

### Submitting Form

* In the template driven approach, we used `ngSubmit()` directive on form element. We still do the same here because we still want to react to this default submit event which is fired by HTML, by JavaScript. So we still add `ngSubmit()` here and we could execute an `onSubmit()` method.
   ```html
   <form [formGroup]="signupForm" (ngSubmit)="onSubmit()">
   ```
   ```js
   onSubmit(): void {
    console.log('signupForm: ', this.signupForm);
   }
   ```

* The difference to the template driven approach is that we don't need to get the form via local reference, that actually wouldn't work anymore because we're not using Angular's auto-creation mechanism and we don't need to get this reference because we created the form on our own, we already got access to it here in our TypeScript code,

* This is the cool thing about the reactive approach, whatever you set up here as an object you pass to the FormGroup which makes up your form, that is what you get out as a value of the form. So you can bind it to your own model of your application and easily make sure that the form structure matches the structure of your model.

* This is how you can submit the form, you can still access the value as you did before (using `value` property) but now using your own form, the form you created in TypeScript.

***

### Adding Validations

* In the template driven approach, we would simply add `required` attribute to make this field required. In the reactive approach, it doesn't work like this because you're not configuring the form in the template, you're only synchronizing it with the directives `formControlName` and `formGroup`, but you're configuring it in the TypeScript code.

* That is why `FormControl` takes more than one argument in the constructor that allows you to specify some validators. So you can either only pass one validator or multiple validators in Array of Validators.
   ```js
   this.signupForm = new FormGroup({
      username: new FormControl(null, Validators.required),
      email: new FormControl(null, [Validators.required, Validators.email]),
      gender: new FormControl('male')
    });
   ```
* Here `validators` is build-in object imported from `@angular/forms` which has couple of most frequently used validators.
 
* **Note:** Make sure to not call it, to not execute it, (i.e. `Validators.required()`) because you don't want to execute this method, it is a static method made available by validators, you only want to pass the reference to this method. Angular will execute the method whenever it detects that the input of this `FormControl` changed, it just needs to have a reference on what it should execute at this point of time.
***

### Getting access to controls

* So in the last lectures, we added validation,

now as in a template driven approach, we can now use this form status to display messages

but it works a bit differently because we access the controls differently.

Let's say we want to display a message below the input here for the username

if that is incorrect.

So I'll add a span with a class of help-block again, the Bootstrap class and I'll say please enter a

valid username, like this.

Now in the template driven approach, we would place username on this and I say NgModel to get

the reference. This doesn't work here because again, this is not set up via NgModel,

this is not registered via NgModel but it's still very easy.

We can simply add ngIf of course because we want to determine whether to display this or not

and then we can get access to this by accessing our overall form

and here, we have a get method. The get method allows us to get access to our controls easily, here

you can either specify the control name or I will come back to this later,

the path to the control. Now for now the path is the name because we only have one level of nesting

in our form object and here, the name is username.

So this gives us access to this username control and now valid holds whether this control is valid

or not.

So if it's not valid, I want to output this

and of course again to give the user the chance to change it, I'll also check if signupForm

get username actually was touched.

So by adding this, we should see no messages displayed, if I click in there and click out of there,

we see the error and if I enter something valid, it's gone again.

So this is how easy you can get access to a control in your form with this get helper method.

Now I will repeat this for the e-mail here,

so we load the input here,

I will simply exchange username for e-mail and I will do it for the overall form,

here I can simply remove this get access here and just execute valid untouched on the overall

form which of course also has these properties.

So please enter validator might be the right message here and up here for the e-mail, it should be please enter

a valid e-mail.

So with this in place, we should see nothing right now, if I click in here and out of there, we see the

message for the username as before and for the overall form which is still there because e-mail is invalid

but now if I enter something valid there, we don't see it, if I remove this, we see the message for the

field here

and for the overall form again.

So now we're using the forms date again

and of course keep in mind, these CSS classes ng-touched, ng-invalid are still added.

So you can still go to your CSS code and say an input with ng-invalid and ng-touched should still

receive a border which is red for example.

So that is still possible,

the classes are the same as in the template driven approach,

so now if I click in there and leave it,

you see it now has a red border which disappears as soon as the value becomes valid.

So this is how you can still use the form state, important takeaway, you access your elements differently

with this get helper method to conveniently get access to them.

***

### Group Form Controls

***

### Array of Form Control

***

### Custom Validators

***

### Setting and Patching form values

***

### Example

***

### Related Topics

1. [Angular Forms](Angular-Forms)
2. [Template Driven Forms](Template-Driven-Forms)