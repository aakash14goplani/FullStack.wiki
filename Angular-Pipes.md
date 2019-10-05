Topics Covered:   
[Introduction]()   
[Using Pipes]()   
[Passing parameters to Pipes]()   
[Chaining multiple Pipes]()   
[Custom Pipes]()   
[Passing parameters to Custom Pipes]()   
[Filters]()   
[Pure and Async Pipes]()   

### Introduction

 Pipes are a feature built into Angular 2 which basically allows you to

transform output in your template.

This is the main purpose of a pipe,

it transforms some output.

Now there are pipes for different types of output and also for synchronous and asynchronous data,

we will have a look at this throughout the course,

the general theme is always the same though.

A basic example would be the following,

you have a username, that's a property in your component,

for example here it holds a string, Max.

Now you want to output that username in your template and for this you probably use string interpolation

as you learned it throughout the course.

Now that's all right but then you decide it would be nice if the output which is Max

if you do it like this, would be all uppercase but only when you output it.

So you don't want to change the property itself to uppercase because imagine you use that throughout your code

and it should still be as you assigned it up there

but you want to transform the way it is displayed

once you render it to the screen.

Now for this, you could use a pipe, namely the uppercase pipe,

this actually would be a built-in pipe and we will have a look at the built-in pipes in a second.

Now with that built-in pipe in use, you would now see Max, all uppercase being printed to the screen

because this is what this pipe does,

it transforms the value.

Now that is the main purpose of pipes, transforming values,

***

### Using Pipes

I get a little example project set up here and you can find it attached to this video.

Now the code responsible for what you saw here on the screen is basically this app component template

where I output a list of servers and the servers are stored here in my app.component.ts file,

I got the servers array which simply holds a couple of Javascript object, each representing a server and then

at the bottom here, I got a little helper class which simply retrieves the right CSS classes which should be

attached to that list group item depending on the state of the server,

if it's stable or offline.

So this is the project we're starting with,

it looks all right but we get a couple of things we could fix here.

Now for example, we get a server name which looks all right to me but then we get this instance type

here, medium, large, small and we get the state.

Now you could for example put this instance type to be all uppercase and the date,

I'd like to change something about the state too

but let's start with the instance type, medium, large, small here to see how to use pipes and you will

see it's actually pretty simple. To change it,

we have to go to the template, to the HTML file because remember, a pipe is only responsible for transforming

the output,

so the right place to use it logically is the template.

Now here, I want to change this server instance type thing here.

I'll just bring it into a new line here

and the same for server started just to make it a bit easier to read

and now I would like this server instance type to be uppercase.

Now that's easy to achieve,

we just add the pipe symbol, hence the name, pipes and then the name of the pipe

and as mentioned before, there are a couple of built-in pipes and you can also build pipes on your own,

we will have a look at this in one of the next lectures.

Now a good built-in pipe for making this all uppercase of course is the uppercase pipe you saw in the

slide before. With that added, you

now see if you save this and go back to your webpage, that all the instance types here have been converted

to be uppercase.

So without changing anything else, without and that's important, changing the property itself, here

the instance types are still lowercase, without changing anything here,

we change the way users can view it simply by adding a pipe here.

That looks pretty good to me,

now let's move on to the date and for this, we get another pipe we could use.

So if we have a look at the HTML code here, the server started output here is responsible for rendering

the date,

well if we add the pipe symbol here too, we could add the date pipe, another built-in type and I will

come back to where you find those built-in pipes in a second.

Now with this added, let's save this and now you see out of the box,

this looks much nicer but it might not be the way you want it to look.

So let's learn more about how to configure pipes in the next video.

***

### Passing parameters to Pipes

In the last video, we added a couple of pipes, the uppercase pipe to transform the instance type and the

date type to transform the type

but as I mentioned at the end of the last video, it would be nice if we could configure a pipe because

this layout here, this way of displaying the date might not be the layout, the format of the data you

want to output. So it would be nice if we could parameterize a pipe

and we can. For example on the date here, we can add a parameter to configure the pipe by adding a

colon

and this is the case for any pipe, you configure it, you pass a parameter to it by adding a colon,

of course the pipe needs to be able to handle a parameter

and again I will come back to where to find out how these pipes work or what the built-in pipes do,

how they can be configured in a second. The date pipe can take a parameter and we simply add it

after this colon.

Now the date pipe expects to receive a string parameter,

so let's pass a string and there, you basically set up the date.

I'll come back to the options you have in a second,

now for the moment let's just enter fullDate, camel case,

so a capital D.

Let's save this and go back to our application and you see, now we get a better formatted date.

Now might still not be what you want but again I will come back to other options in a second,

it is what I like to see here and this is how easy you can parameterize a pipe. You can pass parameters

by simply adding a colon and then the parameter. As a side note, if you would have multiple parameters

here, you simply separate them with additional colons.

So the date pipe doesn't take an additional parameter but if it would, you could pass it by adding another

colon and then the second parameter.

Now with this basic functionality set, let's have a look at where you can learn more about the built-in

pipes and how you can configure them.

Let's dive into this in the next lecture.

***

### Chaining multiple Pipes

Now with our pipes being added and parameterized, it's also important to know that you can combine pipes

in Angular.

So far, we only use pipes on their own, so we added the date pipe to our server started output here

and we added the uppercase pipe to the instance type.

Now what if we wanted to yes, format the date like this

but then for some reason, also make it all uppercase?

Now you can simply chain pipes by adding a pipe symbol after a pipe, so we could add uppercase here.

Now the order might be important,

generally it will be parsed from left to right.

So server started gets into this pipe here,

so the date pipe gets applied to our server started property output here, to the string interpolation.

The uppercase pipe then gets applied to the result of this operation

and I can show this if I save it like this,

you see that the date indeed is uppercase.

Now if I switch positions here and put the uppercase pipe first and then parse the date, you see we get

an error

and if we open up the console and view this error, you see that this argument here is not correct

for the uppercase pipe,

it doesn't know how to parse it because it is a date and not a string

and there are elements which can't be turned into uppercase.

So this is why it's important to watch the order,

you should apply the pipes in the order you want to transform your input. So transforming the date into

something which can be parsed first is absolutely fine

and as you will see, will work correctly, you see it here but the other way around wouldn't work in this

example.

So again always keep this order in mind, from left to right,

this is how it gets executed and how pipes get applied. With that out of the way,

let's create our own pipe in case there is some functionality we need which is not available in one

of the built-in pipes.

***

### Custom Pipes

Thus far, we already learned a lot about the built-in pipes or on pipes in general. You learned how to use them,

where to find out more about them, how to pass parameters or possibly multiple parameters and also how

to chain pipes.

This is great but sometimes, you need some functionality which just isn't built-in,

in this case you need to create your own pipe

and thankfully, this is super simple.

Now creating our own pipe is as simple as creating a new file in your app folder and then giving it

a descriptive name,

for example here I want to create a pipe which shortens my words, the input because let's say I want

to shorten this name of my server,

so the testing environment server somehow gets cut off.

Now for this, I will create a ShortenPipe, so I will name the file shorten.pipe.ts, to keep

this naming convention of being descriptive about what's in a file.

Now this newly created TypeScript file should simply hold a class which I export of course which

I'll name ShortenPipe. Now this ShortenPipe, this class needs to have one special method to be usable

as a pipe and whilst not strictly necessary,

it's a good practice to implement a certain interface which requires you to implement the method,

the interface is called PipeTransform and you need to import it from @angular/core.

So make sure to add this import at the top, PipeTransform from @angular/core

and with that implemented, you see that I now get an error in my IDE,

you would also get an error if you now try to compile this

because what we need to do here is we need to apply or we need to provide the transform method.

Now adding the transform method like this still is not 100% correct,

transform needs to receive the value which should get transformed.

So we need to get the value here which is of type any

and then we would receive a list of arguments.

Now for now our pipe here doesn't take any arguments, so I will omit any other arguments here in the

transform method,

so we only received the value.

Now to shorten this value, a quick and easy way to do this would be to return

and this is important,

transform always needs to return something because a pipe is just you put something in,

you get something out,

so you need to get something out otherwise it won't work.

So here, we want to return a new string and this new string should be the old

value but somehow shortened and we could simply use the substring method, substr,

this is a built-in method Javascript offers, where you can define how long this string, the substring we

want to extract should be.

So you want to start at index 0, at the start of the value and then let's say we want to have it 10 characters

long,

this would only give us back the first 10 characters.

Again we can see this if we save it like this, returning the substring of values so that we only get

the first 10 characters.

Now to use this pipe,

we need to go to app module and add it to declarations here, the ShortenPipe.

So just like components and directives, you also need to add pipes to declarations.

Make sure to also add the import pointing to the shorten.pipe.ts TS file, of course as always without

the .ts at the end here.

Now with this added, we make this pipe available and then we can go to our app component and use it

let's say but how would we use it?

Well we have to go back to the ShortenPipe first,

this class is implementing the interface we need to implement but it lacks one important thing, we need

to add a special decorator, the @Pipe decorator which is also imported from @angular/core. In the @Pipe

decorator,

you can specify the name for the pipe by simply adding name and then for example, shorten. Now by setting

it up like this,

you can now go to your template and on the server instance type, which is, excuse me on the server name,

here, we simply add a pipe symbol and now shorten our own pipe.

Now if we do this and save, you see it gets cut off

and if we count the characters,

this looks like 10 characters. So now our ShortenPipe is in use,

it's not super pretty though. So we can improve our pipe and this is now something which is not really

related to pipes,

I'm simply adding a new string to my shortened string and this will simply be three dots and maybe a

blank space in front of it.

So now the shortening should look a bit prettier because now we cut it off,

though we always see the three strings,

so another improvement might be to first check if the character,

excuse me, if the string is really longer than 10 characters.

So here I first check if value length is greater than 10 characters because only if it is greater,

only in this case

I want to shorten it,

otherwise I will return the unchanged value.

So now in this case, you see if this reloads, it shortens all these names

but if we were to remove the server here and the blank space on the first server, so that it's just

for production, therefore it just has 10 characters,

you see now we don't have the three dots here because we improved our pipe but this is all pure Javascript

tuning, not really related to pipes,

the important part about pipes is that you

a)

add this pipe decorator,

b) make sure you have the transform method possibly enforced by adding the PipeTransform interface which

is a good idea, which is a good practice and c) by adding your pipe to the declarations array in your

app module.

And with that, you're good to use your own pipe and to create your own pipes and adjust them to your needs.

Now let's improve this pipe in the next lecture.

***

### Passing parameters to Custom Pipes

In the last lecture, we created our first pipe, the ShortenPipe and it's already working quite well

but it would be nice if we could allow the user to specify the number of characters at which point you

want to shorten the pipe or shorten the value.

Right now, we're always using 10 characters as a limit,

this is hardcoded into the pipe and this might not be the best pipe you can build,

instead it would be nice if we would receive a second argument in the transform method, the let's say limit

and this should simply be a number.

Now limit would be what you then use here in the check,

so only if it's greater or if it has more characters than you want to shorten it

and then of course you use limit here in your substring method too.

Now with this little change, you allow the user to pass a parameter to the pipe because now you receive

a second argument in the transform method

and since you receive this second argument here, the user may pass one parameter to the pipe.

You don't need to change anything else, don't need to change anything in the decorator,

this is all.

Now with this, we can go to our app component and if we would leave it like this, you see it's not shortened

at all because we're not passing any limits, therefore it's undefined, therefore we always fail this

check whether it is too long, therefore we always return the original value

but if we do pass a parameter and remember, we do this by adding a colon and then the value, let's say

five, if we do this and save this,

now you see we're shortening after five characters

and if we pick 15, now you see the first two names go through quite well because they are short enough

but these last two names are shortened.

And this is how you can of course add multiple parameters,

you would add another parameter simply by adding another argument here.

So this would be another arg of the type you want it to be, whatever it is

and then with that added, you could simply add another colon and your second parameter.

This is how you parameterize your own pipes

and of course you could also chain them with built-in types and so on, you can use it like a built-in

pipe,

it's just your own pipe.

So this is awesome,

let's now go on to an advanced use case and to some limitations you might face when using pipes.

***

### Filters

In the last lecture, we created our own pipe

and we also allow the user to pass a parameter.

Now I want to create another new pipe because I want to show you something which might look strange

at the beginning.

Let's add a new element here above our unordered list and this should be an input field,

so input of type text.

I want to allow the user to filter our servers, for example by status so that once you type stable

in there, you'll see servers with the status stable.

So therefore, I need this input text field and I want to use two-way data binding to bind it,

so ngModel and bind this to filteredStatus

for example, this of course would be a new property I set up here in my component,

so below all my servers, I have filteredStatus which is an empty string at the beginning, filteredStatus

like this.

So if we save this, we should see this new input field here at the top,

let's maybe add a horizontal line below it just for styling reasons

and with that, we can enter something here

but of course, this does not do anything.

Now I want to build a pipe which I can apply to this list somehow, which allows me to then only view

the servers which do indeed fulfill the requirements here.

So to do this, I will add a new pipe here and for this, I will now use the CLI, so ng generate pipe would

be the shortcut here or just g p and then the name of your pipe and I will name it filter, filter pipe.

So by typing filter, this gives me also a testing file which I don't need but then the filter pipe here

and there you can see it also pre-populates the name here in my @Pipe decorator and it gives me this

interface and gives me this transform method in its most basic form.

So in here, I want to allow the user to filter and I will indeed get an argument,

the first argument of this list of arguments and this will be what the user entered,

so the filter string you could say and this will be a string.

Well and then here, I want to implement some logic which allows me to only return the elements of the

array which fulfill this argument or which fulfill this filter string here where the status of

the server matches this filter string to be precise.

For this, I will

first of all check if value.length and value will here be the array of servers,

it doesn't have to be a string,

this is the first important take away, it can also be an array

here, it can be any data you output in the end.

So here, I want to check if the value.length is zero, so if it's empty, in which case I will just return

values, so

I will basically just quit,

there is nothing to display.

And now after checking this,

the interesting part happens here.

I simply want to check where I want to loop through all my items in my value and value here will

be an array,

keep this in mind and then I want to check if my status of each server matches the filter string up

here.

So for this, I can simply check if item.status

and of course you could write this more generic and pass the to be filtered property here as a second argument,

like propName which is a string and then you could simply say item propName in square brackets,

so if this equals my filter string. Only if this is equal, only in this case I want to return it.

So I should add a new result array,

this is an array I will use temporarily here and I will push new items on this result array.

So I will push any items on this array which fulfill my criteria here, which are or which have a

status or a propName in general equal to my filter string.

So here I will then push item on this array and return this result array in the end and therefore, this

result array will only hold the items where the propName I pass as a second argument here or as a

third argument

actually, where this propName or this value of the propName is actually equal to my filtered string.

Now with this, pipe is finished. You have to make sure that it has been added to app module, the CLI did this

automatically here for me,

if you created it manually, make sure that you add filter pipe to declarations and add your import at

the top and then in the app component,

we apply it here in the ngFor loop.

And this might sound strange because before we only used it in string interpolation

but keep in mind that I said at the beginning of this module that pipes transform your output and an

ngFor loop is simply part of your output.

Therefore of course you can add a pipe here too, to my servers and then I simply say filter, of course

we need to pass two parameters here.

The first parameter is the filteredStatus, this property which holds my string for which I want to filter

and the second argument is my propName,

so this will be a string and the string be status because I want to filter on the status property.

Now if we save this and reload the app, you see no servers are displayed by default because no servers

match this criteria.

If I type stable here, you'll see we see the stable server but that doesn't look correct because we should

have more than one stable server.

If we have a look at our app component, we get three stable servers,

so we only viewed the first one and the reason for this is simply that right now, here I am returning

inside of this for loop,

so this is a little logical mistake here,

we should of course return outside of it and also create this array outside of it, like this.

So with this change in place, now we should see that once we add stable, we see all stable servers and

once we add offline, we see the offline server. So our filter pipe is now working as expected.

Now if we wanted to see all servers, we need to adjust this code that in case our filter string is empty,

so we could add this here as an or condition at the top,

if filterString equals an empty string, that then we see all servers and now we are able to filter

for whichever servers we want to see.

This works great but there is one issue we will dive into in the next video.

***

### Pure and Async Pipes

#### Pure

In the last video, we created this filter, pipe here, which allows us to filter our servers for their state

and it seems to work great.

We do have a certain issue with it though, if we allow the user to add a new server and I will quickly

add this functionality by going to my template and by adding a line break and then a button with the

classes btn and btn-primary where I say add server which will execute new method, onAddServer like

this and then in the app component, I will quickly add this method, onAddServer and here, I will simply take

my servers, push a new server on it

and of course this will just be a generic server here which will have the instance type of let's say

a small, a name of new server,

let's keep it super simple here,

a status of stable and started could be new date

and then the same date as all the other servers here, this is not the recording date

as a side note, just like or the way you want it.

So with this, we are able to add a new server

and if I now click onAddServer, you'll see it's getting added here. If I filter for stable though and I

hit this button, you don't see it getting added here but it is there, you can see if I remove the filter

altogether.

So I added a couple of servers and now we can filter for them again but they weren't added whilst we had

this list filtered

and this is actually not a bug. I'll quickly reload this and filter for stable again so that

you can see this, if I hit enter here,

as mentioned it's not getting added but it's there, you can see as soon as we clear our filter.

Now the reason for this behavior is that Angular is, thankfully I should say, not rerunning our pipe on

the data

whenever this data changes.

So as soon as we change what we enter here and even if we would only add a blank space and then remove

it, we would update our pipe again as you can see.

So adding the input or changing the input of the pipe will trigger a recalculation, really will

trigger the pipe being applied to the data again but changing the data won't trigger this

and this is a good behavior because otherwise, Angular would have to run this pipe or rerun the pipe whenever

any data on the page changes.

This would be really bad because that would cost a lot of performance

and this is also the reason why no built-in filter pipe exists because filtering you would say is a

pretty common task

but the Angular team decided against adding such a pipe because you typically have a high performance

cost

if you want to enforce it being updated even if you are in filter mode.

So by default, it doesn't work here but we can force it to work

but again, be aware that the following change will make sure that whenever we change data on the page,

our pipe is recalculated you could say.

So this might lead to performance issues,

so you should know what you're doing which is why I'm really emphasizing this.

You can force this pipe to be updated whenever the data changes by adding a second property to the pipe

decorator,

it's called pure and you can set it to false. By default,

this is true and doesn't need to be added.

Now if you do this and the app reloads, let's filter for stable servers and add new servers

and now you see they get added here too.

The reason simply is that the pipe now gets recalculated whenever data changes

and as mentioned before, this can lead to performance issues but might be what you're interested in.

So it is fine to use it,

this is what is pure property is therefore, you can set it to false which basically means this is not,

you could say purely focusing on whether the pipe arguments changed but now it will also be recalculated whenever

anything changes on the page

and again this might be a bad behavior, I'm just emphasizing this because it's so important to understand

but if you know what you're doing, if you do need this behavior,

definitely go ahead,

set pure to false and you are good to go.

And with that, we now get a working filter pipe

with this little downside of potentially hitting performance issues

if we have a very long list here.

#### Async

In this module,

we learned a lot about pipes, what they are, how to use them, how to parameterise them, how to change and

how to create our own pipes and how to maybe create an impure pipe forcing update on each data change.

Now there is one built-in pipe I want to have a closer look at which does something different than all

the other pipes,

it helps us with handling asynchronous data and to demonstrate how this works,

let's say we have another property right here at the top which says appStatus or which holds our

appStatus which could also be offline, critical, whatever

but here this will not be a string like offline,

instead this should get loaded after let's say two seconds and to simulate this, I will set this equal

to a promise and you can imagine this data being returned from a HTTP call, from a server, something like

this.

So in this promise, I will initialize this promise with a callback method passed to the constructor

where this method itself takes two arguments, resolve and reject, the two functions we can execute inside

of this promise to resolve or reject the promise and in the promise in this callback function,

I will then set up a timeout,

let's say it triggers after 2 seconds, so after 2000 milliseconds and then this method here will get

executed, this method I passed to the set timeout method.

Now here in this function, I want to simply set my appStatus,

so I want to resolve to let's say stable, whatever the status should be.

So what this will do is it will set appStatus to stable but only after 2 seconds.

So if we try to output this appStatus here, let's add a line break or another line break to add a

blank line in between and then a heading where I say appStatus and then I try to output appStatus with

string interpolation, if we do this, you'll see object object

and this is correct because it is object,

it's a promise and a promise is an object

but after two seconds, we know that this is no longer an object,

it now is a string but Angular doesn't know because it doesn't watch our object.

It doesn't

see if this object actually transforms to something else

or if this returns us a value, it just knows it's a promise,

I'm done and it's good that it behaves like this, saves us performance.

We should be explicit about how our app behaves but thankfully, there is a nice little pipe we can use here

to make the transformation of this data easier.

We know that it will be a string after two seconds

and we want to output the string or it will resolve a string after two seconds, I should say

and we want to output the string.So we can add the pipe symbol and then async,

this is a built-in pipe and by adding it, well watch for yourself,

you see I will reload

the app. There's nothing there at the beginning but after two seconds, you see stable and this is what async

does,

it recognizes that this is a promise and as a side note, it would also work with observables,

there it would subscribe automatically and after two seconds, it will simply recognize that something

changed, that the promise resolved or in the case of an observable, that data was sent through the subscription

and it will print this data to the screen

and this is the pipe with which I want to conclude this section about pipes.

Now you should feel really comfortable about using them, building your own pipes and as you see here, working

with async data with pipes. Now we will see this async pipes being used in the HTTP section later

but for now, let's move on to some exercises regarding pipes.