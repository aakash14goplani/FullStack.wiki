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

1. `.editorconfig`:
   * configuration file for code editors e.g. Visual Studio Code that instructs for default configurations like - perform indentation in this project so that it can override your user default settings or to deny the default settings and make sure that the code and this project actually is the same for all users across the entire world no matter which editor they use.

2. `.gitignore`: 
   * Used when working with Git. Leaves out or Excludes all the files mentioned here while pushing code to repository.

3. `browserslist`: 
   * configuration file is picked up by the angular CLI when you build your project for production and it basically tells the angular CLI which browsers you want support with your project.
   * It will then use this information for example to adjust your CSS styles and prefix them to support all these browsers and also to load the right polyfills.

4. `karma.config.js`: 
   * used for testing where angular angular CLI uses it behind the scenes. It allows to find you and how your tests are executed and so on.

5. `package-lock.json`: 
  * which is generated based on your `package.json` file which in turn is a file that manages the packages your project uses and the workings of those packages.

6. `package.json`:
   * it has `scripts` which we can execute using `ng <script_command>`.
   * It also lists `dependencies` which are third party packages our project uses to build our application.
   * The `devDependencies` which are development dependencies which are tools we only need to build our project but will not be required in production environment
   * Whenever you add new package using `npm install <package_name>` command, this file gets updated with the information of that package.
   * It will also generate a entry in `package-lock.json` file to store the exact words off your third party dependencies.

7. `typescript.*`:
   * these files configures options for typescript compiler.
   * it has `compilerOptions` specifies default typescript compiler settings.
   * `angularCompilerOptions`: specifies default options for the angular (AOT) compiler.

8. `tslint.json`: 
   * used for lending which checks your code quality and basically tells you whether you're following best practices and you wrote your code in a good way.

9. `angular.json`:
   * 

**References from official documentation**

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