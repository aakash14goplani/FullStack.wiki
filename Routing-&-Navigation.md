### Topics Covered

[Basics](#basics)   
[Configuration](#configuration)   
[]()   
[]()   
[]()   
[]()   
[]()   
[]()   
[]()   
[]()   

***

### Basics

The Angular Router enables navigation from one view to the next as users perform application tasks. You can navigate imperatively when the user clicks a button, selects from a drop box, or in response to some other stimulus from any source. And the router logs activity in the browser's history journal so the back and forward buttons work as well. [More insights](https://angular.io/guide/router#overview)

### Configuration

1. `<base href>`:   
   * Most routing applications should add a `<base>` element to the `index.html` as the first child in the `<head>` tag to tell the router how to compose navigation URLs. 
   * If the app folder is the application root, as it is for the sample application, set the `href` value exactly as `<base href="/">`

2. Imports
   * The Angular Router is an optional service that presents a particular component view for a given URL. It is not part of the Angular core. It is in its own library package, `@angular/router`. Import what you need from it as you would from any other Angular package: `import { RouterModule, Routes } from '@angular/router';`

3. `RouterModule.forRoot()`
   * A routed Angular application has one singleton instance of the Router service. When the browser's URL changes, that router looks for a corresponding Route from which it can determine the component to display.
   * A router has no routes until you configure it. The following example creates different route definitions (which are basically JS objects holding meta-data understood by angular), configures the router via the `RouterModule.forRoot()` method, and adds the result to the `AppModule's` imports array.
   ```js
   const appRoutes: Routes = [
      { path: 'crisis-center', component: CrisisListComponent },
      { path: 'hero/:id',      component: HeroDetailComponent },
      { path: 'heroes',        component: HeroListComponent, data: { title: 'Heroes List' } },
      { path: '',              redirectTo: '/heroes', pathMatch: 'full'},
      { path: '**',            component: PageNotFoundComponent }
   ];

   @NgModule({
     imports: [ RouterModule.forRoot(appRoutes)],
     ...
   })

   export class AppModule { }
   ```
   * Here `path` is the URL after your domain and `component` represents the action to be performed on reaching that path