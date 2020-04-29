**Topics Covered**

* [Introduction](#introduction)
* [Adding Service Workers](#adding-service-workers)
* [Caching Assets for Offline Use](#caching-assets-for-offline-use)
* [Caching Dynamic Assets and URLs](#caching-dynamic-assets-and-urls)

### Introduction

- JavaScript code runs in a single thread. All the pages in our web application utilizes that single thread.

- JavaScript offers us to run an additional thread called **Service Worker**. Important part is that this thread is kind of decoupled from your HTML pages. This can also continue running in the background and perform advanced things like receive push notifications etc.

![service workers](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Angular/service_workers.png)

- Service Worker can listen to outgoing network request and it can cache some objects in browsers cache storage and return these cached responses back to your page so that it also works if you've got no internet connection.

***

### Adding Service Workers

- Run `ng add @angular/pwa` to add PWA library and this will actually configure your existing project to use the angular service worker package and start with a pre-configured service worker.

- This package adds couple of new configuration files and also modifies existing HTML and Typescript code to refer these new files 

- Service Worker can only kick start when you're building for production. When you run command `ng build --prod` in the generated `dist` folder you can see multiple files and icons added by this package so that you Angular app can work in offline mode as well.

- Once your app is build for production you need a server to host that, we will use `http-server`.
   - in cmd cd to dist folder
   - npx http-server -p 4201

- In Google Chrome > Applications Tab > Service Worker > check `offline` mode - this simulates offline mode. Now you can see you got a blank white page, although no content is shown but you don't see regular "No Internet Connection" page. This proves your service worker is configured correctly and is up and running. 

***

### Caching Assets for Offline Use

Now this fall is actually not that long.

It's adjacent fall Jason format and first of all we have the index page.

This indicates what is the root page of our app we want to cash and load and that of course is the next

H.

Tim follow.

Sitting directly in the root server folder we're serving from.

And then we get a so-called asset group or actually asset groups.

It's an array and in there we got to s of groups these objects which we have in there now that groups

are configurations that define which static assets should be cached and how they should be cached dynamic

assets for example would be the data from the API.

So data we're fetching which might change on that API.

So it's not static it changes frequently.

Our team El-Fadl our JavaScript code will also change with every build but offer to build it static.

It's not changing in some database or anything like that.

So that's what an asset group is.

We can give such a group a name whichever name you like and you can then define how should these assets

be loaded prefetch means that when your page loads angular will go ahead or the service worker will

go ahead and already prefetch all the assets which are specified in this as group which means it puts

it into cash.

Even if you haven't needed them yet the alternative to prefetch is lazy.

You can use debt to and dad would only load them once you needed them at least once.

The advantage of lazy is of course that you don't occupy all the bandwidth right at the beginning.

The downside is that if you need it for the first time it will not be there.

So if the user loses the internet connection before the asset let's say to see is as Fall is required

the first time it will not work because it will not be cashed with prefetch it will be cash even before

you need it there also is update mode.

I guess you can see it down there.

Now this is important for the case that you're pushing a new version of your angular app and data for

all of your service worker to your server and the user is already browsing on that server and it will

get informed about the new service worker and now the service worker can already prefetch the updated

assets or load them easily when they are required.

Now the assets which should be loaded are the resource S10 resources has one key property the files

and there you have an array pointing to the files you want to cache.

You can point at something like the H mail fault and this is always seen relative from the dist folder.

So from the folder you will have in the end want to deploy this.

But you can also set up patterns like every C S S file or every JavaScript file in the root folder.

Or you could say every C is as file in any subfolder.

This is what this pattern would say.

So you can also set up galop patterns like this or directly point at the file you want to use without

the hash because you can't know the hash in advance.

Angular will generate that automatically will take the unharassed filenames here and then automatically

generate a service worker which will take the hashes into account.

Now here we get a second group for.

Well basically all images we got on it differs from the first one in regarding the fact that it's only

pre-loading dad if we need them if we wisit to them or use them at least once and this is leading to

the behavior we have right now.

Now we got one Alber aesthetic set which is not included here.

And that is our external Funt.

It's not changing or at least not regularly so we can treat it as static but it's not included here

because it's not one of our files.

But we can take it from the index edge HTML file by just copying that entire link which will be requested

eventually and then we can go back to the NGO w conflict file and there we tell angular that we also

want to cache this.

Now we don't edit two files because this is for local faults.

There is an additional resource type in the fine and that is you are.

Else it's also an array of strings.

But here we put you or else like this one which are reaching out to service to then fetch resources

from there.

With that added Let's save that file.

Quit your server down there and let's go back into our root project folder and let's create a number

build with Engy build crotched like this.

And once this is done and we revisit the dist folder and serve that again we should see that the fund

is also loaded in an offline mode so we go into the dist folder into angler P.W. a rerun that H to the

PS server command and lets reload that page.

And with it reload it and you might also close it and open a new tab to ensure that the new service

record gets really loaded.

And it's not still using an old one with that load.

You can take that off line box here again or since I always need it to do that.

Simply turn the Wi-Fi off.

Go to the network tab to see all requests and reload the page.

And now you should see that the fun here all is not marked as read but is actually loading the font

as it should.

So this is now also working it's not all of fetching this and we're still for now again able to use

it in offline mode.

That font.

Now what about the API.

***

### Caching Dynamic Assets and URLs

Regarding the AP I'll we can all prefetch does for that.

We add a new configuration item and that would be data groups remember we got esate groups here for

the static files essentially data groups as for dynamic data.

So typically data you request from an API data that might change frequently.

How is that data group configured.

It is an array.

Because it's data groups here but one data group is then again an object just as an a group you don't

define a name of your choice like posts but that name is totally up to you.

And then you've defined you or else you want to handle with this group.

And in my case that ISDE you are l I can see in my app component which is where I make this HTP request

does you are able to chase some placeholder.

This is what I'll take and this is what I'll put into or else array as a string.

You could now Ole's at a word in your if you got an API which might have different versions and that

were changed.

Then you could lock the word in here to for example cached different data pieces side by side for different

API work.

Here I will not use that word.

And instead what you can add here is a cash conflict.

There's a number object where you can now in detail configure how this data should be cached.

And for that you can for example set a max size.

Does this number and this defines how many entries do you want to cash in.

That's important.

This does NOT mean how many posts for example this means how many responses now for this single you

are l.

We will only cash one response at a time.

But if you had a more generic you are l with a star let's say four different endpoints then you might

want to make sure that only for 10 outgoing requests the answer was cashed to not pollute your cash

and grow it infinitely because your space is actually limited and managed by the browser so you don't

want to cache everything.

So here we could say cash five responses again for this example it doesn't matter.

We can then also add max age to the fine.

How old should the data in the cache be.

Before we get rid of it and definitely fetch new data because you might want to fetch from cache first

to deliver something onto the screen as quick as possible and then maybe reach out to more up to date

data behind the scenes.

But for dead you of course need to know is the data in the cache still valid or should it always fetch

new data.

Does is defined as a string which you write like this.

You could say one day or 12 hours or 50 minutes.

This is essentially the format you have.

Details can be found in the official docs and you find a link to that attached to this video too.

So your old go with let's say six hours and then you can also add a timeout.

The timeout is to find the same way.

And there you could say if I'm waiting for a response for let's say 10 seconds already then I want to

fall back to the cash and not wait longer.

But I don't want to use to cash immediately.

I want to wait for these 10 seconds at least so I could say 10 seconds here.

Last but not least and that's important because it works together with the above values strategy.

They're can have two types of spreadsheet freshness which means always try to reach out to the back

and first and only use the cash if you're off line or performance performance tries to get something

onto the screen as quick as possible and it will take max age into account to know whether it should

absolutely reach out to the back end or just use the cash value on the arahant freshness will take time

out into account.

You know how long to wait for a response before it uses to cash.

So I will go with freshness here and I will save this and now you know it again.

Let's go back and let's build this again with dash dash brought on what we should see as to now that

we built this that if we then go back to the built project and service that does actually then works

in offline mode.

So let's bring up that HTP server.

Reload this page.

And as I mentioned before.

Feel free to close it because a news service worker to be registers should also be able to be loaded

with out you closing that tap and opening a new one angler can handle that but by default does this

require a default for a news service worker to go active or to turn active and do its job.

You need to reload the page also because Engler does not use the new updated code.

You might ship onto the server and loaded into your already running app because that might break your

already running app so close to tab open a new one.

Now when you tap reload at least once so that the API responses can be cached the first reload loads

the service worker.

The second one loads the API responses then turn off the Wi-Fi and load again.

And what you should see is that you still got your posts here.

Now one thing you can notice is that the phones are missing because that's just something you have to

know about Google fonts the way it's loaded.

It takes to you or else does it to you or elsewhere it goes to and tries to fetch the phone then the

hour you are alway put in there is to one which just holds the road rules for the font.

And then that extra you are l.

So let's add that muli gathered information you're now replaced is at the end here with Star start to

load any funds from your L close th server and built this one more time as you saw it before with and

you built dash dash Prod. and we could already see that the API data was loaded at least so that this

was present.

Now if this built one more time let's again go back to our disk folder and let's surf this one more

time but then open and you tap for it to become active reload this one more time to store to make sure

that the responses are really stored.

I should say And now let's go offline again and reload the Zap and you see the fonts are there too and

then the Network tab we see everything is fetched.

The posts fail but that's the problem because we take that from the cache which works you can see it

here.

And the response there is this and this is how we can use to service worker angular service worker package

which you can easily add with the Engy add at angular P.W. a package which includes that service broker

package which also gives you that many fast adjacent file and which overall is something you have to

learn but then gives you the powerful tool of making your web app off line available.

Now check the official box that you find attached to the video of course and I hope that this was helpful.

***

Problems => Error: Expected to find an ngsw-config.json configuration file in the D:\Angular\AngularMultiProjects\projects\service-workers-pwa folder. Either provide one or disable Service Worker in your angular.json configuration file.

To be resolved from angular.json file
1. Change to `"ngswConfigPath": "./ngsw-config.json"`
2. Always run build command within project directory e.g. `D:\Angular\AngularMultiProjects\projects\service-workers-pwa>ng build service-workers-pwa --prod`