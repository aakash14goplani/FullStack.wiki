**Topics Covered**

* [Connecting with MySqL Database](#connecting-with-mysql-database)
* [Fetching Data](#fetching-data)
* [Inserting Data](#inserting-data)

***

### Connecting with MySqL Database

* Install MySQL dependency:
   ```js
   npm install --save mysql2
   ```

* Now we have two options to connect to database:
   1. create a connection
   2. create a pool of connections

* Once we set up one connection and run queries, we should always close the connection once we're done with a query and the downside is that we need to re-execute the code to create the connection for every new query and there will be a lot of queries because we fetch data, we write data, we delete data, creating new connections all the time quickly becomes very inefficient both in our code and also regarding the connection to the database which is established and the performance this may cost.

* A better way is to create a connection pool by using `createPool()` method and passing below meta-data
   ```js
   const mysql = require('mysql2');
   const pool = mysql.createPool({
      host: 'localhost',
      user: 'root',
      database: 'node_complete',
      password: 'test123'
   });
   ```

* Finally we export our pool which can then be imported in our app.js file
   ```js
   module.exports = pool.promise();

   /* app.js file */
   const db = require('./util/sql_database');
   ```

***

### Fetching Data

1. In model, execute database statement and return promise
   ```js
   const db = require('./util/sql_database'); 
   ...
   static fetchAllSequelly() {
      return db.execute('SELECT * FROM products');
   }
   ```

2. In controller, execute promise and render View
   ```js
   exports.getProducts = (req, res, next) => {
      Product.fetchAllSequelly()
      .then(([row, fieldData]) => {
         res.render('shop/product-list', { 
            prods: row, 
            title: 'All Products', 
            path: '/products'
         });
      })
      .catch(error => {
         console.log('Error in Shop controller while fetchung all data sequelly');
      });
   };
   ```

* Note data returned from promise is an array of length 2. Data at index `0` is actual result that we want i.e. product info and data at index `1` is meta-data of table + database. So we use ES6 destructuring syntax to fetch data and use data at index `0`.

***

### Inserting Data

* 