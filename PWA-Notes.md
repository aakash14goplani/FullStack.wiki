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



[TOP](#topics-covered)