## Introduction

* Form is something you can simply submit to the server. With Angular, you're creating a single page application, so there is no submitting to the server, instead you will need to handle the form through Angular and if you then want to submit something to the server, you will need to reach out via Angular's HTTP service

* Angular ships with some powerful tools that helps in handling/working with form 
   * allow you to get the values the user entered
   * it will also allow you to check if a form is valid
   * it will allow you to conditionally change the way the form is displayed
   * put some red borders around invalid controls

* Angular offers two approaches to deal with form - 
   1. **[Template Driven Forms](#template-driven-forms)** 
      * [Registering the controls](#registering-the-controls)
      * [Submitting and Using the Form](#submitting-and-using-the-form)
      * [Form State](#form-state)
      * [Adding Validations](#adding-validations)
      * []()
   2. **[Reactive Forms](#reactive-forms)**
      * []()
      * []()
      * []()
      * []()
      * []()

***

### Template Driven Forms

* Template Driven Approach - you simply set up your form in the template (in HTML code) and Angular will automatically infer the structure of your form i.e. which controls your forms has, which inputs and makes it easy for you to get started quickly.

* Angular infers such forms, create such a JavaScript object for us as it does when using the template driven approach. 

* It is dependent on `FormsModule`, so import this in `app.module` file
   ```js
   import { FormsModule } from '@angular/forms';
   ...
   imports: [
     FormsModule
   ],
   ```

* With this imported, Angular will actually automatically create a JavaScript representations of the form when it detects a form element in HTML code.

#### Registering the controls

* Angular will NOT automatically detect your inputs in this form. To avoid this you need to register controls manually, you need to tell Angular hey within that form element, what should be an actual control of my form!

* In the template driven approach, you simply pick the input which you want to add as a control and then you add `ngModel`, like this.
   ```html
   <input type="text" id="username" class="form-control" required ngModel>
   ```

* This will be enough to tell Angular, that this input is actually a control of form, so `ngModel` in the end is a directive made available in the forms module.

* Now for this to work, for this to be recognized as a control in your form, we need to give Angular one other piece of information, the name of this control and we do this by adding the normal HTML attribute `name`. 
   ```html
   <input type="text" id="username" class="form-control" name="username" required ngModel>
   ```

* Here `name` is nothing Angular 2 specific, `name` is the default attribute you can add to any HTML control. And with this, this control will be registered in this JavaScript representation of the form.

#### Submitting and Using the Form

* You might think that a good place would be on a click listener on submit button because this is a button we click when we want to submit the form, however this is not the best place to do it. 
   * Keep in mind that this button here is type submit, so if we click it as it is placed inside of an HTML form element, something else will happen, the default behavior of HTML will be triggered i.e. if you have a button in a form element, this button will submit the form, will send a request normally but besides that, it will also trigger a JavaScript submit event.
   
* Angular takes advantage of this and gives a directive we can place on this form element as a whole, it is called `ngSubmit` and it actually only gives us one event we can listen to.
   ```html
   <form (ngSubmit)="onSubmit()">
   ```

* To retrieve form values, we want to get access to the form created by Angular. We can use local references. We could place `#form` on the form element and now we could access this form element on the `form` reference in our template.
   ```html
   <form (ngSubmit)="onSubmit(form)" #form>
   ```

* Keep in mind the form element is kind of a selector for a directive built into Angular which will create JavaScript object automatically, we can get access to it by writing `ngForm` i.e. `#form="ngForm"`

* Finally we could pass `form` as an argument to the `onSubmit()` method and print it there.
   ```html
   <form (ngSubmit)="onSubmit(form)" #form="ngForm">
   ```
   ```js
   onSubmit(form: NgForm): void {
     console.log('success: ', this.form);
   }
   ```

* We also do have a value property and if we expand this, we indeed see a couple of key-value pairs here where we have the names of the controls, so the names we set up here and the name attribute like username and email, we find them here and then the values the user entered.

* With above approach you can access form only after submitting it. If you have a use case to access form data without submitting it, you can use `ViewChild()` 
   ```html
   <form (ngSubmit)="onSubmit()" #form="ngForm">
   ```
   ```js
   @ViewChild('form', {static: false}) formData: NgForm;
   someRandomMethod(): void {
     console.log('success: ', this.formData);
   }
   ```

* This is how we can submit such a form and how we can also get access to the form object created by Angular.

#### Form State

* Now we had a look at the **value** property which stores the input of the user in key-value pairs, we have a lot of other properties that allows us to really understand the state of our form.

* We can see which controls we registered here on the controls object, (e.g. e-mail, secret and username) and each control is of type `FormControl`, where each control then has a couple of properties, mostly the same properties we have on the overall form though.

* **Dirty** for example is true because we changed something about that form. If I reload the page and submit it now, you will see that dirty is false because I didn't type into any input, so therefore of course dirty is false.

* **Disabled** would be true if the form was disabled for some reason

* **Invalid** is false because we haven't added any validators, so it isn't invalid, it is indeed valid.

* **Valid** is true, because the form is valid right now,

* **Touched** property is for example to see did we click into some of the fields.
   * The difference to dirty would be that for dirty, we have to change the field, have to change the value of a field, for touch we simply have to click into it and now it would be touched

#### Adding Validations

* So as mentioned at the end of the last lecture, it would be nice if we could validate the user input,

something very important in any app you build.

Whilst you should still validate input on the server as the front-end can always be tricked, you can

greatly enhance user experience by also validating the input here,

for example we want to make sure that none of the fields here is empty and that the e-mail address

actually is a valid e-mail address.

So let's go back to our app component, to the HTML file, to the template and see how we can add such validators.

Now since we use the template driven approach, we can only add them in the template

and here we can for example add required to our username input. Now required is a default HTML attribute

you can add to an input, here however Angular will detect it,

so it acts as a selector for a built-in directive shipping with Angular and it will automatically configure

your form you could say, to take this into account, to make sure that now this will be treated as invalid

if

it is empty.

And on the e-mail, we can for example therefore also add required

and there also is an e-mail directive you can add.

Now e-mail is not a built-in HTML attribute,

it still is a directive

and keep in mind required is only treated as a selector for an Angular directive here.

An e-mail is simply another directive made available by Angular which makes sure that this is actually

a valid e-mail address.

So now if we save this and we have a look at our form here and I submit it, I can still submit it because

we haven't set up anything which would prevent us from doing so

but if we have a look at it and check the valid attributes, you see it is false.

And if I enter something here and I enter something here,

so it's filled but the e-mail address is still not valid,

you see that still valid is false.

Only if I turn this into a valid e-mail address here, only in this case,

now if we submit it,

now you see valid is true.

So now Angular tracks the state of this form and correctly informs us or gives us a chance of querying

it whether this form is valid or not and actually this does not only work on form level, if we dive into

the actual controls, you'll see that on the e-mail control,

we also have a valid attribute which is true.

So it tracks this on a per control level

and then also on a form level, now there also is another place where it tracks this and helps us.

If we inspect this e-mail element here in the HTML code,

you'll see that it adds a couple of classes because the form-control class here is by us, it's

a Bootstrap class to give it some styling but ng-dirty, ng-touched and ng-valid,

these are not classes added by us and the ng at the beginning makes it pretty clear who is responsible

for adding these classes.

Now watch these classes

if I remove the @ sign here,

you saw that ng-invalid was added and ng-valid was removed.

So Angular dynamically add some classes, giving us information, some CSS classes, giving us information

about the state of the individual control here whether it is dirty or not,

so whether we did change the initial value, whether it touched or not

so whether we clicked into it or not and whether it is valid or not.

Now with that information, we can style these inputs conditionally.

So let's in the next lecture take advantage of the fact that Angular tracks the state of the validity and

of the form overall and change the styling and the behavior the user experience with that form.

***

### Reactive Forms

* Reactive Approach - you actually define the structure of the form in Typescript code, you also set up the HTML code and then you manually connect it. This gives you greater control over form, you can fine tune every little piece about your form.