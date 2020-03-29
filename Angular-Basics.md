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

So it's configuration file time.

We do have a bunch of files and let's go through them to understand what we got here.

Now please note over time some files and the content of some files can change.

But the general idea of course is the same.

Now let's start with the editor config.

This is a file which in the end is picked up by some editors by some idea is like visual pseudocode.

And it basically tells the editor how to for example do indentation in this project so that it can override

your user default settings or to deny the default settings and make sure that the code and this project

actually is the same for all users across the entire world.

No matter which editor they use.

So this is simply a code style thing does of course does not affect the way angular works or how you

write angular code it really just influences how to code looks like and is formatted prettier RC by

the way is kind of related to this but is not part of a default angular project at least not at the

point of time I'm recording this.

This is a file I added here to tell is auto formatting tool prettier which I'm using behind the scenes

to basically use single instead of double quotes.

So in the end this should work together with editor conflict.

Now I skipped get ignore it get ignore of course matters if you're working with get get is a source

control tool it helps you create code snapshots and go back to older code snapshots.

If you mess something up and so on and you can learn more about get with the attached get starting resources

and get ignore is a file which basically tells get which files it can ignore where which files you don't

want to manage with get because they will be regenerated frequently like node modules which you generate

by running npm install and so on.

Now the angular Jason File is a bit of a more complex file this manages your entire project configuration

and it will come back to that in a second let's skip it for now and let's move on to the browsers list

instead.

The browsers list file is an amazing file this configuration file is picked up by the angular Seelye

when you build your project for production and it basically tells the angular Seelye which browsers

you want support with your project.

Now the angular Seelye takes this information about which browsers you want to support.

In my case you for example that I don't want to support Internet Explorer 9 to 11 which you would have

to change here remove not as you see if you do want to support it and the seal.

I will then use this information for example to adjust your CSX styles and prefix them to support all

these browsers and also to load the ride poli fields and create to write code bundles that include those

poli fields and more on poli fields and what the slide does with them later.

But this really allows you to control which browsers your application supports and of course you want

to be as restrictive as possible here and not as open as possible because Dad will ultimately lead to

less code which your users have to download.

So if you know you don't have to support Internet Explorer 9 to eleven Well you should not support it.

The angular framework by the way does support those browsers but still excluding them can make sense

to ship less code.

The kama config file here.

That's a file which is used for testing in the end for units tests where angular angular Seelye uses

karma behind the scenes.

And unless you really know what you're doing you should leave it the way it is.

It allows to find you and how your tests are executed and so on.

Package locked out Jason is a file which is generated based on your package not Jason File which in

turn is a file that manages the packages your project uses and the workings of those packages.

Now with my current theme I see that's a bit hard to read.

So let me quickly switch just to a default dark plus theme where this is a bit easier to read.

Now what do we have here now.

This package that Jason File has a couple of scripts we can execute.

We can also use just the energy command though so we can ignore this behind the scenes.

This uses the energy command.

More interesting are the dependencies and death dependencies.

I did talk about them early and the course already in the end.

These are the third party packages our project uses to build our application and to run successfully

that includes all the different parts of the angular framework.

Our exchange as for observer balls and then some dependencies of the Anglo framework but we also got

some development dependencies which are tools we only need to build our project.

So this is not code which will be part of our running application.

These will be tools that help us build the application efficiently.

That's the angular seal eye and then a couple of tools used by DC alive for compiling and optimizing

the code we get karma for testing.

We got typescript for compiling typescript to JavaScript and so on.

Now you use this file by running npm install in the terminal or a command prompt navigate it into your

project folder and here I'm just using the built in one which you get with terminal new terminal and

this will basically create that node modules folder based on the dependencies mentioned here.

It will also generate a package to lock Chase and file which stores the exact words off your third party

dependencies because here in package chase you specify some minimum requirements and use some flexibility

and then once you do run npm install you'll lock in certain EXACT WORDS WHICH ARE SAVED IN HERE AND

last but not least we got the tiers conflict files down there.

Now we see free T as conflict adjacent files discount figures to typescript compiler.

And if you took my understanding typescript course here and Udemy which of course is not a hard requirement

you know what you can set there D official types of documentation of course is another great place.

Now unless you know what you're doing you can leave the default here but there you can set certain interesting

things.

For example you can add strict mode by setting this to true.

And now types will be way more restrictive regarding what you're allowed to do in your code.

This can be a pro and can be a con depending on which kind of code you're writing how many third party

packages you're using and so on.

It can force you to write cleaner code but it also sometimes means that you have to find work arounds

to get something to work in typescript which you know will work but where typescript doesn't fully understand

your code.

So here you can configure TypeScript and you have this base configuration file here and then to specific

configuration files which extend this base configuration file for testing for the testing environment

and for the real app compilation and there is some detailed settings can be set forward a concrete compilation

of the app.

Now what you'll also see by the way is one extra flag which is not default TypeScript and that's the

angular compiler options.

This is picked up by the angular compiler which is not the types of compiler which is the compiler that

kicks in after types could compile your types of code to JavaScript the angler compiler will then compile

your angular application so your compile javascript code and your HDL template turns on into instructions

that can be executed at runtime so instructions to insert buttons in the DOM to add event listeners

and so on.

So the real bomb instructions that the browser understands that's what the angler compiler will do and

you can configure that compiler as well and unsurprisingly again the official docs are a great resource

here under def workflow a OTI compiler angular compiler options you find detailed information about

the angular compiler and which options you can set there.

Now as always mostly the default will work for you but you can't check out this detailed documentation

here to see whether you need to set some other setting there to build your angular application to where

you want.

And last but not least we have the T is linked Jason file here.

This simply is used for lending which checks your code quality and basically tells you whether you're

following best practices and you wrote your code in a good way.

D If you get errors here these are not real errors.

These are just a groove meant recommendations on how you could improve your code though of course sometimes

they're all just a recommendation which you don't have to follow because not all these recommendations

are best practices.

Some simply are opinions which you don't have to share.

So this is what we have here in terms of configuration files.

Now let's again think about some angular Seelye commands.

Before we dive into that missing configuration fall the angular Jason File.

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