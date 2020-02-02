### Topics Covered

* [What is NPM]()

***

### What is NPM

* NPM stands for **N**ode **P**ackage **M**anager and it is installed together with nodejs. It is used to install some additional third party packages that are not included in node's core modules.

***

### Initializing and Running NPM scripts

* First step is to initialize your project with `npm init` command. Here you'll be asked certain questions pertaining to project configuration. you can hit enter key to skip those questions. If you skip those questions, default configurations will be applied to your project.

* All these configurations are stored in the file **package.json** in the JSON format. It contains a scripts section which has one default script, you can add your own scripts here and execute by using command `npm run <name>`. E.g.
   ```js
   "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node app.js",
    "greet": "echo \"Welcome Aakash\""
   },
   ...
   npm run test
   npm run greet
   ```
* In the above example `start`. It is a reserved name and this will always look starting point for application to run. You can execute it by command `npm start`