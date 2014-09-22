Loader is a singleton for interacting with CreateJS's [PreloadJS](https://github.com/CreateJS/PreloadJS). Some of the features of Loader include, browser cache control, priority queuing and setting simultaneous maximum downloads. Loader is included in the Core Module and accessible from the namespace `cloudkid.Loader`.

## Usage

```js
Loader.instance.load("assets/config.json", function(result){
	// Result returned!
});
```

## Methods

###load(url, callback, [updateCallback, priority])

> ####Parameters
> * url _string_ The relative (recommended), root-relative or absolute path to an asset to load.
> * callback _function_ The path 

## Properties

### maxSimultaneousLoads

* Type: int
* Default: 2

The maximum number of simultaneous loads that can happen at the same time. 
