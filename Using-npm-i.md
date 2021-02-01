# Using `npm i` 

When using [npm i](https://docs.npmjs.com/cli/v6/commands/npm-install) make sure that you are in the correct directory for the package installation before running the install command.

* frontend packages should be added from the `/frontend` directory
* backend packages should be added from the `/backend` directory

## Example with Adding a Project Dependency
If you are currently in the root CoC directory and need to add the `prop-types` package to the project dependencies for a frontend component, from the terminal:

1. `cd frontend/`
2. `npm i -S prop-types`

### Related Errors/ESLint rules

[no-extraneous-dependencies / \<package> should be listed in the project's dependencies](https://github.com/benmosher/eslint-plugin-import/blob/v2.22.1/docs/rules/no-extraneous-dependencies.md)