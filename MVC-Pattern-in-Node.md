**Topics Covered**
* [What is MVC](#what-is-mvc)
* [Reading a file](#reading-a-file)
* [Working with View](#working-with-view)
* [Working with Controller](#working-with-controller)

***

### What is MVC

![MVC pattern in Node](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Node/mvc_node.png)

* [Article](https://developer.mozilla.org/en-US/docs/Glossary/MVC)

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
   * 

```js
fileSystem.readFile(filePath, (error, fileContents) => {
   if (error) {
      callback([]);
   } else {
      callback(JSON.parse(fileContents));
   }
});
```

***

### Working with View

*** 

### Working with Controller
