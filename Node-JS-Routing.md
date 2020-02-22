**Topics covered**

* [Adding unique id to path](#adding-unique-id-to-path)
* [Extracting data from unique id](#extracting-data-from-unique-id)
* []()

***

### Adding unique id to path

* In your Model class, you should have a property named `id`. This means every time to create an object you will always have this `id` property.

* In the view, you can access this property as:
   ```js
   <% for (let product of prods) { %>
      ...
      <a href="/products/<%=product.id %>" class="btn">Details</a>
      ...
   <% } %>
   ```

***

### Extracting data from unique id

* First step is to register the route to handle such request.
   ```js
   router.get('/products/:productId', <controller_method_reference>);
   ```
   - We can specify dynamic routes parameters by adding colon `:` e.g. `/products/4`

   - Be very careful with placement of routes. Placement matters a lot. Lets say you have 3 routes starting with `/product`
      ```js
      router.get('/products', <controller_method_reference>);
      router.get('/products/:productId', <controller_method_reference>);
      router.get('/products/delete', <controller_method_reference>);
      ```   
   + Here, `/products/delete` will not be reachable   
   + Whenever we get request for `/delete`, our previous route `/products/:productId` will consider `delete` as dynamic parameter and it will get executed instead of `/delete`   
   + So you should place dynamic routes with same pattern in the end, as your request gets parsed from top-to-bottom. So correct placement will be:
      ```js
      router.get('/products', <controller_method_reference>);
      router.get('/products/delete', <controller_method_reference>);
      router.get('/products/:productId', <controller_method_reference>);
      ```
* Second step is to register corresponding controller middleware:
   ```js
   exports.getProduct = (req, res, next) => {
      const productId = req.params.productId;
      console.log('productId: ', productId);
      res.redirect('/');
   };
   ```   
   * You can access dynamic parameters from `req` object. `req` object has property `params` that holds all data.
   * Name `productId` is the name you set in step 1.
   * Alternatively, you can write a function in Model to return a specific product matching given id: 
      ```js
      static findProductById(id, cb) {
         getProductsFromFile(products => {
            const product = products.find(p => p.id === id);
            if (product) {
                cb(product);
            } else {
                cb([]);
            }
         });
      }
      ```
   * Then in controller, we can call that method:
   ```js
   exports.getProduct = (req, res, next) => {
      const productId = req.params.productId;
      Product.findProductById(productId, product => {
        console.log('productId: ', product);
      });
      res.redirect('/');
   };
   ```


* Last step is to assign this controller to router:
   ```js
   router.get('/products/:productId', controller.getProduct);
   ```