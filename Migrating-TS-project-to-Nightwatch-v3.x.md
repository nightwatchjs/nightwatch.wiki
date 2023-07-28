To migrate your existing TS project to Nightwatch v3.1, follow the below steps:

* Run `npm i -D nightwatch@3`
* Remove all webdriver packages: `npm un -D chromedriver geckodriver` (these are now automatically handled in Nightwatch)
* Remove `@types/nightwatch` package: `npm un -D @types/nightwatch`
* Delete the `nightwatch/tsconfig.json` file (if you have had made some changes to this file by yourself, then make sure to save this file somewhere else before deleting and matching it with the newly generated `nightwatch/tsconfig.json` file)

Now, run `npm init nightwatch@latest` in your project (with `TypeScript / default` configuration) and complete the setup (do not overwrite your existing `nightwatch.conf.js` file).

The above command should:
* generate a new `nightwatch/tsconfig.json` file, which you can match with the older version (if you had made some changes to that) and add the required configs back if your tests do not work as before without those configs.
* generate a new Nightwatch config file, which you can safely delete/ignore, or make updates to your existing `nightwatch.conf.js` file based on that.
* install a new package `@swc/core` which is used by `ts-node` for faster TS-JS transpiles.

