**Topics Covered**
* [What is MVC](#what-is-mvc)
* [Flow of Request](#flow-of-request)
* [Reading a file](#reading-a-file)
* [Writing in a file](#writing-in-a-file)

***

### What is MVC

![MVC pattern in Node](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Node/mvc_node.png)

* [Article](https://developer.mozilla.org/en-US/docs/Glossary/MVC)

***

### Flow of Request

* Route -> Controller <- Model | Controller -> View

* You create a route that handles certain request
   ```js
   router.get('/', (req, res, next) => {...});
   ```

* You create a model that holds your data object that is to be presented on UI or used for internal logic processing. Model is basically a class with getter-setter to access properties of class.

* 


***

### Reading a file

```js
const filePath = path.join(rootDirectory, 'path_to_file');
E.G.
const filePath = path.join(rootDirectory, 'data', 'products.json');
```

* Simple function:
```js
fileSystem.readFile(filePath, (error, fileContents) => {
   if (error) {
      // handle error
   } else {
      // contents of file ready
   }
});
```
   * First argument is to specify the path of file
   * Second argument is the function that returns:
      * error
      * file contents


* Since this is async function, it does not return values instantaneously, so we need to wrap this in callback 
```js
const getProductsFromFile = (callback) => {
    fileSystem.readFile(filePath, (error, fileContents) => {
        if (error) {
            callback([]);
        } else {
            callback(JSON.parse(fileContents));
        }
    });
}
save() {
   getProductsFromFile(products => {
      products.push(this);
      fileSystem.writeFile(filePath, JSON.stringify(products), (error) => {
         if (error) {
            // process error
          }
      }); 
   });
}
```

***

### Writing in a file

```js
fileSystem.writeFile(filePath, JSON.stringify(products), (error) => {
   if (error) {
      // process error
   }
}); 
```
   * First argument is to specify the path of file
   * Second argument is the data to be written to file
   * Third argument is error function to be handled