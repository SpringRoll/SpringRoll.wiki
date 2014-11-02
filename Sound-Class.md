The Sound module is a singleton and is globally available throughout your application. After initialize this object, it is accessible through `springroll.Sound.instance`. 

## Setup

Using the `Sound.init(options)` setup:
```js
springroll.Sound.init({
	// The path to the flashplugin.swf that
	// comes with SoundJS, this provides the
	// Web Audio API fallback support on
	// browsers such as Internet Explorer
	swfPath: 'js/vendor/soundjs/lib/',
	ready: function() {
		// Sound is ready to use!
	}
});
```
Or alternately, with no options `Sound.init(readyCallback)`:
```js
springroll.Sound.init(function(){
	// Sound is ready to use!
});
```

### options.swfPath

* Type: string
* Default: 'assets/swfs/'

The relative, absolute or root-relative path to the **flashplugin.swf** provided with PreloadJS. This provides the Flash-fallback support for web browsers that do not support WebAudio such as Internet Explorer. 

### options.types

* Type: array
* Default: ['ogg', 'mp3']

The priority list of file types to load. For example with the default settings, the browser will try to use the OGG audio format. If it is not supported, the browser will fallback to using MP3. 

### options.ready

* Type: function
* Default: null

The callback function when the Sound class has been fully initialized.

### options.plugins

* Type: array
* Default: [createjs.WebAudioPlugin, createjs.FlashPlugin]

The priority list of plugins for SoundJS to use. For example with the default settings, the browser will attempt to use the WebAudioPlugin if it is support. If it is not supported, the browser will fallback to using FlashPlugin. 

## Loading Sounds

Before sounds can be played, the Sound module needs know they exist. The `springroll.Sound` class has a method called `loadConfig` to add a manifest of sound definitions. See this example:

```js
springroll.Sound.instance.loadConfig({
	context: "sfx",
	path: "sounds/sfx/",
	soundManifest: [
		{id: "Water", src:"water-sound", volume:0.5},
		{id: "Crash", src:"crash-sound"},
		"Bang" // equivalent to {id: "Bang", src:"Bang", volume:1, loop:false}
	]
});

// Sound can now be played!
springroll.Sound.instance.play("Crash");
```

**Configuration Properties**

* **context** _string_ The user-defined sound group to add the sounds to. The context can be used to call `setContextMute`, `setContextVolume`, etc to control all sounds within the context. 
* **path** _string_ The relative folder-path to the audio files. If a `basePath` is defined on the `springroll.Application` instance, this is automatically prepended to this path.
* **soundManifest** _array_ The collection of sound definition resources (either an object or a string).

**Sound Definition Properties**

* **id** _string_ The alias for the sound. The alias is how a sound is played, stopped, muted, loaded, etc. 
* **src** _string_ The base file name.
* **volume** _number (default:1)_ The default volume from 0 to 1.
* **loop** _boolean (default:false)_ The optional looping property, useful for music or other sounds that loop.

## Preloading Sounds

If a sound is played via `springroll.Sound.instance.play(alias)` and the audio file has not been loaded, it will automatically load and play the sound. Lazy loading audio is not desirable in many situations, so the audio files should be preloaded before they're played when possible.

```js
// no optional dependencies used
springroll.Sound.instance.preloadSound("water", function() {
	// water sound is ready to go!
});
```

```js
// uses the Tasks module
springroll.Sound.instance.preload(["Water", "Crash", "Bang"], function(){
	// The sound aliases are ready to use!
});
```

```js
// uses the Tasks module
var tasks = [];
tasks.push(new springroll.SoundListTask("preloading my sounds", ["Water", "Crash", "Bang"], function(){
	// The sound aliases are ready to use!
}));
springroll.TaskManager.process(tasks, function(){
	// All preloading tasks complete!
});
```

## Playing Sounds

The `play()` method is the best way to to play a sound by alias. There are a number of additional options that are provided to control the playback of sounds.

```js
springroll.Sound.instance.play("Crash", {
	complete: function(){ 
		// Finished playing "Crash"
	}
});
```

**Playing Options**

* **complete** _function (default:null)_ The optional function to call when the sound is done.
* **start** _function (default:null)_ The optional function to call when the sound has started playing.
* **interrupt** _boolean (default:false)_ If the sound should interrupt previous sounds
* **delay** _number (default:0)_ The delay to play the sound at in milliseconds
* **offset** _number (default:0)_ The offset into the sound to play in milliseconds
* **loop** _int (default: 0)_ How many times the sound should loop. Use -1 (or true) for infinite loops. Default is no looping.
* **volume** _number (default:null)_ The volume to play the sound at (0 to 1). Omit to use the default specified in the sound manifest for the sound.
* **pan** _number (default:0)_ The panning to start the sound at (-1 to 1). Default is centered (0).

## API Documentation

To see the full list of methods available to `springroll.Sound` please see the full [documentation](https://springroll.github.io/SpringRoll/classes/springroll.Sound.html).