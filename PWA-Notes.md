## Topics Covered

* [Need for Progressive Web Applications](#need-for-progressive-web-applications)
* [Understanding App Manifest](#understanding-app-manifest)
* [Service Workers](#service-workers)

---

### Need for Progressive Web Applications

The web is an incredible platform. Its mix of ubiquity across devices and operating systems, its user-centered security model, and the fact that neither its specification nor its implementation is controlled by a single company makes the web a unique platform to develop software on. Combined with its inherent linkability, it's possible to search it and share what you've found with anyone, anywhere. Whenever you go to a website, it's up-to-date, and your experience with that site can be as ephemeral or as permanent as you'd like. Web applications can reach anyone, anywhere, on any device with a single codebase.

Platform-specific applications, are known for being incredibly rich and reliable. They're ever-present, on home screens, docks, and taskbars. They work regardless of network connection. They launch in their own standalone experience. They can read and write files from the local file system, access hardware connected via USB, serial or bluetooth, and even interact with data stored on your device, like contacts and calendar events. In these applications, you can do things like take pictures, see playing songs listed on the home screen, or control song playback while in another app. Platform-specific applications feel like part of the device they run on.

![graph](https://web-dev.imgix.net/image/tcFciHGuF3MxnTr1y5ue01OGLBn2/1DKtUFjXLJbiiruKA9P1.svg)

A graph illustrating the relative capabilities and reach of platform-specific apps, with high capabilities, web apps, with high reach, and progressive web apps, which have both high capabilities and high reach.
Capabilities vs. reach of platform-specific apps, web app, and progressive web apps.
If you think about platform-specific apps and web apps in terms of capabilities and reach, platform-specific apps represent the best of capabilities whereas web apps represent the best of reach. So where do Progressive Web Apps fit in?

Progressive Web Apps (PWA) are built and enhanced with modern APIs to deliver enhanced capabilities, reliability, and installability while reaching anyone, anywhere, on any device with a single codebase.

[Reference](https://web.dev/what-are-pwas/)

[TOP](#topics-covered)

---

### Understanding App Manifest

#### Topics Covered

* [App Manifest](#app-manifest)
* [Adding Manifest file to project](#adding-manifest-file-to-project)
* [Manifest file properties](#manifest-file-properties)
* [Testing on Android Studio](#testing-on-android-studio)
* [Working with Safari Devices](#working-with-safari-devices)
* [Web App Install Banner](#web-app-install-banner)

#### App Manifest

* App Manifest is one single file we add to our web application and which we specify on our web pages to be loaded via the browser which makes our web app installable, which means we can add it to the home screen of our mobile device and there, it will feel and look like a native app, so we can open it like we open any native app.

* And why would we want to do that? Well if users just visit our web page like traditional approach i.e. by typing page URL, they might enjoy it but they constantly have to type the URL or manage the bookmark.

* Now with a home screen icon which we can get via the app manifest, we increase user interaction with our application. Because if you think about your own behavior, how do you use your smartphone? - You probably visit the same apps a lot and you typically visit them by simply tapping on these icons on 
the home screen. Hence if we get on the home screen with our application, if we could get our web app on that home screen, we would probably drive user engagement and that can only be good for us.

[TOP](#topics-covered)

#### Adding Manifest file to project

* Manifest file should be a json file i.e. *manifest.json* and should be added to the same folder where *index.html* resides.

* NOTE: You should add your web app manifest to every index HTML page you have in your application. So if you have a single page application, you only need to add it to one file but if you have a multi-page application, you need to add that file to every view, every page you send back from your server. 
 Why do you need to do that? Because you want to ensure that the browser is able to load that manifest with your additional configuration, no matter which URL you visit.

[TOP](#topics-covered)

#### Manifest file properties

[Blog](https://web.dev/add-manifest/)
![Manifest file properties](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/PWA/manifest_file_properties.png)

[TOP](#topics-covered)

#### Testing on Android Studio

Install Android Studio to get easy access to the Android Virtual Device (AVD) Manager though. You can access that Manager under "Tools" => "Device Manager" => "Select Device". (If it's your first time, you'd have to  create a device before using that) 

[TOP](#topics-covered)

#### Working with Safari Devices

Need to add additional meta tags so that safari based devices are able to recognize configurations for our PWA. Some of those are:
```html
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black">
  <meta name="apple-mobile-web-app-title" content="PWAGram">
  <link rel="apple-touch-icon" href="/src/images/icons/apple-icon-57x57.png" sizes="57x57">
  <link rel="apple-touch-icon" href="/src/images/icons/apple-icon-60x60.png" sizes="60x60">
  <link rel="apple-touch-icon" href="/src/images/icons/apple-icon-72x72.png" sizes="72x72">
  <link rel="apple-touch-icon" href="/src/images/icons/apple-icon-76x76.png" sizes="76x76">
  <link rel="apple-touch-icon" href="/src/images/icons/apple-icon-114x114.png" sizes="114x114">
  <link rel="apple-touch-icon" href="/src/images/icons/apple-icon-120x120.png" sizes="120x120">
  <link rel="apple-touch-icon" href="/src/images/icons/apple-icon-144x144.png" sizes="144x144">
  <link rel="apple-touch-icon" href="/src/images/icons/apple-icon-152x152.png" sizes="152x152">
  <link rel="apple-touch-icon" href="/src/images/icons/apple-icon-180x180.png" sizes="180x180">
```

[Blog for more information](https://medium.com/appscope/designing-native-like-progressive-web-apps-for-ios-1b3cdda1d0e8)

[TOP](#topics-covered)

#### Web App Install Banner

[Web App Install Banner](https://developers.google.com/web/fundamentals/engage-and-retain/app-install-banners/)

[TOP](#topics-covered)

---

### Service Workers

#### Topics Covered

* [Introduction to Service Workers](#introduction-to-service-workers)
* [Events that Service Workers responds to](#events-that-service-workers-responds-to)
* [Service Worker Lifecycle](#service-worker-lifecycle)
* [Non Lifecycle Events](#non-lifecycle-events)

---

#### Introduction to Service Workers

Service workers do a lot of work behind the scenes, they allow us to make our application offline ready so that it works even if we have no internet connection and they allow us to use a lot of other next generation web application features, like push notifications or background synchronization.

To dive deep into service workers let us first start with normal Javascript, Javascript runs on a single thread. That means that if you visit a web application and that returns you a HTML page which then execute some Javascript, the Javascript code loaded by this page runs on one thread. Even if you have multiple Javascript files loaded by one and the same page, they still share one thread on which they execute their code.

Now do service workers fit into this picture? - Service workers are also Javascript files, Javascript code, however they have access to a different set of features, they also run on a **separate single thread** i.e. they don't share the same thread as the normal Javascript code loaded by our HTML pages. Having their own thread is what decouples them for main HTML page and hence it is then able to perform tasks like push notifications, background synchronization etc.

Whilst we do register a service worker through code initially, once we have registered it, for example that could be the domain of your page. So the service worker is then not attached to a single page but available to all the pages of your web application. So if you have multiple HTML files served from different URLs and the service worker is attached to your root page, to your domain therefore, then it is applicable to all these HTML pages and not attached to a single page like your normal Javascript is.

Service workers also live on even after you closed all the pages in the browser, it's a **background process**. You use Javascript in there but they work totally different than the normal Javascript code, they can't attract with the DOM, they are not attached to a page, they are attached to a certain scope.

What can you do in service workers then? - Well since they run in the background, they're really good at one thing, reacting to events. They can listen to incoming events either emitted by your Javascript code or by another server like web push notifications.

![Service Workers](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/PWA/service_worker_intro.png)

[TOP](#topics-covered)

#### Events that Service Workers responds to

1. **Fetch**
   - It is one of the most important event. It is triggered whenever the browser or page-related Javascript initiates a fetch which is a HTTP request. Example: you have an image tag in your HTML code and it point to some image resource on internet and when the browser tries to get that image to display it, it actually sends such a fetch request.
   - You can react to that fetch request in the service worker and you can basically think of **the service worker serving as a network proxy**. Every HTTP request sent via fetch i.e. every request sent by the browser due to HTML loading some assets goes through the service worker. Hence whenever you load a CSS or JavaScript file because you import it in your HTML file, that triggers fetch.
   - Whenever you use the fetch API in your own Javascript code, you also trigger such a fetch request. Important, you don't trigger a fetch request if you use a normal traditional Ajax request (or any package like axios which builds up on that) in Javascript, so the XML HTTP request o, that won't trigger the fetch event.

2. **Push Notifications**
   - These are sent from another server, basically every browser window like Google for Chrome and Mozilla for Firefox has its own push web push server.
   - You can send push notifications to the service from your own server and then these vendor service of the browser vendors will send this push notification to your client application and in the service worker, you can listen for such a push event. Why do you do this in the service worker and not in the normal Javascript page? Because service workers live in the background and they even live once all your pagers were closed, so push notifications obviously are all about getting you as a user back into the application after you closed it. If you are still in the application, yes you maybe still want to push notify the user but it's far more valuable if your phone is in your pocket, make your phone ring, give you a push notification. With service workers, you can get this behavior you know from native applications into your browser web applications and service workers are the key because they can react to that push notification.

3. **Notification Interaction**
   - Now once you've got that push notification, you often want to show an alert, a notification to the user in your application or on the phone. For example he taps on that notification, you can also listen to that interaction in the service worker to do something with it like show an example page, load something from the cache, etc, you can react to the user interaction with notifications in the service worker.
   - Why do you do that in the service worker and not in the normal Javascript code? Because again, that might not be loaded, there might not be a tab open with your web application, the service worker always runs though, so it's the best place to handle notification interaction.

4. **Background Sync**
   - Another very useful event is background synchronisation. Imagine a case where you don't have that good of an internet connection and you send a post. Now if the internet connection is bad, that will fail. In such situation with the help of background synchronisation, you store a certain action 
if it can't be executed right now and you execute it once Internet connection was re-established.
   - The background synchronization will issue a certain event or emit a certain event to which you can listen in the service worker. Why in the service worker? For the same reason as before, maybe you already closed the application. Well the good thing is the service worker is still alive and therefore if internet connection is established again, you can react to it in the service worker and execute that action you stored and you couldn't execute earlier, so it allows you basically to do something once the internet connection is re-established, very useful too.

5. **Service Worker Lifecycle**
   - There are certain events which are related to the service worker lifecycle, you can hook into these lifecycle phases and execute some code.

[TOP](#topics-covered)

#### Service Worker Lifecycle

Let's understand how a service worker is registered. This is my project structure
```
Project
   - public
      - src
         - css
         - images
         - js
            - app.js
         - index.html
         - manifest.json
         - service-worker.js
         - favicon.ico
```

We have an *index.html* file which loads an *app.js* file. In the *app.js* file, we can execute some code to register a service worker which lives in its own Javascript file. This is some code which tells the browser, hey the content of the *service-worker.js* file is Javascript but don't execute it right now as you do with all the other Javascript files, instead please take it and register it as a background process, as a service worker.
```js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/service-worker.js').then(() => {
    console.log('service worker registered');
  });
}
```
During that registration, two lifecycle phases are reached-
1. the browser installs the service worker. During that it emits an **install** event which we can hook into to execute some code inside of the service worker whilst it is getting installed. 
2. There is another event which is executed as soon as installation finishes, once the service worker is **activated**.
```js
this.addEventListener('install', (e) => {
  console.log('Service Worker: Installed', e);
});

this.addEventListener('activate', (e) => {
  console.log('Service Worker: Activated', e);
});
```

Now it's not necessarily activated right after the installation finishes, it's activated as soon as it can be activated which depends on the question whether there is an old version of the service worker running or not. **Service workers will only get active if there is no old service worker instance running**, so you might need to close existing tabs and re-open them to install a new version of the service worker.

This is required because the service worker is not attached to a single page but to an overall domain or scope i.e. it lives on even if you close the tab, so you have to make sure that at least no tab is open to be able to replace it because then browser you use basically knows OK it's now safe to switch it because no page is actively communicating with the service worker at least. So then once the browser decides that it can be activated, the activate event will be fired.

Scope of service worker means that you can decide which parts of your application are controlled by a service worker, put in other words, which pages of your application can work with the service worker. So for example if we want to listen to fetch events, well if a page is outside of the scope of the service worker, the fetch listener in the service worker won't trigger up on fetched requests of the pages outside of the service worker scope.

Now one important note about the install event or about how the browser installs a service worker - you might wonder whether it always installs it whenever our application basically executes, so if we refresh the page, does it then install our service worker again? The answer is it depends. It always executes this registration code but it doesn't necessarily install the service worker. It will only do that if your service worker file change by one byte or more, if it's the same file, if it is unchanged, then it will not install it.

So point to remember - **the browser will only install a service worker if it is an updated version or if it's for the first time ever that you have one, 
not on every page refresh.**

Once we have an activated service worker, it enters idle mode which means it's basically just sitting there because it's a background process handling events and if no events are coming in, it's doing nothing.

After a time of idling around, it will terminate, this does not mean that it is uninstalled or unregistered, it just means it's kind of sleeping. You can wake it up though or actually it will wake up automatically as soon as events are coming in.

![lifecycle](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/PWA/service_worker_lifecycle.png)

If we run the contents of service worker file now
```js
this.addEventListener('install', (e) => {
  console.log('Service Worker: Installed', e);
});

this.addEventListener('activate', (e) => {
  console.log('Service Worker: Activated', e);
});
```
The code will react to the install and activate event and once we did so and reloaded the page, we see 'service worker registered' (from *app.js*) and 'Service Worker: Installed' (from service-worker.js*) message in the console and we can see installing service worker.

The 'Service Worker: Activated' log is missing - shouldn't this execute once registration is done? Well actually since we have two separate threads here, *app.js*, your normal Javascript code in the service worker, Chrome can't guarantee the order here but in theory this executes after you installed the service worker, however you can't rely on this.

Now it's important to understand if you have a tab open or if you have a window open with your page, then new service workers will get installed but not activated. The reason for this is that the page is maybe still communicating with the old service worker and activating a new one which might introduce breaking changes might break the running page. Therefore the way to activate a new version is to close the existing tab and reopen it so that you have
all tabs closed, if you have multiple ones open, close all the tabs. Re-open it and now you see the new version is activated and running and in the console, you now see installing and then activating messages.

This is crucial to understand, **if you change code in your service worker, you need to close all the existing tabs and open a new one to load the newest version.** Now when using the developer tools, there are shortcuts, you can check
(1) *update and reload* - and then reload will have hard overwrite existing service workers, so you don't need to close that page.
(2) click *unregistered and reload* to fetch a new version

[TOP](#topics-covered)

#### Non Lifecycle Events



[TOP](#topics-covered)