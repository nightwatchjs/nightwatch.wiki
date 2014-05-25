Running tests in PhantomJS is possible with the aid of [GhostDriver](https://github.com/detro/ghostdriver).

### Getting started
1. Download latest stable PhantomJS from [**here**](http://phantomjs.org/download.html).

2. Configure the path - set the location to the binary in your `nightwatch.json` in your desiredCapabilities, like so:

```json
"desiredCapabilities" : {
  "browserName" : "phantomjs",
  "javascriptEnabled" : true,
  "acceptSslCerts" : true,
  "phantomjs.binary.path" : "/path/to/phantomjs"
}
```

### More Info
For more info about GhostDriver and specific capabilities please refer to the office [GhostDriver Project](https://github.com/detro/ghostdriver).