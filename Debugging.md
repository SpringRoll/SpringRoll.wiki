
## Remote Debugging

Remote debugging allows the developer to send console logs over a network on internet connection. While modern versions of browsers now support [remote debugging over a USB cable](http://developer.telerik.com/featured/a-concise-guide-to-remote-debugging-on-ios-android-and-windows-phone/), there are some scenarios where either the desktop or device don't support debugging this way, such as early versions of the Android stock browser.

To use remote debugging without USB, you'll need to install and launch **[SpringRoll Studio](https://github.com/SpringRoll/SpringRollStudio/releases)** on the computer that will receive your logs. Please download the appropriate binary for your platform. 

Both the device you're debugging on and the computer with SpringRoll Studio installed need to be on the same local area network.

Make sure that [debug](https://github.com/CloudKidStudio/CloudKidFramework/wiki/Application-Class#optionsdebug) and [debugRemote](https://github.com/CloudKidStudio/CloudKidFramework/wiki/Application-Class#optionsdebugremote) are set as Application options when your application is created. For instance:

```js
var app = new Application({
	debug: true,
	debugRemote: '192.168.1.2' // either IP address or host name (e.g. "localhost")
});
```

Now whenever logs are sent with the Debug class, they will be outputted to the Remote Trace program inside SpringRoll Studio. 

```js
Debug.log("General trace");
Debug.debug("Debugging trace");
Debug.info("Informational trace");
Debug.warn("Warning trace");
Debug.error("Error or fatal trace");
```

![Remote Trace Preview](https://s3.amazonaws.com/cloudkid/RemoteTrace.png)