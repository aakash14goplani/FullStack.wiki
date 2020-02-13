### Topics Covered

* [Sharing Data with Users](#sharing-data-with-users)
* [Templating Engine](#templating-engine)
   * [Types and Installation](#types-and-installation)
   * [Working with PUG](#working-with-pug)

***

### Sharing Data with Users

* Our current structure that logs incoming requests:
   ```js
   /* admin.js */
   router.use(bodyParser.urlencoded({extended: false}));

   router.post('/product', (req, res, next) => {
     console.log('Product Added: ', req.body.title);
     res.redirect('/');
   });

   module.exports = router;
   ``` 

* Instead of logging data, we can store that in array and access it in other files
   ```js
   /* admin.js */
   const products = [];
   ...
   router.use(bodyParser.urlencoded({extended: false}));

   router.post('/product', (req, res, next) => {
     console.log('Product Added: ', req.body.title);
     products.push( { title : req.body.title} );
     res.redirect('/');
   });

   exports.route = router;
   exports.product = products;
   ``` 
   * Here we add an array where we store incoming data as an object
   * Initially we used to export just our routes, now we also need to export our data too so that it can be accessible to other files as well. For this we use alternate export syntax that enables to export multiple stuff from file.

* In the target file where we want to access this data, we can simply import the array and start using data:
   ```js
   /* in shop.js file */
   const adminData = require('./admin');
   router.get('/', (req, res, next) => {
      console.log('Data in shop.js: ', adminData.product);
      res.sendFile(path.join(rootDirectory, 'views', 'shop.html'));
   });
   ```

* This is one way of sharing data but this has one disadvantage.
   * If I reload the page, data still persists.
   * If I open a new tab in the same browser, data still persists.
   * If I open a different browser (say Mozilla and my initial browser was chrome), data still persists.

* The data here is actually inherent to our node server as it is running and therefore, it's shared across all users. Sometimes this is what you may want but for most of times you want to fetch data for a specific request and if that happens to be the same data you show for all users that send this request, this is fine but sharing this data across requests, across users is typically something you don't want to do because if you now edit this with user A, user B will see the updated version even though you might not want to show that.

***

### Templating Engine

* For putting dynamic content into our html pages, we would use templating engines. Templating engines work like this:
   * We got a html template that holds our HTML markup, related images, css and js files
   * A node express content in your app, like a dummy array or any content/data
   * A templating engine which understands a certain syntax for which it scans your html template and where it then replaces placeholders or certain snippets depending on the engine you're using with real html content on the fly.

![templating engine](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Node/templating_engine.png)

***

### Types and Installation

* Three most used types and syntax
   ![templating engine](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Node/templating_engine_2.png)

* Installation (all 3 in one go...):
   ```
   npm install --save ejs pug express-handlebars
   ```

***

### Working with PUG

* 

***

###