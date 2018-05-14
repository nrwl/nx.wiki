Folks often ask if they need to use Nx or Angular CLI. 

Since Nx is an extension to the Angular CLI, the right question to ask is: "Should I use Angular CLI with Nx or without?" This is why you should consider using Angular CLI with Nx:


With Angular CLI 6 you can add different types of projects to a single workspace (by default you can add applications and libraries). This is great, but is not sufficient to enable the monorepo-style development. Nx adds an extra layer of tooling to make this possible.

## Analyzing and Visualizing the Dependency Graph

To be able to support the monorepo-style development, the tools must know how different projects in your workspace depend on each other. Nx uses advanced code analysis to build this dependency graph.

![workspace](https://cdn-images-1.medium.com/max/2000/0*qUQs1Mqkb60vEeLb.)

You can visualize it by running `yarn dep-graph`.

![dep-graph](https://cdn-images-1.medium.com/max/1600/0*up3bsWfmFE9iAuPh.)

You can also visualize what is affected by your change, by running `yarn affected:dep-graph`.

![affected:dep-graph](https://cdn-images-1.medium.com/max/1600/0*OEYYskZdKJ-KRDJ0.)

## Imposing Constraints on the Dependency Graph

If you partition your code into well-defined cohesive units, even a small organization will end up with a dozen apps and dozens or hundreds of libs. If all of them can depend on each other freely, the chaos will ensue and the workspace will become unmanageable.

To help with that Nx uses code analyses to make sure projects can only depend on each other's well-defined public API. It also allows you to declaratively impose constraints on how projects can depend on each other.

Enterprise development teams love this capability to constrain library dependencies. With it developers can define which projects are team-specific and which are shared.

For instance, with this configuration, when we import private client code from the admin part of our repo, we will get an error.

```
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
          "sourceTag": "admin", 
          "onlyDependOnLibsWithTags": ["shared", "admin" ] 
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
![lint-error](https://cdn-images-1.medium.com/max/2000/0*Ktbp7zTgDOXUF2Fo.)

With dependency constraints, another team won't create a dependency on your internal library. You can define which projects contain components, NgRx code, and features, so you, for instance, can disallow projects containing presentational UI components from depending on NgRx. You can define which projects are experimental and which are stable, so stable applications cannot depend on experimental projects etc.

## Rebuilding and Retesting What is Affected

To be productive in a monorepo, you need to be able to check that your change is safe, and rebuilding and retesting everything on every change won't scale. Nx uses code analysis to determine what needs to be rebuild and retested.

```
yarn affected:build - base=master - head=HEAD # reruns build for all the projects affected by a PR
yarn affected:test - base=master - head=HEAD # reruns unit tests for all the projects affected by a PR
yarn affected:e2e - base=master - head=HEAD # reruns e2e tests for all the projects affected by a PR
```
![affected:test](https://cdn-images-1.medium.com/max/2000/0*yp4F7VpTTxyh72Tx.)


Nx will topologically sort the projects, and will run what it can in parallel. You can also retest a project with all its direct and indirect dependencies, like this: `ng test - project=myapp - with-deps`.

## Enforcing Best Practices

In addition to the monorepo capabilities, Nx helps organizations enforce best practices. Some of the those practices are already well-established in the Angular community.

For instance, most non-trivial Angular projects use NgRx, so Nx comes with a set of built-in code generators and runtime libraries to make sure your applications' state management is consistent.

Just run `ng g ngrx accounts - module=lib/data-access/data-access.module.ts` to set everything up.

Some, however, are specific to your organization. But Nx can help with those as well. Say, for example, we want to promote a pattern of encapsulating NgRx-related code into data-access libraries. This is how easy it is to do it with Nx.

Start by generating a new workspace schematic.
![workspace-specific schematic](https://cdn-images-1.medium.com/max/2000/0*ebJkV4BY4P02Lf3a.)

Then, provide the implementation.
![workspace-specific schematic impl](https://cdn-images-1.medium.com/max/2000/0*Sx9SRzIYLedhUDvh.)

Finally, invoke it to generate a new data-access lib.
![generate a new data-access lib](https://cdn-images-1.medium.com/max/2000/0*rTHzCEnnTkf4Si09.)

All of these make teams using Nx so productive. **Nx gives a very rich monorepo-style development experience on top of the Angular CLI.**