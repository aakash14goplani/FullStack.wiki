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
   * This is a file which is generated automatically when you generate a new angular project and this is used by the CLI behind the scenes to run different commands.
   * `$schema`: `angular.json` file uses JSON format and follows a certain schema which is developed by the Angular team.
   * `newProjectRoot`: This controls where new projects are added.
   * `projects`: Details about current project. You can manage more than one project in a angular project folder.
   * `projectType`: Type of project. Defaults to *application*. Other available option: *library*.
   * `schematics`: [read here]()
   * `root`: specifies root folder of this project.
   * `sourceRoot`: specifies root folder of this project source code i.e. `src` folder
   * `prefix`: this is added in front of every component. So if you don't want to use app you can use a different one here and then you get this architect command.
   * `architect`: 
Here it is architect area which is the rest of our project specific settings.

Now here are the different commands you can execute can be configured.

For example the build command the air you see which tool gets used under the hood.

And this is a tool which is part of the angular def kit package which is one of the third party dependencies.

We have added and this basically is just the tool the configuration the code which knows how to build

an angular project.

So which steps to execute and so on.

And this tool can be configured with options.

These are options you also at least partly can set with these extra configuration flags on CLIA commands.

So on energy build Dash Dash 80 for example controls that this should be built with ahead of time compilation

and by default this is true.

So you would only need to set this if you want to set it to false but you can set this with a flag or

if you notice should always be the case here for example with that 80 option.

There you see the default is true but if I said this to falls now all bills would be done with these

80 compilation turned off we see where the project should be output into and here we see that is the

dist folder and then the angular conflicts sub folder.

We see what our root entry file is and you could changes of course what the root entry file for the

angular application is and you could change this as well where the poli fields are managed.

You can change this as well you can change everything here and what's your project specific configuration

faulty as conflict configuration follows assets allows you to configure which files or folders should

be copied over in the output in the source folder we have a assets folder in there.

I have nothing in there but if a what story let's say an image in there which I always want to be able

to use in my application I could store it here reference it from inside my components for example by

rendering a image tag there and it would be copied over into the dist folder so that it is a way lable

in the served app as well.

The styles note is one we use for of this course project to include bootstrap.

Here you can set up which CSX files even your own ones or third party package files should be included

in the application by default.

Of course every component has its own style file as you learned but if you have some global application

wide styles you would add them here and these style files are all then used and evaluated by the build

workflow and in the end optimized and copied over.

For example here you find you copied over style C as as file which is empty for the stifle project but

where you could add your default styles.

Here is the file where you would add your styles so that is something and if you have some scripts some

java scripts some javascript files which should be copied over you could specify them as well.

Now you might not need this very often because you will write most of your logic inside of your angular

files of your angular components and so on.

But if you would be using a third party package like let's say Google Maps or load ash or anything like

this where you may be downloaded already optimized a script file well then you can just specify it here

and it will be copied over and included in your application.

Now a side note already more about all these configuration options of course can again be learned in

the official docs there under workspace configuration.

You'll learn about all these settings in great detail and what you can set there and why and in which

different ways you can configure things here.

So in addition to watching this lecture this is a resource you also might want to check out to learn

everything about what you could possibly do here.

Now besides the options for the command you also find configurations.

This might sound like it's the same but the difference is that options basically are default options

which are always applied with configurations you can configure different environments for your options

so you could say I want to have some steps or some options which are only taken into account if I build

for production for example or if I build for development.

So here we got some production specific settings for example that a file should be replaced.

This isn't the environments folder and at the end this simply tells you Seelye that it should swap the

environment he has file for the environment or property as file when it builds for production.

This allows you to specify different environment variables in the end for the different productions

you're building for.

So let's say you're using Google Maps and you have a Google API key and you have one key for development

and one key which is more locked down and restricted for production.

Then you would store the development key in the environment he has file and the production key in the

environment up Proteus file and thanks to this setting here once you build for production which you

do with energy build dash dash prod this configuration will be used and the files will be swapped so

that for your production code your production key will be used.

A little side note dash dash practice just a shortcut to target production.

The long form is stash dash configuration equals production.

Now for production this doesn't make much sense because we have the shortcut but you can add your own

configurations here like a staging configuration.

You can add it and overwrite your own options here if you want to Whip's staging.

So now here I could set my own options like a goatee two falls if I'm building for staging and I could

target this custom option with configuration staging now.

So you can add your own configuration stare besides the default ones which are included and as you just

saw here with the antique sample you can overwrite any default options configured up there so these

defaults are always used unless they're overwritten down there.

And here you see for production there are quite some overrides or as some extra settings.

For example here we have the maximum amount of optimizations and so on and you can of course fine tune

tweaked us all to your personal likings.

You can't add more environments as you learned and you can configure which options are adjusted in which

way for which environment.

So really really powerful.

Now this is all still for the build command right now.

Let's close this and move on to the serve command.

Now there you see options is much shorter because here we have one main option where we basically tell

these Seelye that Ford does serve option.

We want to use to build options so all these options should be used for a serve as well.

Then we also have these production specific configuration if we would if we would run engines serve

dash dash Prot.

Now in case you're wondering how you should ever know which options exist for one as I mentioned you

get auto completion here.

If you add new empty quotes you see which settings you can set there and in addition to your official

docs I mentioned guide you through that and you can learn more about the different options there now.

Then we got option for internationalization which I'll ignore here.

We got the test options for running your tests and how your code should be compiled and used there.

We can configure a lynching end to end testing and then we're done.

And this is the angle or Jason File it can look intimidating but as always the defaults are fine for

most use cases and if you need to tweak something you got auto completion.

You can check out the official docs to learn more about that.

Now I want to come back to something I mentioned earlier schematics because it turns out that schematics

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