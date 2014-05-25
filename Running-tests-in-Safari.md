## Running tests in Safari

Starting with Selenium 2.30.0, the SafariDriver comes bundled with the Selenium server. There's no need for any extra setup, just set the `browserName` to `safari` in your `desiredCapabilities`, e.g.:

```json
"desiredCapabilities" : {
  "browserName" : "safari",
  "javascriptEnabled" : true,
  "acceptSslCerts" : true
}
```

### Safari specific capabilities
See the [DesiredCapabilities](https://code.google.com/p/selenium/wiki/DesiredCapabilities) page over at the Selenium Project for [Safari](https://code.google.com/p/selenium/wiki/DesiredCapabilities#Safari_specific) specific capability options.

### Safari Driver
More info about the Safari Driver can be found on the [SafariDriver office page](https://code.google.com/p/selenium/wiki/SafariDriver).
