Remote debugging allows the developer to send console logs over a network on internet connection. While modern versions of browsers now support [remote debugging over a USB cable](http://developer.telerik.com/featured/a-concise-guide-to-remote-debugging-on-ios-android-and-windows-phone/), there are some scenarios where either the desktop or device don't support debugging this way, such as early versions of the Android stock browser. There are two convenient methods for remote debugging without USB.

## RemoteTrace Method (recommended)

To use remote debugging, you'll need to install and launch **[RemoteTrace](https://github.com/CloudKidStudio/RemoteTrace/releases)** on the computer that will receive your logs. Please download the appropriate binary for your platform. 

Both the device you're debugging on and the computer with RemoteTrace installed need to be on the same local area network. RemoteTrace is the recommended method for remote debugging since logs are sent over the local network and this is much faster than JSConsole. **The debugging device must be able to use [WebSockets](http://caniuse.com/#feat=websockets)**, if it doesn't, then you should use the JSConsole Method.

Make sure that [debug](https://github.com/CloudKidStudio/CloudKidFramework/wiki/Application-Class#optionsdebug) and [debugRemote](https://github.com/CloudKidStudio/CloudKidFramework/wiki/Application-Class#optionsdebugremote) are set as Application options when your application is created. For instance:

```js
var app = new Application({
	debug: true,
	debugRemote: '192.168.1.2' // either IP address or host name (e.g. "localhost")
});
```

Now whenever logs are sent with the Debug class, they will be outputted to the RemoteTrace program. 

```js
Debug.log("General trace");
Debug.debug("Debugging trace");
Debug.info("Informational trace");
Debug.warn("Warning trace");
Debug.error("Error or fatal trace");
```

![RemoteTrace Preview](https://s3.amazonaws.com/cloudkid/RemoteTrace.png)

## JSConsole Method

JSConsole is a handy option too, if your browser doesn't support WebSockets. The core `Debug` class provides support for outputting clean looking logs to JSConsole. Use [this guide](http://jsconsole.com/remote-debugging.html) to setup. Just include the `<script>` that JSConsole gives you and start debugging.