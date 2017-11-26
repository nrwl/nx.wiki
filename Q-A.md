## Why using `https://github.com/nrwl/fix-cli-build` instead of `@angular/cli`

The Angular CLI always supported having multiple applications in the same workspace. What doesn't work creating applications using `ng generate`. This is a PR fixing the issue:
 https://github.com/angular/angular-cli/pull/7777. The `nrwl/fix-cli-build` version of the CLI is the latest master with PR 7777 on top.

Mike and Hans, from the CLI team, have a more generic fix in mind. The original plan was to land it before 1.5 was released. The new plan is to land by the end of December 2017.

Once the CLI team releases a version of the CLI that makes creating new applications using `ng generate` possible, we are going to remove the dependency on `nrwl/fix-cli-build`.