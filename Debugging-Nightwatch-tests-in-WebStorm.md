You can setup Nightwatch to debug through WebStorm IDE. Here's how to do this:

### Create New Configuration
1. Click Run in the main toolbar
2. Edit Configurations
3. On the top left of the Run/Debug Configurations dialog, click the + sign.
4. Choose Node.js
5. Name the new configuration "Nightwatch"
6. WebStorm should detect your node interpreter (probably in /usr/local/bin/node)
7. Under "JavaScript file" enter node_modules/nightwatch/bin/runner.js
8. Under "Application parameters" enter the config switch with the path to your nightwatch.json, e.g. "--config tests/integration/nightwatch.json"
9. Click Apply.

### Run Tests
1. Click Run
2. Debug "Nightwatch"


Following these instructions gives:
```
/usr/local/bin/node node_modules/nightwatch/bin/runner.js --config test/e2e/nightwatch/nightwatch.json
Error: Cannot find module 'lodash._basecopy'
    at Function.Module._resolveFilename (module.js:336:15)
    at Function.Module._load (module.js:278:25)
    at Module.require (module.js:365:17)
    at require (module.js:384:17)
    at Object.<anonymous> (/node_modules/lodash.clone/node_modules/lodash._baseclone/node_modules/lodash._baseassign/index.js:9:16)
    at Module._compile (module.js:460:26)
    at Object.Module._extensions..js (module.js:478:10)
    at Module.load (module.js:355:32)
    at Function.Module._load (module.js:310:12)
    at Module.require (module.js:365:17)
ERROR There was an error while starting the test runner:



Process finished with exit code 2
```
not sure when this will be fixed