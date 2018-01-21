## Why using `file:.angular-cli.tgz` instead of `@angular/cli` from npm

The Angular CLI always supported having multiple applications in the same workspace. What doesn't work creating applications using `ng generate`. This is a PR fixing the issue:
 https://github.com/angular/angular-cli/pull/7777. The included tar file the latest master with PR 7777 on top.

Mike and Hans, from the CLI team, have a more generic fix in mind. The original plan was to land it before 1.5 was released. T

Once the CLI team releases a version of the CLI that makes creating new applications using `ng generate` possible, we are going to remove the dependency on `file:.angular-cli.tgz`.