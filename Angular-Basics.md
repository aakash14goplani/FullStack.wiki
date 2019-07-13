### What is Angular

Angular is a JavaScript framework that helps in creating reactive Single Page Application (SPAs).   
It renders in browser by updating the already loaded DOM in runtime. It is way better to update DOM on client browser than to sent request to server each time.   

### What is `npm`

`npm` i.e. Node Package Manager is the world's largest Software Registry. The registry contains over 800,000 code packages. You can download all `npm` public software packages without any registration or logon. The name `npm` (Node Package Manager) stems from when `npm` first was created as a package manager for Node.js. All `npm` packages are defined in files called `package.json`.  

`npm` includes a CLI (Command Line Client) that can be used to download and install software:
`npm install <package>`

### Angular CLI

The Angular CLI is a command-line interface tool that you use to initialize, develop, scaffold, and maintain Angular applications.   
**Installing Angular CLI** - `npm install -g @angular/cli`   

### Running Project

1. `npm install -g @angular/cli`
2. `ng new <app-name>`
3. cd `<app-name>`
4. `ng serve`

### Folder & File Structure

File Structure | File Name
--- | ---
[Workspace configuration files](https://angular.io/guide/file-structure#workspace-configuration-files) | `.editorconfig`, `.gitignore`, `README.md`, `angular.json`, `package.json`, `package-lock.json`, `src/`, `node_modules/`, `tsconfig.json` and `tslint.json`
[Application project files](https://angular.io/guide/file-structure#application-project-files) | `src/`
[Application source files](https://angular.io/guide/file-structure#application-source-files) | **Top level of `src/`**<br> `app/`, `assets/`, `environments/`, `favicon.ico`, `index.html`, `main.ts`, `polyfills.ts`, `styles.sass` and `test.ts` <br> **Inside `src/`**<br> `app/app.component.ts`, `app/app.component.html`, `app/app.component.css`, `app/app.component.spec.ts` and `app/app.module.ts`
[Application configuration files](https://angular.io/guide/file-structure#application-configuration-files) | `browserslist`, `karma.conf.js`, `tsconfig.app.json`, `tsconfig.spec.json` and `tslint.json`
[End-to-end test files](https://angular.io/guide/file-structure#end-to-end-test-files) | `e2e/`
[Library project files](https://angular.io/guide/file-structure#library-project-files) | `src/lib`, `src/test.ts`, `src/public-api.ts`, `karma.conf.js`, `ng-package.json`, `package.json`, `tsconfig.lib.json`, `tsconfig.spec.json` and `tslint.json`

### `npm` Dependencies
[reference](https://angular.io/guide/npm-packages)
1. `package.json`   
   holds all the dependencies used by app.   

   The CLI command `ng new` creates a `package.json` file when it creates the new workspace. This `package.json` is used by all projects in the workspace, including the initial app project that is created by the CLI when it creates the workspace.   

   Initially, this `package.json` includes a starter set of packages, some of which are required by Angular and others that support common application scenarios. You add packages to `package.json` as your application evolves.   

   The package.json is organized into two groups of packages:
   * `dependencies`: contains libraries and frameworks your app is built on, such as Vue, React, Angular, Express, JQuery etc. Required during development as well as in runtime. `ng add <dependency>`   
   * `devDependencies`: contains packages which are used during development or which are used to build your bundle e.g., Nodemon, Babel, ESLint etc. These packages are necessary only while you are developing your project. Required only during development. `npm install --dev <package-name>`, here `-dev` is important.