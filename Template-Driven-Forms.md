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

* Topics Covered
   * [Registering the controls](#registering-the-controls)
   * [Submitting and Using the Form](#submitting-and-using-the-form)
   * [Form State](#form-state)
   * [Adding Validations](#adding-validations)
   * [Set default values in Forms](#set-default-values-in-forms)
   * [Two way data binding in Forms](#two-way-data-binding-in-forms)
   * [Group Form Controls](#group-form-controls)
   * [Handling Radio buttons](#handling-radio-buttons)
   * [Setting and Patching form values](#setting-and-patching-form-values)
   * [Using form data](#using-form-data)
   * [Resetting form values](#resetting-form-values)
   * [Example](#example)

***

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

***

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

***

#### Form State

* Now we had a look at the **value** property which stores the input of the user in key-value pairs, we have a lot of other properties that allows us to really understand the state of our form.

* We can see which controls we registered here on the controls object, (e.g. e-mail, secret and username) and each control is of type `FormControl`, where each control then has a couple of properties, mostly the same properties we have on the overall form though.

* **Dirty** for example is true because we changed something about that form. If I reload the page and submit it now, you will see that dirty is false because I didn't type into any input, so therefore of course dirty is false.

* **Disabled** would be true if the form was disabled for some reason

* **Invalid** is false because we haven't added any validators, so it isn't invalid, it is indeed valid.

* **Valid** is true, because the form is valid right now,

* **Touched** property is for example to see did we click into some of the fields.
   * The difference to dirty would be that for dirty, we have to change the field, have to change the value of a field, for touch we simply have to click into it and now it would be touched

***

#### Adding Validations

* _Whilst you should still validate input on the server as the front-end can always be tricked_, you can greatly enhance user experience by also validating the input using Angular, for example we want to make sure that none of the fields here is empty and that the e-mail address actually is a valid e-mail address.

* Now since we use the template driven approach, we can only add them in the template e.g. we can add required to our username input. Now required is a default HTML attribute you can add to an input, however Angular will detect it, so it acts as a selector for a built-in directive shipping with Angular and it will automatically configure your form , to make sure that now this will be treated as invalid if it is empty.

* And for the e-mail, there is an e-mail directive you can add. 
   ```html
   <input type="email" id="email" class="form-control" ngModel name="email" required email>
   ```
* Now e-mail is not a built-in HTML attribute, it still is a directive which makes sure that this is actually a valid e-mail address. Keep in mind `required` is only treated as a selector for an Angular directive here.

* So now if we save this and I submit it, I can still submit it because we haven't set up anything which would prevent us from doing so but if we have a look at it and check the valid attributes, you see it is false. If only all the fields are defined correctly, the valid state turns to true.

* Angular tracks the state of this form and correctly informs us or gives us a chance of querying it whether this form is valid or not and actually this does not only work on form level, if we dive into the actual controls, you'll see that on the e-mail control, we also have a valid attribute which is true. So it tracks this on a per control level.

* If we inspect this e-mail element here in the HTML code, you'll see that it adds a couple of classes like `ng-dirty`, `ng-touched` and `ng-valid`.

* In e-mail field, if I remove the `@` sign here, the `ng-invalid` was added and `ng-valid` was removed. So Angular dynamically add some classes, giving us information about the state of the individual control here whether it is dirty or not, whether we did change the initial value, whether it touched or not and whether it is valid or not.

* Now with that information, we can style these inputs conditionally.

#### Using Form States

* Angular tracks the state of each control of the form, whether it's valid and so on and conditionally also adds these CSS classes.

* To disable the submit button if the form is not valid - bind it to the `disabled` property which will set the disable state of this button to true or false depending on some condition and that condition would be - to check valid property on form reference:
   ```html
   <button class="btn btn-primary" type="submit" [disabled]="!form.valid">Submit</button>
   ```

* Angular adds the `ng-invalid` class to the input fields that are invalid and `ng-touched` to the fields that are invalid plus have been edited. We can use these CSS class highlight input fields with red border if they are invalid:
   ```css
   input.ng-invalid.ng-touched {
      border: 1px solid red;
   }
   ```

#### Display Error Messages

* You could also add a warning message (or some help text) below this input here for example `please enter a valid value` or be more precise - add `ngIf` to conditionally show this if the input value is wrong. To achieve this though, how do we determine whether this input/control does hold a wrong value.

* We can use a Bootstrap class, `help-block`, to make sure that this has the appropriate styling and then we could say `please enter a valid e-mail`.

* We only want to show this if an invalid value has been entered into the control associated with this input. A quick and easy way of getting access to the control created by Angular automatically is by adding a local reference to this input element itself and associating this now not with `ngForm`.
   ```html
   <input type="email" id="email" class="form-control" ngModel name="email" required email #emailInput="ngModel">
   ```
* Just like the form directive automatically added by Angular when it detects a form element, the `ngModel` directive here also kind of exposes some additional information about the control it creates for us.

* With this, we could simply check that if e-mail is valid or not in the helper block we previously added
   ```html
   <input type="email" id="email" class="form-control" ngModel name="email" required email #emailInput="ngModel">
   <span class="help-block" *ngIf="!emailInput.valid && emailInput.touched">Please enter a valid email</span>
   ```
***

#### Set default values in Forms

Thus far, we learned a lot about the template driven approach and how we can create great forms

with it.

Now let's move on, let's leave the world of validating the user input here

and let's say we want to define some default values which should be displayed, for example on the

dropdown here.

Right now, it's empty by default,

well would be nice if

one of the two questions would be selected, right?

For this, we can change the way we add ngModel.

Right now, we add it like this, without property or event binding nor two-way data binding,

well we can use it together with property binding, so let's add some square brackets around it, no

parentheses so we're not using two-way by binding as of now

and now we can bind it to a value and remember with it,

I mean the control, this input here which is turned into a control by Angular in the background.

So this select here can now be bound to a default value and you could either hardcode a string

into there,

don't forget the single quotation marks in this case

or you set up a property, like let's say default

question which would be pet. Pet

because that is one of the two valid values, the other one being teacher for this question here.

So now we can bind this to default question and if we now save this and let it reload, you'll see that

now pet is selected

and of course if we switch this to teacher, well it shouldn't be a surprise that the other value is

selected.

So now all of a sudden, we're using a default value

and of course this does not only work for the dropdown, it would also work for the username,

you could point to a default string there, pre-populating this field with a default username.

Very useful and something you should definitely keep in mind, that you are not limited to using

ngModel without any bindings,

you can use one-way binding, property binding to set a default value.

Of course this value can still be overwritten,

you can still pick a different option here.

***

#### Two way data binding in Forms

Sometimes you not only want to pre-populate a default the user entered but you also want to instantly

react to any changes.

Right now, everything about this form here only updates once I click submit,

then I get this form object where I can retrieve the value.

We don't use two-way binding, ngModel is either used without any binding or with one-way binding

but sometimes you instantly want to check something or simply repeat whatever the user entered,

let's show an example. For this question here,

I'm going to add a new form-group, Bootstrap style here below the dropdown,

I want to have a text area let's say to also introduce a new input,

let's name it

questionAnswer. I don't need the ID here, don't need columns,

I want to have three rows let's say

and I'll also distribute this over multiple lines

and now we could add ngModel to get access to whatever the user entered as a reply

but maybe for some reason, we instantly want to repeat this reply. So below this we could say your reply

and now we want to output the answer to the question.

Well for this, we could still use two-way binding on ngModel here and bind it to the answer property

here,

of course we need to introduce this answer property then there

and answer could be an empty string by default.

With this in place, let me also add a CSS class to the text area, form-control to give it some nice

styling.

If this reloads, we see our text area here and if I enter valid data here, for my first pet let's say,

a rabbit named Nelly, you instantly see that here. So you can still use two-way binding

and actually if I submit the whole form and open up the developer tools, you'll see in the value object,

this is still part of this value object,

it just is updated with every keystroke

but of course if we submit it, we will get a snapshot of the value at a point of time we hit submit.

So two-way binding is still possible,

you can still use ngModel with two-way binding and with that, you saw all three forms. No binding

to just tell Angular that an input is a control,

one-way binding to give that control a default value and two-way binding to instantly output it or do

whatever you want to do with that value.

***

#### Group Form Controls

Now let's say that on the value object we get when we submit the form, we want to group some things,

for example we want to group the secret and the questionAnswer and the username and e-mail to just have

some structure in our object because for a very big form,

we might want to have such a structure.

This would also be nice if we could then validate the validity, the status of our individual groups of

inputs,

turns out that's easy to do with the template driven approach. Here

on our first group, the username and e-mail, I already have a wrapping div with the ID userData here.

Now you can simply place another directive on it,

the ngModelGroup directive like this and this will now group this into,

well you guessed it, a group of inputs,

however ngModelGroup needs to be set equal to a string.

So for example, the userData,

this will be the key name for this group.

So now if I save this with ngModelGroup added, If I enter value here and here and hit submit and we

have a look at the value of the form, you'll now see that we have a userData field here which holds

another object where we now have e-mail and username.

Now not only did we add this extra field in our value, we also now have a different set up here in controls,

here

we also now have a userData control with all the properties you know on those controls, like valid and

so on.

So if we now simply inspect our HTML code and this div with the ID userData, you'll see that there also

we got the ng-dirty, touched and valid classes added.

So you can now also check the validity of this overall control here for example

which might be a nice feature in your form.

You can also get access to the Javascript representation by again adding a local reference to

the element which holds the ngModelGroup directive,

here for example userData would be a fitting name and then setting this equal to ngModelGroup.

So just like we did before with e-mail which was equal to ngModel, I'm now setting this reference

equal to ngModel group to get access to this Javascript object

and this would allow us to for example output a message if this whole group is not valid.

So we could simply output a paragraph here, userData is invalid which we add if userData, this is the local

reference created here,

if userData is not valid

and let's say it has been touched,

so userData touched is true. With that if this reloads,

you see that we don't see any message

but as soon as I click into one of the fields and then leave it,

you'll see userData is invalid was shown.

So now you really got a very finegrained control over your form with all these tools.

***

#### Handling Radio buttons

We're nearing the end of the first part of this section, the template driven approach,

there are still some things I want to show you, for example how to work with radio buttons.

We don't have any radio buttons in our form as of now, so let's add some. Let's add a property in the app

component first with some genders.

So this is simply an array where I have male and female and I don't want to insult anyone, I know there

are more genders nowadays, I'm going to go with the classic approach here just to keep it simple.

We have this genders array and now with that array, I want to output genders here,

so let's say below our

your reply paragraph here, I'll add a new div with a class of radio

and this div should be replicated for all the genders.

So I'm going to loop through my genders, maybe bind it to a gender variable and this is just a setup

of Bootstrap uses to give this some nice styling, of course

use any other setup to style your radio buttons here. I'm looping through all the genders

and now again in the bootstrap world, to create a nice looking radio button,

I'm going to wrap it in a label, this input here which is of type radio

and I'm going to wrap this over multiple lines too, just to make it all super simple to read and to understand

and here I will give it a name of gender because in a radio button, I can only select one of them in a group,

so

the name should be gender for whichever button is selected and I will place ngModel on it to make

it a control

and I will prepopulate or I set the value of this button equal to gender,

so this variable of my ngFor loop.

Now with that if we save this, we should see that we have some gender buttons, to output a text,

I need to add it here after my input.

So again, gender here

like that

and now we have male and female here

and if I just enter something so that I can submit the form and I pick male here, you will see that on

the value object here,

we got gender which is male and of course if I pick female, this will, you guessed it. be set to female.

So this is how you can easily incorporate radio buttons by binding or by placing ngModel on the

input as always, setting the value, of course you could also hardcode the value and that well makes

it usable just like any other input.

And if you want to set it to a default gender of course, you can use one-way binding again to make sure

that one of the two buttons is selected by default at the start

when you load the form. You can also of course add the required directive or attribute to that input

here to make sure that now the form will not be valid until one of the two has been selected,

so that works just like on any other input.

So I just want to highlight this because radio buttons can look like a very special case,

they aren't, they are used like any other input when using the template driven approach in your Angular

app.

***

#### Setting and Patching form values

We learned a lot about the template driven approach. Before concluding the first part of the module, let's

have a look at the suggest a username button here,

it doesn't work but I added this suggest username method here where I create a default username.

Now it would be nice that upon clicking this button,

we populate this username input here with this username.

Now you could think about some solutions using two-way data binding and they would probably work,

you could two-way data bind this to username property which you then change with this method,

I just want to show you a different approach.

Remember that we do have access to this form here

through @ViewChild, of course it would be nice if we could set the value of one of our inputs and turns

out we can.

For this, we get two different methods we can use.

The first one would be on our signupForm,

the setValue method here.

This allows you to set the value of the whole form

and here we need to pass a Javascript object exactly representing our form.

So we need to use or set up user data which is an object too where we have, let's check, a username

field, username set to the suggested name here

and then also e-mail set to maybe an empty string and secret set to pet maybe and

questionAnswer,

keep in mind this is this text area here,

so questionAnswer set to an empty string

and last but not least, the gender set to male and with this all added,

let's go to our template and hook up this button, this button here which is of type button so that it

doesn't submit the form and here I'll add a click listener

and target the suggestUserName method.

So if this now recompiles and we hit this button, you'll see super user was entered here,

however this approach does have one downside.

If we already had some value we enter there and then want to click suggest username, it overwrites

all our other content.

So this is not necessarily the best approach,

however it does show you how you can set the values of all controls with one convenient command, with

the setValue command where you pass an exact copy of that form, of the form value

I should say as a Javascript object and can overwrite the value of each control.

Now as mentioned, this is not the best approach so let's comment it out,

the better approach here would be to access the signupForm and now actually, the form object on it

because signupForm, this overall ngForm object is kind of the container of your form you could say

and there you also have the patch value method.

So this is not available on the signupForm itself but on the FormGroup wrapped inside of it

and here you can pass Javascript object too, where you only overwrite specific certain controls.

So here you could also pass user data,

let me restructure this so that it's easier to read, userData

and then inside of userData, here you might want to overwrite the username, set it to the suggested name

but don't overwrite any other value.

So with this in place, if I now save this and I already have an e-mail address entered and something here

and here and I click this button,

now it only added super user and left all my other controls untouched.

So set value and patch value,

important, patch value only available on the form wrapped by ngForm itself.

As a side note, setValue would be available here too.

So these two commands are very helpful,

setValue to set your whole form, patch value to overwrite parts of the form.

Very useful helper methods

I wanted to bring to your attention.

***

#### Using form data

We get a submit button and right now, we only log it,

now let's add something to our little form here, let's add a horizontal line below it and let's summarize

our data

maybe in a new Bootstrap row here,

so let's add a row class and then a column class

here, a very simple one.

Let's summarize our data there, I'll

place the horizontal line between the Bootstrap rows and I want to say or output my username here, I

want to output my mail address,

maybe my secret question and my answer to that question as well as my gender, so just a nice summary.

I only want to output this once the form has been submitted and then populate it with the data of my

submitted form.

So in the app component here, I could add a new property named user maybe, which is a Javascript object,

which holds a username property,

let's set it to an empty string by default, an e-mail property and these names here of course don't have

to match the control names in your form, that's a brand new Javascript object not related to your form

directly at least.

Then here, we might also have a secret question which is a string and then we have the answer which is

a string and finally, the gender which is a string.

So that's my user object as created by default

and when submitting the form, I want to update it.

So here I then want to say this user and there I want to access the username let's say and set this equal

to my sign-up form, access the value of this form and there we know we have a username input field,

like this and replicate this.

Now also for the e-mail and of course value of course was available on the user data grouping though,

so username and e-mail was in the user data module group, keep this in mind, so we have to access this model

group property first before we can access the final username and e-mail.

However, the secret question here was available like this,

we did name the control

secret though, so make sure to use secret here when accessing it in the form value

and the answer,

well let's see which name we gave this, we gave it the name questionAnswer,

so let's use this when accessing the form

and finally we want to set the user gender equal to what we stored in the sign up form, here

we did name this control gender too,

you can check it down there, gender.

So with that, we now update all that information in our user,

maybe we also want to track whether we did submit the form, so

we do have submitted property set to false initially and we set this to true here because well guess

what, we submitted the form

and with that, we could place ngIf on our row here to check whether the form was submitted and only if

it was submitted

I want to display this block and here,

I then want to output user, username

and of course all the other information we gathered like user.email here,

so let's quickly add all of this. Here the question would be your first

and then we store user secret question, here we have the answer and so on.

Of course structure this in whatever way you want to structure it,

I just want to show you how you can access your values and use them.

And with this all in place,

now you don't see that section by default

but if I enter something here like Anna or let's adjust the username actually, my e-mail address, my

first pet which is Nelly and then the gender, I think that surprises you,

that's not correct though.

So let's hit submit

and now we see the data here at the bottom.

This is how you can extract the data, how you can use it, how you can add a property like submitted to

make sure you only display certain sections of the form was submitted and how you in the end use that

data.

One more thing before we move on to reactive forms though.

***

#### Resetting form values

In the last lecture, we saw how we can finally submit the form, extract the data we want to extract, just

so that you saw this too, that you can access the value property on your form.

Now let's say we did extract all the data and now we want to reset the form,

well turns out this is super simple. On our form, signupForm in this case which again is just fetched

directly from our template with @ViewChild, on this form,

we can call reset like this and this will reset the form and what this means is it will not only empty

all the inputs,

you could do this with setValue too as you learned,

it will also reset the state like the valid, the touched and so on, these properties.

So now if I enter something here again like this and I hit submit, you'll see everything is empty and

if we inspect it, you'll see that also the classes have been reset to pristine and valid and so on,

so it's really like the page was loaded again, very helpful to know this, how to reset the forms. With that,

you got a great overview over how you can quickly create powerful forms with Angular, with the template

driven approach,

this approach might be well-suited for the majority of your use cases, during the rest of the module

though, we're going to have a look at the other approach, the reactive approach which gives us even

more control over our forms and which allows you to create more powerful forms, your own validators

and much more.

So let's dive into this in the next lectures.

***

#### Example

```html
<div class="container">
    <div class="row">
        <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
            <!-- <form (ngSubmit)="onSubmit(form)" #form="ngForm"> -->
            <form (ngSubmit)="onSubmit()" #form="ngForm">
                <div id="user-data" ngModelGroup="userData" #userData="ngModelGroup">
                    <div class="form-group">
                        <label for="username">Username</label>
                        <input type="text" id="username" class="form-control" ngModel name="username" required #nameInput="ngModel">
                        <span class="help-block" *ngIf="!nameInput.valid && nameInput.touched">Please enter a valid username</span>
                    </div>
                    <button class="btn btn-default" (click)="suggestUserName()" type="button">Suggest an Username</button>
                    <div class="form-group">
                        <label for="email">Mail</label>
                        <input type="email" id="email" class="form-control" ngModel name="email" required email #emailInput="ngModel">
                        <span class="help-block" *ngIf="!emailInput.valid && emailInput.touched">Please enter a valid email</span>
                    </div>
                </div>
                <span class="help-block" *ngIf="!userData.valid && userData.touched">**Please enter valid user data**</span>
                <div class="form-group">
                    <label for="secret">Secret Questions</label>
                    <select id="secret" class="form-control" [ngModel]="defaultQuestion" name="secret">
                        <option value="pet">Your first Pet?</option>
                        <option value="teacher">Your first teacher?</option>
                    </select>
                </div>
                 <div class="form-group">
                    <textarea name="questionAnswer" id="questionAnswer" rows="3" class="form-control" [(ngModel)]="answer"></textarea>
                    <span>Your reply: {{ answer }}</span>
                </div>
                <div class="form-group">
                    <label for="game">Select Game</label>
                    <div class="radio" *ngFor="let game of games">
                        <input type="radio" name="game" [value]="game" [ngModel]="defaultGame">
                        <label>{{ game }}</label>
                    </div>
                </div>
                <button class="btn btn-primary" type="submit" [disabled]="!form.valid">Submit</button>
            </form>
        </div>
    </div>
    <div class="row" *ngIf="submitted">
        <hr>
        <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
            <table class="table table-bordered table-responsive table-striped table-hover">
                <thead class="thead-dark">
                    <tr>
                        <td>User Content</td>
                        <td>Values</td>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Name</td>
                        <td>{{ user.username }}</td>
                    </tr>
                    <tr>
                        <td>Email</td>
                        <td>{{ user.email }}</td>
                    </tr>
                    <tr>
                        <td>Secret Question</td>
                        <td>{{ user.secret }}</td>
                    </tr>
                    <tr>
                        <td>Answer</td>
                        <td>{{ user.questionAnswer }}</td>
                    </tr>
                    <tr>
                        <td>Game</td>
                        <td>{{ user.game }}</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
</div>  
```

```css
.container {
    margin-top: 30px;
}

input.ng-invalid.ng-touched {
    border: 1px solid red;
}

.help-block {
    color: red;
}

#user-data.ng-invalid.ng-touched {
    border: 1px solid red;
    padding: 1%;
}

input[type='radio'] {
    margin-left: 0;
}
```

```ts
import { Component, OnInit, ViewChild } from '@angular/core';
import { NgForm } from '@angular/forms';

@Component({
  selector: 'app-angular-forms',
  templateUrl: './angular-forms.component.html',
  styleUrls: ['./angular-forms.component.css']
})
export class AngularFormsComponent implements OnInit {

  @ViewChild('form', {static: false}) formData: NgForm;
  defaultQuestion: string = 'pet';
  answer: string = '';
  games: string[] = ['indoor', 'outdoor', 'not interested'];
  defaultGame: string = 'outdoor';
  submitted: boolean = false;
  user = {
    username: '',
    email: '',
    secret: '',
    questionAnswer: '',
    game: ''
  };

  constructor() { }

  ngOnInit() {
  }

  suggestUserName() {
    const suggestedName = 'Aakash Goplani';
    console.log('suggestedName');
    /* this.formData.setValue({
      userData: {
        username: suggestedName,
        email: ''
      },
      secret: '',
      questionAnswer: 'Your answer goes here...',
      game: 'indoor'
    }); */
    this.formData.form.patchValue({
      userData: {
        username: suggestedName
      }
    });
  }

  /* onSubmit(event: NgForm): void {
    console.log('success: ', event);
  } */

  onSubmit(): void {
    console.log('success: ', this.formData);
    this.submitted = true;

    this.user.username = this.formData.value.userData.username;
    this.user.email = this.formData.value.userData.email;
    this.user.secret = this.formData.value.secret;
    this.user.questionAnswer = this.formData.value.questionAnswer;
    this.user.game = this.formData.value.game;

    this.formData.reset();
  }

}
```

***

#### Related Topics

1. [Angular Forms]()
2. [Reactive Forms]()