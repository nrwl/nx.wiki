# Code Organization Guidelines

Using Nx 6.x (with Angular CLI v6.x), developers use mono-repository features to split applications into multiple libraries. These libraries can be organized as feature and shared/reusable libraries.  

This document codifies heuristics, best-practices, naming conventions, and tooling useful for organizing your Angular code in a mono-repository.

> Developers should note that the structures and files recommended here are for Angular CLI 6. Angular CLI 1.7.4 uses slightly different configurations and formats.

## Table of Contents

- [**Code Organization Guidelines**](#code-organization-guidelines)
  * [Understanding Conventions and Organization](#understanding-conventions-and-organization)
    * [Module Naming Conventions](#module-naming-conventions)
  * [**Apps**](#apps)
  * [**Libs**](#libs)
    * [Types of Libraries](#library-type-feature-library)
      * [1) Feature Library](#library-type-feature-library)
        - [Example Module](#example---feature-library-module)
        - [Using Custom Routing Modules in Libraries](#using-custom-routing-modules-in-libraries)
      * [2) UI Library](#library-type-ui-library)
        - [Import Paths](#import-paths)
        - [Smart-Presentational Components](#smart--presentational-components)
          + [ticket-create.component.ts](#ticket-createcomponentts)
          + [ticket-card.component.ts](#ticket-cardcomponentts)
        - [Custom Material Module](#custom-material-module)
      * [3) Data-Access Library](#library-type-data-access-library)
        - [Example Module](#example-data-access-library-module)
      * [4) Utility/Services Library](#library-type-utilityservices-library)
        - [Public API](#example---utility-library-index-file-aka-barrel)
      * [5) Core Library](#library-type-core-library)
    * [Lazy Loading Libraries](#lazy-loading-libraries)
    * [Library Documentation](#documentation)
      - [Documenting Libraries](#documenting-libraries)
      - [Document Components](#document-components)
      - [Types of Angular Components](#types-of-angular-view--components)
    * [Library Dependencies](#library-dependencies)
      - [Relationship Invariants](#library-relationship-invariants)
      - [Imposing Dependency Constraints](#imposing-constraints-on-the-dependency-graph)
      - [Rules with tsLInt](#tslint-rules)
  - [**Testing**](#testing)
    - [Testing Feature Libs](#testing-feature-libraries)
    - [Testing Component Libs](#testing-angular-components)
    - [Testing Util Libs](#testing-utilities)
  - [**Developer Considerations**](#developer-considerations)
    - [1) Do you need a Feature Library?](#1-do-you-need-a-feature-library-)
    - [2) Do you need a UI Library?](#2-do-you-need-a-ui-library)
    - [3) Do you need a Data-Access Libraries?](#3-do-you-need-a-data-access-libraries)
  - [**Quick How-To(s)**](#quick-how-to)
    - [1) How to create a Feature Library](#1-how-to-create-a-feature-library)
    - [2) How to create a UI Library](#2-how-to-create-a-component-library)
    - [3) How to create a Data-Access Library](#3-how-to-create-a-data-access-library)
    - [4) How to Create a Utils Library](#4-creating-a-utils-library)
    - [5) Extracting a Feature lib from an app](#5-extracting-a-feature-lib-from-an-app)
    - [6) Should I build a app-specific or a shared library?](6-should-i-build-a-app-specific-or-a-shared-library)
  - [Workspace Custom Schematics](#custom-schematics)
<br/>

----

<br/>

In addition to the information presented here, developers may also watch the following free video course on Nx Workspace, apps and libs: [Angular Enterprise Playbook: Nx Workspace](https://angularplaybook.com/p/nx-workspaces).

[![nx-workspace-tutorials](https://user-images.githubusercontent.com/210413/40511318-eac23984-5f64-11e8-8521-7725e573bcfc.png)](https://angularplaybook.com/p/nx-workspaces)


<br/>

## Understanding Conventions and Organization

Below is a sample Nx *Workspace* structure... one that will be used in this guidelines document to explore conventions and usages. 

> Note that the specific names of the apps and library groups and libraries are irrelevant. Rather the tree structure denotes relationships and encourages organizational patterns based on conventions.

Nx Workspace File Structure

```console
  apps/
    stores/
      src/
        lib/
          main.ts
          app/
            app.module.ts
    customers/
      src/
        lib/
          main.ts
          app/
            app.module.ts

    customer-admin/
      src/
        lib/
          main.ts
          app/
            app.module.ts

  libs/
    stores/                          <--- grouping folder only 
      dashboard/        
        src/
          index.ts
          lib/
            stores-dashboard.module.ts
      customers-admin/
        src/
          index.ts
          lib/
            stores-customers-admin.module.ts

    customers/                              <---  grouping folder only 
      work/
        src/
          index.ts
          lib/
            customers-work.module.ts
      supervision/
        src/
          index.ts
          lib/
            customers-supervision.module.ts
      ui/
        src/
          index.ts
          lib/

      data-access/

    customers-admin/                           <---  grouping folder only 
      ui/
        src/
          index.ts
          lib/
            customers-admin-components.module.ts
      data-access/
        src/
          index.ts
          lib/
            customers-admin-data-access.module.ts

    purchases/                            <---  grouping folder only 
      ui/
        src/
          index.ts
          lib/
            purchases-components.module.ts
      data-access/
        src/
          index.ts
          lib/
            purchases-data-access.module.ts

    common/                          <---  grouping folder only 
        core/                        <-- loaded at app bootstrap (consider root providers), global, 
           src/                          single-import only by apps
              lib/                           
                auth/
                feature-flag/
                guards/                <-- global guards; not guards used in lazy loaded routes
                interceptors/
                pipes/          
                validators/ 
                directives/          
              common-core.module.ts   <-- registers providers useful for single module import
              index.ts

      testing/
        src/
          index.ts
          lib/

      data-access/
        src/
          index.ts
          lib/
            services.module.ts

      ui/
        src/
          index.ts
          lib/
            shared.component.ts
            common-ui-components.module.ts

      utils/
        src/
          index.ts
          lib/

```

<br/>

#### Module Naming Conventions

It is important to note that the **NgModule** names above use dash-case syntax to denote [in the name itself] the folder structure downward from `libs/`. The actual **NgModule** classname, also, uses upper-camelcase notations to articulate its organizational structure. 

> For new libraries generated with the Nx + CLI schematics, these naming conventions are used by default.

Consider the **NgModule** in the `customers/work/` library:

*  `customers-work.module.ts` is a **NgModule** in the `customers` grouping directory for the `work` library.
*  `customers-work.module.ts` also exports a class using the upper-camelcase notation: 
   ```ts
   @NgModule({
     imports: [CommonModule, HttpClientModule],
     declarations: [],
     providers: []
   })
   export class CustomerseWorkModule {  
   }
   ```

>  Note that it is only the library's root, public NgModule that uses this convention.



## Apps

Apps configure dependency injection and wire up libraries by using the router. They should not contain any components, services, or business logic. Libraries contain all of these. 

*  All `.forRoot` calls should be in `apps`. 
*  Imports for `common/core/common-core.module.ts` should be in `apps`.
*  All `.forFeature` calls should be in `libs`. 

An example of an app module:

```typescript
@NgModule({
  imports: [
    BrowserModule,
    NxModule.forRoot(),
    TypeaheadModule.forRoot(),
    StoreModule.forRoot({user}),
    EffectsModule.forRoot([AuthEffects]),
    RouterModule.forRoot([
      {
        path: 'history',
        loadChildren: '@techops-ui/safe/history-search#HistorySearchModule'
      }
    ]),
    !environment.production ? StoreDevtoolsModule.instrument() : []
  ]
  declarations: [AppComponent],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

In other words, every app is a binary (analogous to Windows compiled *.exe) 

An app defines how to build the artifacts that will be shipped to the user. If we have two separate targets (say desktop and mobile), we might have two separate apps. In other common case is to create a separate app for the downgrade scenario.


Applications can be organized in parent grouping folders. In our workspace example, however, we do not use grouping folders for applications. The three (3) applications are organized in a flat format:

```console
  apps/
    stores/            <--- application
    customers/         <--- application
    customers-admin/   <--- application
```             

<br/>

## Libs

Libraries are not binaries. Libraries (aka Libs) are analogous to Windows DLLs and are consumed by apps. Libs are similar to node modules or nuget packages... They can be published to NPM or they can be bundled with a deployed application.

Our `apps` use composed UI and services published in 1..n libraries. 

>  Libs are included into the apps when we bundle the apps. 

The purpose of having libs is to partition your code into smaller units that are easier to maintain and promote code reuse. With Angular CLI 6.x, libraries can be used within `/apps` applications or even be bundled and deployed to NPM as a stand-alone package.


Some libraries are used only by a particular app (e.g., customers) and should go into the appropriate directory (e.g., `libs/customers`). We call them  "app-specific". Even though such libraries can be used in more than one place, the goal of creating them is not code reuse, but factoring the application into well-defined modules to simplify the application's maintenance.

Libraries can also be organized in parent grouping folders. Consider the grouping `purchases` for two libraries `ui` and `data-access`:

```console
  libs/
    purchases/
      ui/
        src/
          index.ts
          lib/
            purchases-components.module.ts
      data-access/
        src/
          index.ts
          lib/
            purchases-data-access.module.ts
```  

Most app-specific libraries are used in only one "app", but not all of them. 

For instance, `customers` and `customers-wall` are two separate apps that can use the same set of modules. The `safe` and `safe-downgraded` apps also use the same set of libs.

> Think of app-specific lib as being used in one "app" or in a "few very-closely related apps" (e.g., safe and safe-downgraded).

<br/>

Most app-specific libraries can be categorized in the following way:

* **Feature library**: contains a router configuration for a particular application section. Most of the ui components in such a library are smart components that interact with the NgRx Store. This type of library also contains most of the application logic, validation etc. 
   >  Feature libraries are acustomersst always app-specific.
* **UI library**: contains only presentational components.
* **Feature-State**: contains ngrx state management files and logic specific to a feature.
* **Data-access library**: contains an HTTPClient setup for fetching and maintaining data.
* **Utility library**: contains utilities; may not include an ngModule if DI providers are not needed
* **Core library**: contains global services imported/registered only at the app level.

<br/>

In the example above, the following libraries are app-specific:

```console
  libs/

    stores/
      dashboard/
        src/
          index.ts
          lib/
            stores-dashboard.module.ts  
              
      customers-admin/
        src/
          index.ts
          lib/
            stores-dashboard.module.ts          

    customers/
      work/
        src/
          index.ts
          lib/
            customers-work.module.ts          
      supervision/
        src/
          index.ts
          lib/
            customers-supervision.module.ts   
      ui/
         src/
          index.ts

      data-access/
         src/
          index.ts

```

> Notice the NgModule names above are conformant to their lib path; @see [Naming Conventions](https://github.com/nrwl/nx/wiki/Nx-Code-Organization#module-naming-conventions) for details.

See how the exported module class name matches the library path; which enables easy navigation:

*  `export class StoresDashboardModule {}`
*  `export class StoresCustomersAdminModule {}`
*  `export class CustomersWorkModule {}`
*  `export class CustomersSupervisionModule {}`


Ideally, most of our app-specific libraries are feature libraries. Developers should consider *feature* libraries as libraries that implement smart UI (with injected services) for **Business Use Cases** specific to that *feature*.

In addition to feature-specific libraries, the workspace contains shared or common libraries.

* **UI** library: contains only presentational components that can be used across many applications.
* **Data-access** library: contains an ngrx setup responsible for fetching and maintaining data used across many applications.
* **Utility** library: contains common utilities used by many libraries and applications.

In the example above, the following libraries are shared:

```console
  libs/

    common/
      ui/
        index.ts
        src/
          shared.component.ts

      testing/
        src/
          index.ts
          lib/

      services/
        src/
          index.ts
          lib/
            services.module.ts

      utils/
        src/
          index.ts
          lib/          
```

##### Naming conventions

Project names & all file names should be lowercase with hyphens instead of underscores.

* **UI library**: ui or ui-* (e.g., ui-buttons)
* **Data-access library**.  data-access, or data-access-*, services-*  (e.g., aircraft/data-access)
* **Utility library**: utilities, utilities-*, utils-*,  (e.g., utilities-testing)
* **Feature library**:  any feature name EXCEPT ui, data-access, common, utils, or core

Some shared libraries are used across most applications (e.g., `common/ui`), they are domain agnostic. Some are only used in a few application (e.g., `purchases/data-access`)--they are domain-specific.

Sometimes, it is not easy to see if a library should be shared or not. Developers are encouraged to review the Library Decision Trees below for some guidance.

<br/>

### Library Type: Feature Library

Feature libraries contain router configurations for a particular application section. 

Most of the UI components in such a library are smart components that interact with the NgRx Store. This type of library also contains most of the application logic, validation etc. **Feature libraries** are acustomersst always app-specific and are often lazy-loaded.

>  Developers should consider *feature* libraries as libraries that implement smart UI (with injected services) for **Business Use Cases** specific to that *feature*.

**Name**: * (e.g., *dashboard*).

```console
  libs/
    stores/
      dashboard/        
        src/
          index.ts
          lib/
            stores-dashboard.module.ts
```

###### Example - Feature Library Module:


```typescript
import { NgModule } from '@angular/core';
import { RouterModule } from '@angular/router';
import { CommonModule } from '@angular/common';

import { DashboardComponent } from './components/dashboard/dashboard.component';

@NgModule({
  imports: [
    CommonModule,
    RouterModule.forChild([
      {
        path: '',
        component: DashboardComponent,
        pathMatch: 'full'
      }
    ])
  ],
  declarations: [DashboardComponent]

})
export class StoresDashboardModule {}
```

> Note that only the library's exported, public NgModule classname conforms to our naming conventions.

###### Using Custom Routing Modules in Libraries

While the previous sample embeds the actual Router configuration within the exported library module, this is not ideal. A best-practice is to use a separate, custom routing module to encapsulate the routing configuration details.

Let's create `dashboard-routing.module.ts`:


```typescript
import { NgModule } from '@angular/core';
import { RouterModule } from '@angular/router';
import { CommonModule } from '@angular/common';

import { DashboardComponent } from './ui/dashboard/dashboard.component';

@NgModule({
  imports: [
    CommonModule,
    RouterModule.forChild([
      {
        path: '',
        component: DashboardComponent,
        pathMatch: 'full'
      }
    ])
  ]
})
export class DashboardRoutingModule {}
```

And now our `/libs/store/dashboard` library's public NgModule **`StoresDashboardModule`** is leaner and more concise:

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule } from '@angular/router';

import { DashboardRoutingModule } from './dashboard-routing.module';

@NgModule({
  imports: [
    CommonModule,
    RouterModule,
    DashboardRoutingModule
  ]
})
export class StoresDashboardModule {}
```

For this library `libs/store/dashboard`, our `dashboard-routing.module.ts` is not part of the public API since it will not be listed in the `index.ts` barrel. This means our `dashboard-routing.module.ts` is effectively private within our library.


----

<br/>

### Library Type: UI Library

A UI component library contains **presentational** components.

*  An app-specific component library contains the components specific to a particular application (or a few very closely connected applications). 
*  A shared component library contains components used in multiple applications or across many business functions.

**Name Convention**: ui or ui-* (e.g., components-buttons).

Example - Component (Presentational) Library Module:

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { LoadingComponent } from './loading/loading.component';
import { ConfirmButtonComponent } from './confirm-button/confirm.component';

@NgModule({
  imports: [CommonModule],
  declarations: [LoadingComponent, ConfirmButtonComponent],
  exports: [LoadingComponent, ConfirmButtonComponent]
})
export class ComponentButtonsModule {}
```

> Path === `libs/common/ui-buttons/src/common-ui-buttons.module.ts`

###### Import Paths

Components and classes **contained within** a library should be imported with relative paths. 

Components and services **imported from outside** the current library must use **npmScoped** imports (eg. `@tuskdesk-suite/supervision/`) instead of relative paths. 

TsLint rules have been configure to display errors for such violations.


##### Smart + Presentational Components

Angular Best practices recommend building your application libraries with two (2) types of view components:

*  Smart Components
  *  Smart components manage or delegate business logic and use DI to inject services. 
  *  Smart components have child instances of presentational components:
*  Presentational Components (aka *dumb*) 

But what are **Presentational** components?:

Presentational components have no or very little business logic. They mostly rely on inputs and outputs to communicate with the outside world. 

Presentational components only: 

*  have Smart component parents 
*  announce user interactions using outputs
*  are highly reusable and are the easiest to test
*  only render data in a presentational format (e.g., display a user ticket), and
*  my be fully generic/domain-agnostic (e.g,. data-table), why some have a domain-context (e.g, log-book-table). 

Consider the `TicketCreate` Smart component below:

##### ticket-create.component.ts

```ts
@Component({
  selector: 'ticket-creator',
  styleUrls: ['./ticket-create.component.css'],
  template: `      
      <div fxLayout fxLayoutAlign="center center">
        <ticket-card  [ticket]="ticket" 
                      [users]="users$ | async" >
        </ticket-card>
      </div>
   `
})
export class TicketCreatorComponent {
  users$: Observable<User[]> = this.service.users$;
  ticket: Ticket = makeNewTicket();

  constructor(public service: TicketsFacade, public users: UsersFacade) {}
}
```

Here is its child presentational component `TicketCard`:

##### ticket-card.component.ts

```ts
@Component({
  selector: 'ticket-card',
  styleUrls: ['./ticket-card.component.css'],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
      <mat-card class="ticket-card" *ngIf="ticket">
        ...
      </mat-card>
   `
})
export class TicketCardComponent {
  @Input() users: User[];
  @Input() ticket: Ticket;

  @Output() save     = new EventEmitter<Ticket>();
  @Output() cancel   = new EventEmitter<void>();
  @Output() reassign = new EventEmitter<string>();
  @Output() complete = new EventEmitter<Ticket>();

  title(ticket): string {
    const status = ticket.completed ? 'Finished' : 'Pending';
    return !ticket.id ? 'Create New Ticket' : `${status} Ticket `;
  }
}
```

##### Custom Material Module

When using Angular Material components within custom views, a best-practice encourages developers to create a custom Material module that manages the imports of the specific Angular Material component modules. 

> This is a special form of a library module; often managed under the path `/libs/common/ui/custom-material/`.

The example NgModule `custom-material.module.ts` below has been configured to load only the Material Button, Card, Icon, and ProgressBar components. 

```ts
import { NgModule } from '@angular/core';
import {
  MatButtonModule,
  MatCardModule,
  MatIconModule,
  MatProgressBarModule
} from '@angular/material';

import { BidiModule } from '@angular/cdk/bidi';

@NgModule({
  exports: [
     MatButtonModule,
     MatCardModule,
     MatIconModule,
     MatProgressBarModule,
     BidiModule
  ]
})
export class CustomMateriacustomersdule {}
```

Any library or app using these components [in their templates] simply imports the **CustomMateriacustomersdule**. When additional components are needed, only this **`CustomMateriacustomersdule`** will be modified to add the required imports and exports.

<br/>

### Library Type: Data-Access Library

Data-access libraries contain REST or webSocket services that function as client-side delegate layers to server tier APIs. Teams can decide to manage NgRx state and features with source contained with the `data-access` library or the `state` library.

**Name Conventions **: data-access or data-access-*.

##### Example Data-Access Library Module:

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { StoreModule } from '@ngrx/store';
import { EffectsModule } from '@ngrx/effects';
import { aircraftReducer } from './+state/state.reducer';
import { stateInitialState } from './+state/state.init';
import { AircraftEffects } from './+state/state.effects';

@NgModule({
  imports: [
    CommonModule,
    StoreModule.forFeature('aircraft', aircraftReducer, {
      initialState: stateInitialState
    }),
    EffectsModule.forFeature([AircraftEffects])
  ],
  providers: [AircraftEffects]
})
export class DataAccessAircraftModule {}
```

It's easy to **reuse data-access** libraries, so focus on creating more shared data-access libraries.

>  If a library is shared, document it! 

Often building a shared data-access library requires you to get data from multiple endpoints. In this case build an api where you specify exactly what fields you depend on, to indicate which endpoints to hit (see the aircraft data access library).

When using NgRx facades, developers should consider three (3) levels of APIs:

*  API for your HTTP REST services: these are simple, public methods invoked by views or facades. These methods hide the complexity of using an internal HTTPClient service.
*  API for your NgRx facades: api that is used only at the view component levels to 
  * publish query observables as properties: observables to live NgRx store selectors 
  * public methods calls that internally dispatch actions to the NgRx store.
*  API for your NgRx Effects: define which effects will 'run' for which NgRx action. These effects usually run asynchronous processes. Developers should review the blog [NgRx: Messaging Patterns and Techniques with Effects](https://blog.nrwl.io/ngrx-patterns-and-techniques-f46126e2b1e5).


<br/>

### Library Type: Utility/Services Library

A utility contains common utilities/services used by many libraries.

**Name Conventions**: utilities, utilities-*, services, services- (e.g., utilities-testing)

##### Example - Utility Library Index File (aka Barrel):

```typescript
export { navigateToPage } from './src/navigate-to-page';
export { HttpMockBackend } from './src/http-mock-backend';
```

<br/>

### Library Type: Core Library

This is special library under `/libs/common/core` that contains global services and utilities that should be imported by the application only. 

*  Other libraries should NOT import the `core` lib.
*  There should never be more than one `core` library in a mono-repo workspace. 

Only the followings types of (global, not feature-specific) components should be published with `core`:

* Pipes        
* Validators   
* Interceptors 
* Guards & Resolvers
* Feature-Flags
* Auth
* Directives

```console
    common/                          <---  grouping folder only 
        core/                        <-- loaded at app bootstrap (consider root providers), global, 
           src/                          single-import only by apps
              lib/                           
                auth/
                feature-flag/
                guards/                <-- global guards; not guards used in lazy loaded routes
                interceptors/
                pipes/          
                validators/ 
                directives/          
              common-core.module.ts   <-- registers providers useful for single module import
              index.ts
```

>  This is a special library intended to manage special services.

<br/>


---

### Lazy Loading Libraries


When using the Nx schematics to create libraries, developers have several **power** options. Most of these options are identical to the ones supported by the default CLI library, but the following are new or different.

The **`--lazy`** flag is especially important to create lazy-loaded libraries.

Sample Usages: 

*  `ng generate lib mylib --directory=myteam` will create a new application in libs/myteam/mylib.
*  `ng generate lib mylib --routing` will configure the lib's NgModule to wire up routing to be loaded eagerly.
*  `ng generate lib mylib --routing --lazy` will configure the lib's NgModule to wire up routing to be loaded lazily.
*  `ng generate lib mylib --routing --parent-module=apps/myapp/src/app/app.module.ts` will configure the lib's NgModule to wire up routing and will configure app.module.ts to load the library.
*  `ng generate lib mylib --routing --lazy --parent-module=apps/myapp/src/app/app.module.ts` will configure the lib's NgModule to wire up routing and will configure app.module.ts to load the library.
*  `ng generate lib mylib --publishable` will generate a few extra files configuring for ng-packagr. You can then *  `ng build mylib` to create an npm package you can publish to a npm registry. This is very rarely needed when developing in a monorepo. In this case the clients of the library are in the same repository, so no packaging and publishing step is required.
*  `ng generate lib mylib --tags=shared,experimental` will annotate the created lib with the two tags, which can be used for advanced code analysis. 

When creating lazy-loaded libraries, you need to add an entry to the **`tsconfig.app.json`** file of the parent module app, so TypeScript knows to build it as well:

```console
{
  "include": [
      "**/*.ts"
      /* add all lazy-loaded libraries here: "../../../libs/my-lib/index.ts" */

      , "../../../libs/mymodule/src/index.ts"
  ]
}
```

In most cases, Nx will do it by default. Sometime, you need to manually add this entry.

<br/>

---

### Documentation  

#### Documenting Libraries

Libraries have CodeOwners, Dependencies, and Dependency constraints. 

1) CodeOwners should be listed in a location useful to the Git SCM tools.
2) The visualization of Library Dependency graphs can be easily, dynamically generated using:

```console
npm run dep-graph
```

![DepGraph](https://nrwl.io/content/nx/images/dep-graph.png)

3) Library dependency constraints are configured in `angular.json`; @see details [Imposing Constraints on the Dependency Graph](#imposing-constraints-on-the-dependency-graph).

> A visualization of the constraints is not yet available.

<br/>

#### Document Components

This is an example of a well-documented component: [Autocomplete](https://github.com/angular/material2/blob/master/src/lib/autocomplete/autocomplete.ts). You don't have to write this much documentation for every single component, but a description and a few examples of how to use it are required.

Why should this be required?  With documented public methods and properties, documentation generation is possible using tools such as [compodoc](https://github.com/compodoc/compodoc).

[![compodoc](https://user-images.githubusercontent.com/210413/40515311-e8a1a272-5f71-11e8-951b-0bf4b9a8aa9b.png)](https://github.com/compodoc/compodoc)

If a library is shared, document it and include a README.md in the library root folder.

```console
  libs/
    stores/
      dashboard/        
        README.md
        src/
          index.ts
          lib/
            stores-dashboard.module.ts
```

<br/>

---

### Library Dependencies

These are the types of Angular projects in the workspace:

* app
* app-specific feature lib (e.g., safe/history-search)
* app-specific component lib
* app-specific data-access lib
* app-specific utils lib
* shared component lib
* shared data-access lib
* shared util lib

The workspace may also include other parts/projects:

* server 
* tooling
* etc.

#### Library Relationship Invariants

The following invariants hold regarding libraries and relationships:

1. a **lib** cannot depend on an app
2. an **app-specific** library cannot depend on a lib from another app (e.g., "safe/*" can only depend on libs from "safe/*" or shared libs)
3. a **shared library** cannot depend on on a app-specific lib (e.g., "common-ui/*" cannot depend on  "safe/*")
6. a **UI library** cannot depend on a feature library, or a data-access library.
7. a **utils library** cannot depend on a feature library, data-access library, or a UI library.
8. a **data-access library** cannot depend on a feature library, or a UI library.
4. a project cannot have circular dependencies
5. a project that lazy loads another project cannot import it directly.

```console
   app
    |
 app-specific feature
    |
    |-------------------->app-specific data-access
    |                          |
    |->app-specific component  |
           |                   |
           |                   |
           -------------------------------->app-specific utils
           |                   v                    |
           |          shared data-access            |
           v                   |                    |
      shared component         |                    |
           |                   v                    v
           |--------------------------------->shared utils
```


#### Imposing Constraints on the Dependency Graph

To help with manage complexity, Nx uses code analysis to make sure projects can only depend on each other’s well-defined public API. It also allows you to declaratively impose constraints on how projects can depend on each other.

These constraints are enforced statically:

*  The IDEs and editors will error if you are trying to violate these rules. 
*  The CI will fail.


To make constraints are defined and satisfied you need to provisions tags when creating new libs:

```
ng g lib shell       --directory=reports   --tags=reporting, main
ng g lib state       --directory=reports   --tags=reporting, ngrx, data-access
ng g lib data-access --directory=reports   --tags=reporting, data-access
ng g lib components  --directory=common-ui --tags=shared, components
```

Note, you can also modify the tags in .angular-cli.json after the fact, like this:

```json
{
  "name": "reports/data-access",
  "root": "libs/reports/data-access/src",
  "test": "../../../../test.js",
  "appRoot": "",
  "tags": ["reporting", "data-access"] <--- change here
},
{
  "name": "common-ui/components",
  "root": "libs/common-ui/components/src",
  "test": "../../../../test.js",
  "appRoot": "",
  "tags": ["shared", "components"] <--- change here
}
```

#### tsLint Rules

Once tags have associated with each library, tsLint rules can be defined to configure constraints:

```json
"nx-enforce-module-boundaries": [
  true,
  {
    "allow": [],
    "depConstraints": [
       {  
          "sourceTag": "shared", 
          "onlyDependOnLibsWithTags": ["shared"]
       },
       { 
          "sourceTag": "reporting", 
          "onlyDependOnLibsWithTags": ["shared", "reporting" ] 
       },
       { 
          "sourceTag": "ngrx", 
          "onlyDependOnLibsWithTags": ["utils", "data-access" ] 
       },
       { 
          "sourceTag": "client", 
          "onlyDependOnLibsWithTags": ["shared", "client" ] 
       },
       { 
          "sourceTag": "*", 
          "onlyDependOnLibsWithTags": ["*"] 
       }
     ]
  }
]
```

With this example configuration ^ above, when we import private client code from the admin part of our repo, we will get an error.

![DepConstraintsErrors](https://cdn-images-1.medium.com/max/1000/0*Ktbp7zTgDOXUF2Fo.)

With dependency constraints, another team won’t create a dependency on your internal library. 

You can define which projects contain components, NgRx code, and features, so you, for instance, can disallow projects containing presentational UI components from depending on NgRx. 

You can define which projects are experimental and which are stable, so stable applications cannot depend on experimental projects etc.

<br/>

---

### Testing

Different library types require different tests.

* Component libraries should have isolated tests exercising individual components.
* Data-access libraries should have isolated tests exercising effects and reducers. Effects, reducers, and selectors all require different types of test.
* Feature libraries should have integration tests.

>  Feature libraries integration tests are by far the most important ones. They ensure apps actually work.

###### **Testing** Feature Libraries:

Write integration tests exercises a feature (see `history-search.module.spec.ts`). These tests provide the most value. They are also the hardest to write. Talk to the team to find good examples you can use. Also, read the following guide on testing: [Guide on Testing](https://angular.io/guide/testing).


[![angular_testing](https://user-images.githubusercontent.com/210413/40511548-b20b300e-5f65-11e8-85ec-b3c2a23d78c7.png)](https://angular.io/guide/testing)

###### **Testing** Angular Components:

Test components in the integration fashion as described here: 

*  [Testing Angular Components](https://blog.nrwl.io/essential-angular-testing-192315f8be9b). 
  
Also, read the following guide on testing: 

*  [Guide on Testing](https://angular.io/guide/testing).

>  **It's easy** to reuse component libraries, so focus on creating more shared component libraries. 

##### **Testing** Utilities:

How to test utilities depends on the type of the utility. Isolated tests tend to work well with pure typescript utilities. Integration tests work well with Angular utilities. Read the following guide on testing: [Guide on Testing](https://angular.io/guide/testing).

<br/>

---

### Developer Considerations

It's not easy to decide where your code should live or if should it be shared or not. The following decision trees can be helpful when deciding which library to update or create.

<br/>

#### 1) Do you need a Feature Library ?

Here is a common question: "Should I Create/Update Feature Library?".

To answer that question, ask yourself:

* Am I adding a new route?
* Am I adding a new "application screen"?
* Am I working on an app-specific use case?

Create a new feature library or modify an existing feature library. All (most) feature libraries are app-specific, so you need to select a application section directory to put it.

```console
      Adding a new route?    Adding a new screen? App-specific Use Case?
          /                       \
         /no                       \ yes
        /                           \
   Don't Create            Is there a feature lib suited for it?
  New Feature Libs        (it doesn't create new RouterModule.forChild)
                                  /       \
                                 /no       \ yes
                                /           \
                          Create a New     Modify an Existing
                          App-Specific Lib    Feature-Specific Lib
```



<br/>

#### 2) Do you need a UI Component Library

Here is another common question: "Should I Create/Update UI Library?"

Again, ask yourself:

* Can I extract some of the functionality into components with only inputs and outputs (i.e., presentational components)?

Create a presentation component. If this component is specific to the application you are working on, add it to a UI library in that appropriate directory. If no suitable UI library exists, create a new UI library in that directory. If this component can be used across applications, add it to a shared library. If it is shared, document it and add more tests.

```console
    Adding a component that depends only on inputs and outputs?
          /                       \
         / no                      \ yes
        /                           \
   Don't Create         Is this component specific to a particular application?
New Component Libs       My component doesn't display any of the entities listed 
                          below.
                                  /       \
                                 /no        \ yes
                               /             \
           Is there a UI library    Is there a UI library
              that suited well for it?      that suited well for it?
                 /no       \ yes                    /no       \ yes
                /           \                     /            \
        Create a New    Modify an Existing    Create a New   Modify an Existing
         Shared Lib        Shared Lib        App-Specific Lib  App-Specific Lib
```

Look for opportunities to extract presentational components that can be reused in other contexts. In particular, if you are displaying one of the following:

* fleet
* aircraft
* station
* log book
* user
* employee
* purchases
* part/material

Ask yourself (and talk to your team leads): 

1.  Can I extract a presentational component that will do most of the displaying? 
2.  Can it be used elsewhere? 

<br/>

#### 3) Do you need a Data-Access Libraries

For the qeustion: "Should I Create/Update Data-Access Library?"

Again, ask yourself:

* Do I need to hit another endpoint?
* Do I need to get more data form an existing endpoint?

```console
    Do I need to hit another endpoint? Do I need more data than I currently have?
          /                       \
         / no                      \ yes
        /                           \
   Don't Create         Is the data specific to my application?
New DataAccess Libs      It isn't anything from the list of entities below.
                                  /        \
                                 /no        \ yes
                               /             \
           Is there a data-access library   Is there a data-access library
              that suited well for it?      that suited well for it?
                 /no       \ yes                    /no       \ yes
                /           \                     /            \
        Create a New    Modify an Existing  Create a New      Modify an Existing
         Shared Lib        Shared Lib       App-Specific Lib   App-Specific Lib
```

Look for opportunities to create reusable data-access libraries. In particular, if you are fetching one of the following:

* fleet
* aircraft
* station
* log book
* user
* employee
* purchases
* part/material

Writing generic data-access libraries is challenging. See `aircraft/data-access` as an example example. See `apps/playground` to see how it can be used.

<br/>



----

<br/>

### Quick How-To

#### 1) How to create a Feature Library

You can create a new feature library by running:

```console
# create a feature library /libs/reporting/dashboard
ng g lib dashboard --lazy
```

The library will be created and configured properly (all the tags will be set correctly). By default the directory indicates the app name, but we can pass it separately, like this:

```console
ng g lib dashboard --directory=reporting --lazy --tags=reports,dashboard
```

#### 2) How to create a UI Library

You can create a new feature UI library by running:

```console
ng g lib ui --directory=reporting --tags=reports,ui
```

Or you can create a new common ui library by running:

```console
ng g lib ui --directory=common --tags=common,ui
```

#### 3) How to create a Data-Access Library

You can create a new feature data-access library by running:

```console
ng g lib data-access --directory=reporting --tags=reports,data-access
```


#### 4) Creating a Utils Library

To create/update, You can create a new common utils library by running:

```console
ng g lib utils --directory=common --tags=common,utils
```

<br/>

#### 5) Extracting a feature lib from an app

The process of extracting of an app-specific lib looks like this:

* Run `ng g lib lib-name --directory=app-name` 
  >  (add `--routing`, `--lazy`, and `--parentModule` if needed)
* Copy the content of the app (everything except index.html, main.ts, polyfills.ts, app.module.ts, app.component.ts and other "global" files) into the lib.
* Update `app.module.ts` to remove all the imports and declarations that are no longer needed. Leave `forRoot` calls there, but you may have to update them (e.g., `StoreModule.forRoot({})`).
* Replace all `forRoot` calls with `forFeature` calls in the feature lib. You will have to introduce a prefix for the store, so you will have to update the tests and the production code to reflect that.
* Replace `BrowserModule` with `CommonModule` in the feature lib. BrowserModule can only be imported once, and it should be done at the app level.
* Create an integration test that exercises the new module without requiring the containing app.

#### 6) Should I build a app-specific or a shared library?

You should seriously consider creating a shared library if you are dealing with one of the following:

* fleet
* aircraft
* station
* log book
* user
* employee
* purchases
* part/material

>  Note: shared libraries require more tests and better documentation. 

If you aren't dealing with one of the items above and you aren't sure if your code is going to be reused, build an app-specific lib.

<br/>

----

<br/>

### Custom Schematics

The above guidelines work well for small to large organizations. Developers are required, unfortunately, to remember conventions for Features and Common, multi-steps to prepare libraries, etc. 

> Nx Workspace Schematics can help with that. 

For example, let's create a custom schematic that allows developers to create a data-access library with ngrx pre-configured. 

```console

# Create a custom schematic shell for the command lib-data-access
ng g workspace-schematic lib-data-access

# Edit the `tools/schematics/lib-data-access/index.ts` to provide ngrx logic
# > this is a manual, small coding effort...

# Use the custom schematic to build the special data-access library 
# for reports/dashboard
npm run workspace-schematic -- lib-data-access dashboard --directory=reports
```

Developers should see the Nrwl Blog [Workspace Specific Schematics](https://nrwl.io/nx/workspace-specific-schematics) for more details.

