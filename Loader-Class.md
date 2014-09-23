Loader is a singleton for interacting with CreateJS's [PreloadJS](https://github.com/CreateJS/PreloadJS). Some of the features of Loader include, browser cache control, priority queuing and setting simultaneous maximum downloads. Loader is included in the Core Module and accessible from the namespace `cloudkid.Loader`.

## Usage

```js
Loader.instance.load("assets/config.json", function(result){
	// Result returned as a LoaderResult
	var json = result.content; // the load contents
});
```

## Methods

###load(url, callback, [updateCallback[, priority=0]])

**Parameters**
* **url** _string_ The relative (recommended), root-relative or absolute path to an asset to load.
* **callback** _function_ The callback function when the load completes.
* **updateCallback** _function_ (optional) The callback function on load progress updates. Passes 0-1 as the only parameter.
* **priority** _int_ (optional) The load priority, generally low is -1, normal is 0 (default) and 1 is high.

## Properties

### maxSimultaneousLoads

* Type: int
* Default: 2

The maximum number of simultaneous loads that can happen at the same time. 
