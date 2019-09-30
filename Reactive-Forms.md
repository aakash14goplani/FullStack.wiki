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

* That is why `FormControl` takes more than one argument in the constructor that allows you to specify some validators. So you can either only pass one validator or multiple validators in Array of Validators. Here `validators` is build-in object imported from `@angular/forms` which has couple of most frequently used validators.
   ```js
   this.signupForm = new FormGroup({
      username: new FormControl(null, Validators.required),
      email: new FormControl(null, [Validators.required, Validators.email]),
      gender: new FormControl('male')
    });
   ```
* **Note:** Make sure to not call it, to not execute it, (i.e. `Validators.required()`) because you don't want to execute this method, it is a static method made available by validators, you only want to pass the reference to this method. Angular will execute the method whenever it detects that the input of this `FormControl` changed, it just needs to have a reference on what it should execute at this point of time.
***

### Getting access to controls

* As in a template driven approach, we can now use this form status to display helper/error messages but it works a bit differently because we access the controls differently.

* In the template driven approach, we would use `NgModel` to get the reference but this doesn't work here because form is not set up via `NgModel`.

* Here we have a `get()` method that allows us to get access to our controls easily, here you can either specify the control name (e.g. username) or the path to the control (e.g. objA.objB.username). 

* Along with `get()` method we use CSS classes `ng-touched`, `ng-invalid` etc to display error/helper messages:
   ```html
   <span *ngIf="!signupForm.get('username').valid && signupForm.get('username').touched" class="help-block">
      Please enter valid username!
   </span>
   ```
   ```css
   input.ng-invalid.ng-touched {
      border: 1px solid red;
   }
   ```

***

### Group Form Controls

* You can specify a path here (username => objA.username) because you might have a nested form. Let's say username and e-mail should be inside a `FormGroup`, so here, we could create a `FormGroup` named `userData`. `FormGroup` is not only there to be used on the overall form, you can still have form groups in the form groups.
   ```js
   this.signupForm = new FormGroup({
      username: new FormControl(null, Validators.required),
      email: new FormControl(null, [Validators.required, Validators.email]),
      gender: new FormControl('male')
    });
   ```
   CHANGES TO...
   ```js
   this.signupForm = new FormGroup({
      userData: new FormGroup({
        username: new FormControl(null, Validators.required),
        email: new FormControl(null, [Validators.required, Validators.email])
      }),
      gender: new FormControl('male')
    });
   ```

* We need to reflect this in our HTML template for that we need to update our synchronization and we easily do this by adding the `formGroupName` directive. Here, the `formGroupName` is `userData`. One last change - We need to update get to point to the path or to contain the path to that username and that would be `userData.username`.
   ```html
   <div formGroupName="userData">
      <div class="form-group">
         <label for="username">Username</label>
         <input type="text" id="username" formControlName="username" class="form-control">
         <span *ngIf="!signupForm.get('userData.username').valid && signupForm.get('userData.username').touched" class="help-block">
            Please enter valid username
         </span>
      </div>
      <div class="form-group">
         <label for="email">Email</label>
         <input type="text" id="email" [formControlName]="'email'" class="form-control">
         <span *ngIf="!signupForm.get('userData.email').valid && signupForm.get('userData.email').touched" class="help-block">
            Please enter valid email
         </span>
      </div>
   </div>
   ```

***

### Array of Form Control

**Allowing user to add dynamic input fields**   

**Use Case:** When the user clicks the button, I want to dynamically add a control to my form.

* The new field should be synonym to an array, for this we could use `FormArray`. `FormArray` holds an array of controls, so you pass an array here to initialize it. In this array, you could already initialize some form controls with new FormControl or leave it empty to not have any hobbies at the beginning.
```js
this.signupForm = new FormGroup({
   ...
   hobbies: new FormArray([])
});
```
```html
<div formArrayName="hobbies">
   <h4>Your Hobbies</h4>
   <button class="btn btn-default" (click)="onHobby()" type="button">Add Hobby</button>
   <div class="form-group">
      <!-- replicate this on every button click -->
      <input type="text" class="form-control">
   </div>
</div>
```
* Now when we click `onAddHobby()`, I want to add a new hobby to that array. For that I need to access my form and I need to tell TypeScript that this is of type FormArray to not get an error and now I can push a new control on this array, if we would have not casted this, we would get an error.
   ```js
   onHobby(): void {
    const hobbyControl = new FormControl(null, Validators.required);
    (this.signupForm.get('hobbies') as FormArray).push(hobbyControl);
   }
   ```

* We've created this with no default value, you could also change this behavior to pass an argument to `onAddHobby()` and then pre-populate it in place of `null`.

* We can also add validators. Finally we need to synchronize it with our HTML code. For this add a directive, `formArrayName` - this tells Angular that somewhere in this `div`, our array will live. 

* Now I now somehow need to loop through all the controls which are in this array. I will add an `ngFor` loop to loop through all my hobby controls and I also want to extract the index of the current iteration, I will need this to assign this input to one of these dynamically created controls because on this input I want to add the form-controls CSS class and very important, I need to add `formControlName` because we still need to synchronize this input with the dynamically created input.

* Now this dynamically created input will not have a name chosen by us but it is an array, so the name will simply be the index in this array, which is why I'm retrieving it here. So I can simply bind `formControlName`
   ```html
   <div class="form-group" *ngFor="let hobbyControl of controls; let i = index">
       <input type="text" class="form-control" [formControlName]="i">
   </div>
   ```

#### Note

In the following code:
```js
*ngFor="let hobbyControl of signupForm.get('hobbies').controls; let i = index"
```
This code will fail as of the latest Angular version. You can fix it easily though. Outsource the "get the controls" logic into a method of your component code (the `.ts` file):
```js
getControls() {
  return (<FormArray>this.signupForm.get('hobbies')).controls;
}
```
In the template, you can then use:
```html
*ngFor="let hobbyControl of getControls(); let i = index"
```
Alternatively, you can set up a getter and use an alternative type casting syntax:
```js
get controls() {
  return (this.signupForm.get('hobbies') as FormArray).controls;
}
```
and then in the template:
```html
*ngFor="let hobbyControl of controls; let i = index"
```
This adjustment is required due to the way TS works and Angular parses your templates (it doesn't understand TS there).

***

### Custom Validators

* So in the last lectures, we learned a lot about the creation and configuration and usage of our own forms.

Now let's use another cool feature we can easily implement when using the reactive approach, adding our

own validators.

Thus far, we always used the built-in ones and to be honest, with all the built-in ones,

you should be able to cover most of your use cases

but let's say we have some usernames we don't want to allow the user to use.

In this case, I will go to my TypeScript file and here I'll add a new property, forbiddenUsernames

for example and in this array,

I'll add Chris and Anna as forbiddenUsernames if written like this.

So now I want to create my own validator which checks whether the username the user entered is one of the

two usernames it specified here,

now a new validator can be added pretty easily.

A validator in the end is just a function which gets executed by Angular automatically when it checks the

validity of the FormControl and it checks that validity

whenever you change that control.

So a validator is just a function,

let's name it forbiddenNames.

Now a validator to work correctly needs to receive an argument which is the control it should check,

so this will be of type FormControl, a validator also needs to return something for Angular to be

able to handle the return value correctly.

This something should be a Javascript object

and now the following notation might look strange,

it should have any key which can be interpreted as a string and this is just TypeScript syntax for saying hey

we want to have a key-value pair where the key again can be interpreted as a string which is true for

a key in an object in general.

More importantly, the value of that key-value pair,

that should be a boolean.

So this function here should return something like let's say an object where we have name is forbidden,

this would be the key name which is interpreted as a string and it could be true.

So this is what this function should return in the end

for example, the message itself, the key name is up to us and therefore we can now add the logic in this

function. In our case here, I want to check if the value of the control is part of this

forbiddenUsernames array.

So I want to check if this forbiddenUsernames indexOf,

so if it contains a certain element and the element is the value of our control we pass here, the control

we're checking. If this is the case, I want to return an object

where I say name is forbidden,

any short error code you want, is true.

Now in the other case,

I want to return null

and now this is important,

if validation is successful, you have to pass nothing or null,

you should not pass this object with false.

This might sound counter-intuitive but that's just how it works,

it should be null

or you simply omit the return statement.

This is how you tell Angular that the FormControl is valid.

Well then this is all, we created our own form validator, our own validator here.

Important, it receives the control and it returns this object with an error code and then true

for example if it is invalid.

So now to add this, I'll go to my username and actually we now want to assign an array of validators,

so I'll change this appropriately and I will now add a reference to my forbiddenNames function again.

Don't execute it,

only pass a reference

and now if we save this, we get an error.

Now this can be a tough one to spot, what's going wrong here?

This error has something to do with the way Javascript handles this. In forbiddenNames,

I'm accessing this here.

Now this might look all right because I'm in this class and I access this forbiddenUsernames

but think about who is calling these forbiddenNames.

We're not calling it from inside this class, Angular will call it when it checks the validity,

at this point of time, this will not refer to our class here.

So to fix this, I actually need to bind this, the good old Javascript trick to make sure that this refers

to what we want it to refer to.

So with this in place, if we now let this recompile,

the error is gone.

Let's now check the validity of this input

here, it is invalid

but if I enter test here, it stays invalid.

The reason for this is that right now I'm checking

if control value is part of this array, this will return -1

if it is not part, well -1 is interpreted as true though.

So we need to check if this is not equal to -1.

So if this is not equal to -1, that means we did find it,

that means it is invalid.

So now with this in place, if we go back, inspect this again and type test here, you see it becomes valid,

if I type Anna here, it becomes invalid,

so our own validation here is working fine. Now

in the next lecture, I will have a look at this strange error code and how we can use that.

#### Error Codes

* In the last lecture, we added our own validator and we saw this strange error code, let's see what it

is up with this error code.

So right now, this form is invalid,

this field is invalid and the overall form is invalid,

I can still submit it though because I haven't disabled the button.

So if we have a look at this,

we see the errors property on our form,

if we open this, it's null though.

The interesting part is if we have a look at our controls here,

for example the userData and then there on the controls, the username, here if we have a look at the errors,

you see the name is forbidden

true key-value pair.

So this is where Angular actually adds the error codes on the individual controls on the errors object,

so we could take advantage of this by going back to the HTML code and finetuning this error message.

Let's say we want to say the username is required if the field is empty

and we want to say this is an invalid username if it is invalid.

So we could say this field is required here, our current check will not suffice though because here we

only check if it's valid in general,

so here we could simply wrap another span in there

and check if

signupForm get userData username errors,

if this has the name is forbidden error. If it does have this, I want to say this name is invalid.

I'll also add another span

and here we need to find out what the actual message is

if the field is required, so I'll enter the text here for now but then we need to check what the error

message would be.

So let's quickly submit this form here and check on our controls, userData and there on the controls,

the username

and there again, the errors, we see here the code will just be required,

so we can now check if it contains the required error.

With that in place,

if I now click in here and out of there, we see the field is required,

if I type Anna in there, we see the name is invalid

and if we type something valid, we don't see anything.

So this is how we can use these error codes

and of course you could also use ngSwitch here or any other set up.

The key thing is to understand that these error codes can be used to show the right error messages

and of course you can come up with even more complex set ups where you have TypeScript objects in your

TypeScript code where you map error codes to specific messages and dynamically output that here.

This is the basic example, the basic way of using these codes.

#### Async Validator

In the last lecture we saw how we can use these error codes and we also saw that we can add our own

validator,

we checked if the name is invalid, the username but typically, you might need to reach out to a web server

to check this.

That however is an asynchronous operation because the response is not coming back instantly,

instead it just takes a couple of seconds.

So we also kind of need asynchronous validators which are able to wait for a response before

returning true or false,

is it valid or not,

turns out we can create such asynchronous validators. So let's create one here in the app component,

I'll name it

forbiddenEmails, this asynchronous validator also takes the control as an argument.

Now we also need to return something here but this will not be an object with an error code and a boolean,

instead this will be a promise which wraps anything or an observable which wraps anything. For the observable,

you need to import it from rxjs/observable

and these are of course two constructs which handle asynchronous data, that's exactly what this validator

is about.

So here, I now want to create a promise in this validator, a new promise it will be which returns us anything

and as all promises, this receives a function with resolve and reject as arguments we can execute in that

function

and in that function, I now want to set a timeout, after one and a half seconds I one to return a response

to simulate the fact that we have an asynchronous task like reaching out to a server.

So this will be the function which gets executed after one and a half seconds, this anonymous function

here and here I will simply check if control value equals test@test.com.

Of course you could also check if it's part of an array,

I will simply check for this single e-mail address.

If this is the case, validation failed and as in the synchronous validator case, this is when I will return

an object with a key-value pair with this error code.

Here of course since we are in a promise, I don't return, I resolve

and again I resolve this object where I say emailIsForbidden, like this,

set this to true

and if we pass this check here,

so in the else case that we have a valid input, that we have a valid e-mail address, I will simply

resolve null.

Now of course, we need to return this promise in the end.

So with this, we set up our asynchronous validator,

now we can add it, let's add it to the e-mail and here you don't add it in this array of normal validators,

instead we use the third argument we can pass to FormControl,

this is an asynchronous validator or an array of such validators, just like the normal validators but reserved

for the asynchronous ones.

So here I will use my forbiddenEmails validator,

again don't execute it, simply pass the reference and you need to bind this if you plan on using this in

there,

I don't so I don't need to do it here,

now let's check if it works. If we compile this and we inspect the e-mail,

it's invalid, if I enter something here,

you see it stays invalid, if I enter test2, closely watch ngInvalid.

Did you see that? It changed to ngPending

because it was evaluating the input, then it changed to ngValid.

Now if I remove the two and therefore I will enter an invalid e-mail address because that's the one we're

checking for, it again switches to pending and then to invalid.

So this is now how the asynchronous validator works

and of course this would work with code where you reach out to the web for example and we correctly

therefore of course see our error message.

So these are asynchronous validators, really easy to add when using the reactive approach as you saw.

#### Status Change

* We're almost done with this section,

we worked a lot with reactive forms now and in the last lecture, at the end of it with the asynchronous

validator, you saw that the status of this input switched from invalid to pending to valid for example.

There actually is a form state you can track

in general, I'll do this here in ngOnInit. On my signupForm

and on each control of this form, so on get any control too, you have two observables you can listen to,

statusChanges

and valueChanges.

So let's listen to valueChanges.

As mentioned, this is an observable so we can subscribe to it

and as the first argument we passed a callback which is executed when new data arrives, so this will

be the value because we're listening to valueChanges and we can log the value here.

So if we do this, have a look at our form, if I type something here, you see with every keystroke,

the object here is printed, the value of the form actually. This make sense because the valueChanges

fired whenever we change something about the form,

so whenever we type into any input.

So this is valueChanges

and again you can also call this on an individual form control. I'm going to copy this and then comment it

out because we also have statusChanges.

So here, we receive the status

now, let's view this. Here

if I type something, you see invalid because the form is invalid.

If I type something in here where we have an asynchronous validator, you'll see it switched to pending

and then after 1 and a half seconds, to valid. So statusChanges and valueChanges, two nice hooks, observables

you can listen to or you can subscribe to if you really want to closely watch what happens in your form

or again on an individual control and want to react to that.

***

### Setting and Patching form values

* Not only can you listen to the updates in your form, you can also update the form on your own just like in the template driven approach, `setValue()` and `patchValue()` are there for you.

* You can on your form as a whole call `setValue()` and pass a JavaScript object which should now resemble the object structure up here (e.g. userData)
   ```js
   this.signupForm.setValue({
      userData: {
        username: 'Aakash',
        email: 'test@gmail.com'
      },
      gender: 'male',
      hobbies: ['cooking']
    });
   ```
* So if we do this, we should see that now our form is pre-populated with some values because we immediately call `setValue()` and of course you can also call this upon the click of a button.

* And as in the template driven approach, you also have `patchValue()` if you only want to update a part of the form, like for example change the hobby values
   ```js
   (this.signupForm.get('hobbies') as FormArray).patchValue(['Game_1', 'Game_2']);
   ```

* Just like template driven approach, in Reactive approach, `patchValue()` and `setValue()` are also available and the same is true for `reset()`, so if we want to reset the form after submitting it, we can simply call `reset()`.
   ```js
   onSubmit(): void {
     console.log('signupForm: ', this.signupForm);
     this.signupForm.reset();
   }
   ```

***

### Example

```html
<div class="container">
    <div class="row">
        <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
            <form [formGroup]="signupForm" (ngSubmit)="onSubmit()" #form="ngForm">
                <div formGroupName="userData">
                    <div class="form-group">
                        <label for="username">Username</label>
                        <input type="text" id="username" formControlName="username" class="form-control">
                        <span *ngIf="!signupForm.get('userData.username').valid && signupForm.get('userData.username').touched" class="help-block">
                            <span *ngIf="signupForm.get('userData.username').errors['nameIsForbidden']" class="help-block">Invalid username!</span>
                            <span *ngIf="signupForm.get('userData.username').errors['required']" class="help-block">Please enter valid username</span>
                        </span>
                    </div>
                    <div class="form-group">
                        <label for="email">Email</label>
                        <input type="text" id="email" [formControlName]="'email'" class="form-control">
                        <span class="help-block-pending" *ngIf="signupForm.controls.userData.controls.email.pending">Checking Email Validity...</span>
                        <span *ngIf="!signupForm.get('userData.email').valid && signupForm.get('userData.email').touched && !signupForm.controls.userData.controls.email.pending" class="help-block">Please enter valid email</span>
                    </div>
                </div>
                <!-- <div class="form-group">
                    <label for="username">Username</label>
                    <input type="text" id="username" formControlName="username" class="form-control">
                    <span *ngIf="!signupForm.get('username').valid && signupForm.get('username').touched" class="help-block">Please enter valid username</span>
                </div>
                <div class="form-group">
                    <label for="email">email</label>
                    <input type="text" id="email" [formControlName]="'email'" class="form-control">
                    <span *ngIf="!signupForm.get('email').valid && signupForm.get('email').touched" class="help-block">Please enter valid email</span>
                </div> -->
                <div class="form-group">
                    <label for="gender">Gender</label>
                    <div class="radio" *ngFor="let item of genders">
                        <input type="radio" formControlName="gender" [value]="item">
                        <label>{{ item }}</label>
                    </div>
                </div>
                <div formArrayName="hobbies">
                    <h4>Your Hobbies</h4>
                    <button class="btn btn-default" (click)="onHobby()" type="button">Add Hobby</button>
                    <div class="form-group" *ngFor="let hobbyControl of controls; let i = index">
                        <input type="text" class="form-control" [formControlName]="i">
                    </div>
                    <span *ngIf="!signupForm.get('hobbies').valid && signupForm.get('hobbies').touched" class="help-block">Please enter your hobbies</span>
                </div>
                <button class="btn btn-primary" type="submit" [disabled]="!signupForm.valid">Submit</button>
            </form>
        </div>
    </div>
</div>      
```
```js
import { Component, OnInit, ViewChild, AfterViewChecked } from '@angular/core';
import { FormGroup, FormControl, NgForm, Validators, FormArray, AbstractControl } from '@angular/forms';
import { Observable } from 'rxjs';

@Component({
  selector: 'app-reactive-forms',
  templateUrl: './reactive-forms.component.html',
  styleUrls: ['./reactive-forms.component.css']
})
export class ReactiveFormsComponent implements AfterViewChecked, OnInit {

  genders: string[] = ['male', 'female', 'others'];
  nationalityArray = ['indian', 'american', 'african'];
  signupForm: FormGroup;
  @ViewChild('form', {static: false}) formData: NgForm;
  forbiddenUserNames: string[] = ['Aakash', 'Goplani'];

  constructor() {  }

  ngAfterViewChecked(): void {
    this.addCheckboxes();
  }

  ngOnInit() {
    this.signupForm = new FormGroup({
      userData: new FormGroup({
        username: new FormControl(null, [Validators.required, this.forbiddenNames.bind(this)]),
        email: new FormControl(null, [Validators.required, Validators.email], this.forbiddenEmails)
      }),
      gender: new FormControl('male'),
      /*
        username: new FormControl(null, Validators.required),
        email: new FormControl(null, [Validators.required, Validators.email]),
      */
      hobbies: new FormArray([])
    });

    this.signupForm.get('userData.username').valueChanges.subscribe(
      (value) => {
        console.log('username value changed: ', value);
      }
    );

    this.signupForm.get('userData.email').statusChanges.subscribe(
      (status) => {
        console.log('email status changed: ', status);
      }
    );

    this.signupForm.setValue({
      userData: {
        username: 'Aakash',
        email: 'test@gmail.com'
      },
      gender: 'male',
      hobbies: ['cooking'],
      nationality: []
    });

    (this.signupForm.get('hobbies') as FormArray).patchValue(['Game_1', 'Game_2']);
  }

  onHobby(): void {
    const checkboxControl = new FormControl(null, Validators.required);
    (this.signupForm.get('hobbies') as FormArray).push(checkboxControl);
  }

  get controls(): AbstractControl[] {
    return (this.signupForm.get('hobbies') as FormArray).controls;
  }

  forbiddenNames(control: FormControl): {[s: string]: boolean} {
    if (this.forbiddenUserNames.indexOf(control.value) !== -1) {
      // tslint:disable-next-line: object-literal-key-quotes
      return {'nameIsForbidden': true};
    }
    return null;
  }

  forbiddenEmails(control: FormControl): Promise<any> | Observable<any> {
    const promise = new Promise<any>((resolve, reject) => {
      setTimeout(() => {
        if (control.value === 'goplaniaakash14@gmail.com') {
          // tslint:disable-next-line: object-literal-key-quotes
          resolve({'emailIsForbidden': true});
        } else {
          resolve(null);
        }
      }, 2000);
    });
    return promise;
  }

  onSubmit(): void {
    console.log('signupForm: ', this.signupForm);
    console.log('ngForm: ', this.formData);
    this.signupForm.reset();
  }

}
```
```css
.container {
    margin-top: 30px;
}

.help-block {
    color: red;
}

input.ng-invalid.ng-touched {
    border: 1px solid red;
}

input.ng-pending {
    border: 2px solid yellow; 
}
.help-block-pending {
    color: blue;
}

input[type='radio'] {
    margin-left: 0;
}

input[type="checkbox"] {
    margin-right: 4px;
}
```

***

### Related Topics

1. [Angular Forms](Angular-Forms)
2. [Template Driven Forms](Template-Driven-Forms)