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
   * [Sync HTML and Form]()
   * [Submitting Form]()
   * [Adding Validations](#adding-validations)
   * [Getting access to controls]()
   * [Group Form Controls](#group-form-controls)
   * [Array of Form Control]()
   * [Custom Validators]()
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

In the last lecture, we created our form here in TypeScript.

The issue is it's nice to have it here but our actual form you could say lives in the HTML

template.

So we somehow need to synchronize our HTML inputs and our own form or this form in general with

our own form.

Right now, Angular doesn't know which of our TypeScript controls here relates to which input in our

template code, it actually doesn't even know that our form, signupForm here should be attached to

this form.

Right now, the one thing it is doing is it is autodetecting that this is a form and it creates a form

for us.

Now we don't want it to do that,

so we have to add some directives to overwrite this default behavior to give Angular different instructions.

For these directives to work,

you definitely need to make sure that you add the import to reactive forms module in your app module

otherwise you will get errors.

Now the first directive we need to add is here on the form itself via property binding, the

formGroup directive.

Now this simply tells Angular, hey please take my formGroup,

don't infer one,

don't create a form for me,

use my formGroup and we need to set up property binding here because we need to pass our form as an

argument to the directive.

So here we should reference our signupForm, the property we created here which stores our form.

We're passing this via property binding to the formGroup and now this form is actually synchronized

with the form we created in TypeScript but we still need to tell Angular which controls should be connected

to which inputs in the template code,

for this we get another directive. On this input here

for example, the username, we add the formControlName directive to tell Angular,

hey what's the name of this input in my form,

in my TypeScript form.

Well the name is username, this name here because that's the control I want to connect to this input,

so I simply pass username here.

If you're wondering why I'm not using property binding, I'm passing a string here.

So if you want to use property binding, you can do this by wrapping this in square brackets and then enclosing

the username in single quotation marks

otherwise it would search for a property named username but this is overly complicated,

if you just want to pass a string, simply omit the square brackets and you're good to go.

So with this we're telling Angular hey my form should be connected to the form stored in the signupForm

property

and in this form, this input here should be connected to the control with the name username.

Well now I can simply repeat this for the e-mail, here the name was e-mail, the name we set up here,

now this control is connected

and for the gender of course.

So in this input here,

I will bind this to gender.

Now with this, let's save this so that it compiles

and now let's have a look at it.

We don't see any errors which looks good,

we see that mail is preselected, looks promising because that was the default value we set when

we created the control in TypeScript and if we now switch to female, only one of the two is selected.

We also see if we select e-mail here, that the Angular classes are untouched, pristine,

valid and so on.

So it indeed looks like our inputs in HTML are correctly synchronized to our form we created in TypeScript.

So this was successful,

the next step is to actually submit the form to see how this works.

***

### Submitting Form

***

### Adding Validations

***

### Getting access to controls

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