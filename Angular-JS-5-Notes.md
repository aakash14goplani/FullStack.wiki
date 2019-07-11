### What is Angular

Angular is a JavaScript framework that helps in creating reactive Single Page Application (SPAs).   
It renders in browser by updating the already loaded DOM in runtime. It is way better to update DOM on client browser than to sent request to server each time.   

### Angular CLI

The Angular CLI is a command-line interface tool that you use to initialize, develop, scaffold, and maintain Angular applications.   
**Installing Angular CLI** - `npm install -g @angular/cli`

#### Troubleshooting installation of the CLI or setup of a new Angular project?

* A lot of problems are solved by making sure you're using the latest version of NodeJS, npm and the CLI itself.

**Updating NodeJS**: Go to `nodejs.org` and download the latest version - uninstall (all) installed versions on your machine first.   

**Updating npm**: `npm install -g npm`   

**Updating the CLI**: 
```
npm uninstall -g angular-cli @angular/cli 
npm cache clean 
npm install -g @angular/cli
```

### Here are some common issues & solutions:

1. Creation of a new project takes forever (longer than 3 minutes)
   * That happens on Windows from time to time => Try running the command line as administrator

2. You get an EADDR error (Address already in use)
   * You might already have another `ng` serve process running - make sure to quit that or use `ng serve --port ANOTHERPORT` to serve your project on a new port

3. My changes are not reflected in the browser (App is not compiling)
   * Check if the window running `ng serve` displays an error. If that's not the case, make sure you're using the latest CLI version and try restarting your CLI

4. `npm WARN npm npm does not support Node.js v9.1.0`
   * It turns out that the current installed npm is not compatible with the new node and has a hard time updating. The solution is to uninstall npm: `npm uninstall -g npm`