### Introduction

* Angular elements is a feature of the angular framework that allows you to turn your normal angular components into native web components.

* The Web Components build with angular can only be used in angular project. We can have question - what is the use of angular elements if you can only use these elements inside of an angular app. The answer is they are useful for loading dynamic content.

* Example, let's say you got a content management system on your back and content editors can create HTML code that gets loaded into your angular app. As long as they are using plain HTML, it is fine. But what if you actually want to enable them to also use some of your Angular components in the HTML code they prepare.

* If they do that if they use your angular components selectors and you then load this content dynamically in your angler's app it will actually not work because your angular app is compiled ahead of time or even with just in time compilation it's compiled before the content is loaded. So if the content contains the selector off angular element of angular component does will not work it will not recognize that.
   ```html
   <div>content</div>
   <p>content</p>
   <app-custom-component>content</app-custom-component>    <!-- <= fail -->
   ```

***

### Installation

1. Install custom elements package: `npm install --save @angular/elements`
2. Install rxjs-compat package: `npm install --save rxjs-compat`
3. Install webcomponents elements package: `npm install --save @webcomponents/custom-elements`
4. Add following imports to `polyfills.ts`
   ```js
   import '@webcomponents/custom-elements/custom-elements.min';
   import '@webcomponents/custom-elements/src/native-shim';
   ```

***

### Implementation

* Assume we have a component which we want use in our CMS
   ```js
   import { Component, Input } from '@angular/core';
   @Component({
      selector: 'app-custom-alert-element',
      template: `
         <div class="row">
             <div class="col-sm-12">
                 This is an alert. {{ message }}
             </div>
         </div>`,
      styles: [`
         div {
            border: 1px solid black;
            background: salmon;
            padding: 10px;
            font-family: sans-sarif;
            text-align: center;
         }
      `]
   })
   export class CustomAlertElementComponent {
       @Input() message: string = '';
   }
   ```
* Now if I try to use this from another component, I can't:
   ```js
   content: string = 'custom-elements works!';
   ```
   ```html
   ...
   template: `
      <app-custom-alert-element message="content"></app-custom-alert-element>   <!--fails-->
      <div [innerHTML]="content"></div>   <!--prints successfully-->
   `
   ```

* So only div with `innerHTML` gets rendered and for our custom component, nothing gets rendered here. And the reason for this is that I rendered code as HTML but it's not recognized as an valid Angular Component. It will be considered as a normal native element, but since we don't have any native element that is named as "app-custom-alert-element", so this is ignored by browser parser as well. 

* Angular elements fixes this issue. It allows us to basically take our angular component and put it into a totally encapsulated self bootstrapping custom element which you can dump into your angular app.

* 
   ```js
   import { Component, OnInit, Injector } from '@angular/core';
   import { createCustomElement } from '@angular/elements';
   import { DomSanitizer, SafeHtml } from '@angular/platform-browser';
   import { CustomAlertElementComponent } from './custom-alert-element';
   @Component({
      selector: 'app-custom-elements',
      templateUrl: './custom-elements.component.html',
      styleUrls: ['./custom-elements.component.css']
   })
   export class CustomElementsComponent implements OnInit {
      constructor(private injector: Injector, private domSanitizer: DomSanitizer) { }
      content: SafeHtml = '';
      ngOnInit() {
         const alertComponent = createCustomElement(CustomAlertElementComponent, { injector: this.injector });
         customElements.define('random-tag', alertComponent);
         setTimeout(() => {
            // this.content = '<hr><div>Dynamic Content Update from Server!!!</div>';
            this.content = this.domSanitizer
                     .bypassSecurityTrustHtml('<hr><random-tag message="Dynamic Content Update from Server!!!"></random-tag>');
         }, 1000);
      }
   }
   ```







I want to do this on the alert element so you should make sure that you add the import to that.

So import alert component from.

And now it's alert component and of course it should also be alert component elements the name the constant

but we pass in the component to create custom element create custom element also needs a second argument.

This argument is used to configure this element and there we need to pass the injector we're using now

angular uses dependency injection as you know and the injector is basically the tool which diasters

injection and we provided to this custom element so that the element behind the scenes is able to connect

itself to our apps so to say.

Therefore we simply inject inject or so import injector from an Anglo cord and with it injected in that

optic you're passing to create custom element you add the injector key.

And as a value the inject or you're injecting That's a lot of injection going on I guess.

So what we get it a custom element and design it already is a native web component.

Now we can use custom elements API and important.

This is not an angular feature.

This is a feature provided by javascript and called the Finder.

This allows us to register a custom web component and again Elford element is just such a component.

It's the same as we could have built on our own.

So therefore here we first of all define the task by which you want to select it and just doesn't have

to be the same one as down here.

So we could also use my dash alert for example and then you in the element so not the component but

Alerta elements or a custom element.

Now with this we can use that.

So down there was my alert instead of app alert because I changed tack.

And now if we save this it compiles and if we go to our application nothing happens.

But if we inspect the console we actually got an error that we.

Well that doesn't find a component factory.

Now as I said Engler elements are only available in angular apps right now.

So what we have to do at this point of time is we have to add the entry components array to our app

module components essentially as an array of components which you don't use with selector or wire routing

but where you want to tell angular that you're eventually going to use it.

And this is exactly what will happen for de-lurk component.

We declare it.

That's important sort of dangler can find it but we also need to tell angular hey you won't see me use

a selector for this.

You won't see me loaded with routeing but eventually I will need it.

So please be prepared to load it when I need it.

And that is why we also have to load the angler component X using the alert component not our custom

element but the angular component here into our entry components aere.

And if we do that and we save the app will reload and we get at least a warning not an error.

Sanitising h TMail stripped some content.

Now the custom element is in the end a bunch of javascript code and does this sanitize So this can be

rendered with enraged him.

That's a security mechanism to a white cross-site scripting attacks.

We wanted this mechanism but in this case we know our content is safe and therefore we want to be able

to output it.

We can do this with the help of the dom sanitiser.

You can also uncheck this it's that Thoms sanitizer object or class which you need to import from at

angular platform browser.

And with that injected you can wrap this custom m HTL code which again behind the scenes will use a

lot of javascript.

You can wrap this with Dom sanitiser bypass security trust H.T. mail.

So it does H.T. mail code and whatever is connected to it is trusted.

So now with that if we reload this we do see our alert after a second but this time it's loaded as custom

element.

If we inspect that we see our template here and we see the styles we apply to it.

But this now actually is loaded as native web component still only usable in angler projects.

This will probably change in the future though.

But already useful for dynamic content like this since we sanitize it you should of course make sure

that you know that descanted is safe.

But with that you've got a really great tool to load content into your app and control it as an angle

angular component and do all the fun stuff you can do with components whilst getting it from another

source which is not hard coded into your angular project code when you're compiling it.