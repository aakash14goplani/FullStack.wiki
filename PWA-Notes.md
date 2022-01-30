## Topics Covered

* [Understanding App Manifest](#understanding-app-manifest)

---

### Understanding App Manifest

#### Topics Covered

* [App Manifest](#app-manifest)
* [Adding Manifest file to project](#adding-manifest-file-to-project)
* [Manifest file properties](#manifest-file-properties)
* [](#)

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

![Manifest file properties](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/PWA/manifest_file_properties.png)

[TOP](#topics-covered)

####



[TOP](#topics-covered)

---