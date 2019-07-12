### What is Angular

Angular is a JavaScript framework that helps in creating reactive Single Page Application (SPAs).   
It renders in browser by updating the already loaded DOM in runtime. It is way better to update DOM on client browser than to sent request to server each time.   

### Angular CLI

The Angular CLI is a command-line interface tool that you use to initialize, develop, scaffold, and maintain Angular applications.   
**Installing Angular CLI** - `npm install -g @angular/cli`   
npm - Node Package Manager

### Running Project

1. `npm install -g @angular/cli`
2. `ng new <app-name>`
3. cd `<app-name>`
4. `ng serve`

### Folder & File Structure

1. `package.json` - holds all the dependencies used by app.
   * `dependencies`: holds 3rd party package names
   * `devDependencies`: holds names of components used in app 