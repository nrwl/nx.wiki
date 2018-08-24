## Documentation
These are the frequently asked questions that may help you to diagnose and find the answer to a problem or an error you have. Please make sure to read [the documentation accessible here](https://nrwl.io/nx).

* [Free Nx Workspace course](https://angularplaybook.com/p/nx-workspaces)
* [Getting Started](https://nrwl.io/nx/guide-getting-started)
* [Nx Workspace](https://nrwl.io/nx/guide-nx-workspace)
* [Workspace-Specific Schematics](https://nrwl.io/nx/workspace-specific-schematics)
* [Setting Up NgRx](https://nrwl.io/nx/guide-setting-up-ngrx)
* [Data Persistence](https://nrwl.io/nx/guide-data-persistence)
* [AngularJS Upgrade Module](https://nrwl.io/nx/guide-angularjs-upgrade-shell)
* [AngularJS Downgrade Module](https://nrwl.io/nx/guide-angularjs-downgrade-module)

Nx is heavily using the AngularCLI under the hood, please make sure to [check the documentation](https://github.com/angular/angular-cli/wiki) too.

## Nx FAQ

### How to set default options for a specific schematic?
In the Nx Workspace, all the command executed are intercepted by Nx then passed down to the AngularCLI. The schematics called by the generate command are handled by Nx then by AngularCLI.
Meaning that if you want to set some default configuration for a specific schematic, you will need to address it on the Nx context, not the AngularCLI one.

_**Notice**: Nx is using the same interface for the schematic options as the AngularCLI, [make sure to take a look](https://github.com/angular/angular-cli/wiki/angular-workspace)._

#### Example
- Setting the `styleext` property to `scss` by default when generating component:
Running the command:
```bash
$ ng config schematics.@nrwl/schematics:component.styleext scss
```
Will update the `angular.json` of your project like this:
```javascript
// angular.json
"schematics": {
  "@nrwl/schematics:component": {
    "styleext": "scss"
  }
},
```
_**Notice**: we don't target the original `@schematics/angular:component`, because we are inside the Nx Workspace._

You will then be able to generate new component with the style extension set to `scss` by default when running:
```bash
ng generate component myComponentName --project=myProjectName
```

### I can't set the default `styleext` property of the application schematic when generating new app.
Nx is using the same schema as the AngularCLI.
In AngularCLI, the property to change the style extension on the **application** schematic is `style`, **not** `styleext`.

[Let's take a look](https://github.com/angular/angular-cli/blob/7d130630a970ea37107555e0c7ae055df23dc722/packages/schematics/angular/application/schema.json#L54).