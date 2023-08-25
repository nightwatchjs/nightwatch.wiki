Plugins are a great way to extend the base functionality of Nightwatch by adding your own custom commands and assertions, and then distributing it through NPM.

And it's possible that the plugin you create might also find its audience with projects written in TypeScript. So, it's best to also ship the types for your plugins, no matter whether your plugin is written in JS or TS.

To do that, follow the below steps:
* Create a `types/nightwatch.d.ts` file in the root of your plugin project, and mention the types as follows:

  ```ts
  // types/nightwatch.d.ts
  import 'nightwatch';

  declare module 'nightwatch' {
    interface NightwatchCustomCommands {
      myCustomCommand(): Awaitable<NightwatchAPI, unknown>;  // to be available as `browser.myCustomCommand()`
      myNamespace: {
        customCommand2(): Awaitable<NightwatchAPI, unknown>;  // to be available as `browser.myNamespace.customCommand2()`
      }
    }

    interface NightwatchCustomAssertions {
      myCustomAssertion(): Awaitable<NightwatchAPI, unknown>;  // to be available as `browser.myCustomAssertion()`
    }
  }
  ```

  Replace the `unknown` type above with the type of the result your command or assertion returns on doing `await`.

* In `package.json` file, add a "types" property which directs to the location of the declaration file created above:

  ```json
  "types": "./types/nightwatch.d.ts"
  ```


## Using the types shipped by a Nightwatch Plugin

To use the types that are shipped by a Nightwatch plugin you are using in your project, there are three ways:

1. Add `"types"` property to the root `tsconfig.json` file in your project, under `"compilerOptions"`:

   ```json
   "compilerOptions": {
     "types": ["plugin-name"]
   }
   ```

2. If you have created a `nightwatch.d.ts` file in your project (for adding types for custom-commands or page-objects), just import all the Nightwatch plugins you are using at the top of that file and you won't need to edit `types` property in `tsconfig.json`.

   For ex., if you are using `@nightwatch/apitesting` plugin, just add a `import '@nightwatch/apitesting';` statement at the top of your `nightwatch.d.ts` file and you should be good to go.

3. If you don't want to do any of the above steps, just add a `import 'nightwatch-plugin-name';` statement at the top of the test where you are using the plugin, and the types should get imported automatically for that plugin.

## FAQs

#### 1. The plugin I am using does not ship types, what to do?

In that case, you can either contribute to the plugin by creating a pull request or define the types for that plugin in your own project by creating a `types/nightwatch.d.ts` file as shown at the top of this doc in your project.

You just need to create the `types/nightwatch.d.ts` file and don't need to add the `types` property to `package.json`. If the types still don't work, you can follow the additional steps as discussed in [Page objects with Nightwatch v3 (TypeScript)](https://github.com/nightwatchjs/nightwatch/wiki/Page-objects-with-Nightwatch-v3-(TypeScript)) wiki in the point `2.` just above the FAQs.