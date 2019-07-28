**Summary**

* **ngOnChanges** - Called after a bound input property changes
* **ngOnInit** - Called once the component is initialized
* **ngDoCheck** - Called during every change detection run
* **ngAfterContentInit** - Called after content (ng-content) has been projected into view
* **ngAfterContentChecked** - Called every time the projected content has been checked
* **ngAfterViewInit** - Called after the component’s view (and child views) has been initialized
* **ngAfterViewChecked** - Called every time the view (and child views) have been checked
* **ngOnDestroy** - Called once the component is about to be destroyed


We're nearing the end of the section, there is one thing you might have recognized before where you

weren't sure what it does.

What's up with this ngOnInit method we have in new components created through the CLI,

what's it doing? ngOnInit

is a lifecycle hook and Angular supports a couple of lifecycle hooks,

let's take a closer look.

If a new component is created in Angular

and of course Angular is responsible for creating these components when it finds one of our selectors

for example, it will instantiate a new version of that component and add it into the DOM.

So once a new component is instantiated, Angular goes through a couple of different phases in this creation

process and it will actually give us a chance to hook into these phases and execute some code.

We can hook into these phases by implementing some methods Angular will call if they are present.

The first phase, the first hook we can hook into is ngOnChanges and this may actually be executed

multiple times, it's executed right at the start when a new component is created but thereafter, it's

also always called whenever one of our bound input properties changes

and with that, I mean properties decorated with @input,

so whenever these properties received new values.

Now the second hook is ngOnInit,

this method gets executed once the component has been initialized.

This does not mean that we can see it,

it has not been added to the DOM yet so to say, it has not been displayed yet but Angular finished the basic

initialization,

our properties can now be accessed and initialized for example,

so the object was created you could say

and if you're interested, ngOnInit will run after the constructor. Then we have ngDoCheck, that

will also run multiple times,

actually this method will be executed a lot because this will run whenever change detection runs.

Now change detection simply is the system by which Angular determines whether something changed on the

template of a component or inside of a component I should say,

so whether it needs to change something in the template. So whether some property value changed from

1 to 2 let's say

and that property is output in the template,

well of course Angular needs to re-render that part of the template and ngDoCheck is a hook executed

on every check Angular makes. Now important, on every check,

so not just if something changed,

a lot of times ngDoCheck will run because you clicked some button which doesn't change anything

but still it's an event and on events, Angular has to check if something changed because how else would

it know?

You don't tell it,

right,

so it has to check on certain triggering events like you clicked somewhere or a timer fired or an

observable was resolved

and on these occasions, it will check your code and ngDoCheck will be executed.

Now whilst this might sound very inefficient, Angular does this in a very efficient way,

so change detection on Angular works pretty great and doesn't cost a lot of performance. ngDoCheck

is a great method to use if you want to do something on every change detection cycle, like maybe manually

inform Angular about some change it would not be able to detect otherwise, though that is a very advanced

use case.

Well then, we reach ngAfterContentInit,

this is called whenever the content which is projected via ng-content has been initialized.

So not the view of the component itself but instead you could say the view of the parent component,

especially the part which will get added to our component through ng-content. And ngAfterContentCheck

is executed whenever change detection checked this content we're projecting into our component.

ngAfterViewInit is then reached once the view of our own component has been finished initializing,

so once our view has been rendered you could say. And the same, ngAfterViewChecked, well that is called

whenever our view has been checked,

so once we are sure that either all changes which had to be done were displayed in the view or

no changes were detected by Angular.

And finally, if you destroy a component, for example if you placed ngIf on it and this gets then set to

false and therefore it removes it from the DOM, ngOnDestroy is called

and here's a great place to do some clean up work because this is called right before the object itself

will be destroyed by Angular.







