### Getting started

As of Safari 10, if you have Safari installed the `safaridriver` will be installed in your OS too, nothing extra to install. Support for the legacy `safaridriver` has been removed in recent versions of Selenium, tracked [here][2].

In previous versions after Selenium 2.45.0, the SafariDriver acts as an extension to the Safari browser which can be downloaded [here][1]. The name is 'SafariDriver.safariextz', download the one from the version folder that matches the version of Selenium you're using. 

Now, open Safari and from the File menu choose `Open File` and point Safari to the SafariDriver extension package you just downloaded. Make sure it's enabled (should be by default).

You can now use Safari as you would any other browser; just set the `browserName` to `safari` in your `desiredCapabilities`, e.g.:

```json
"desiredCapabilities" : {
  "browserName" : "safari",
  "javascriptEnabled" : true,
  "acceptSslCerts" : true
}
```

### Safari specific capabilities
See the [DesiredCapabilities](https://github.com/SeleniumHQ/selenium/wiki/DesiredCapabilities) page over at the Selenium Project for [Safari](https://github.com/SeleniumHQ/selenium/wiki/DesiredCapabilities#safari-specific) specific capability options.

### Safari Driver
More info about the Safari Driver can be found on the [SafariDriver office page](https://github.com/SeleniumHQ/selenium/wiki/SafariDriver).

[1]: http://selenium-release.storage.googleapis.com/index.html
[2]: https://github.com/SeleniumHQ/selenium/issues/2725