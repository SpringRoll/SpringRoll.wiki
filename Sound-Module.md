The Sound module is build on [CreateJS's](http://createjs.com) [SoundJS](http://www.createjs.com/#!/SoundJS) which provides the ability to play low-latency audio using the [Web Audio API](https://webaudio.github.io/web-audio-api/) (with a convenient Flash-fallback). This modules reduces the setup needed, takes care of feature detecting and provides important missing features from SoundJS (for instance, the concept of sound "contexts", or groups, to make it much easier to pause or mute all music, sound effects or voice over audio). 

## Features

* Singleton (`cloudkid.Sound.instance`) to manage all sound output
* Provides sound-grouping, a.k.a. sound "contexts", for muting and pausing groups of sounds
* Easily configurable, but with defaults for WebAudio with Flash fallback

## Dependencies

* **[SoundJS](https://github.com/CreateJS/SoundJS)** The core sound playback if provided by CreateJS's SoundJS. This library contains the WebAudio and Flash playback functionality. It is required. 
* **[PreloadJS](https://github.com/CreateJS/PreloadJS)** PreloadJS is require to dynamically load sounds. 

## Installing

In order to use the Sound module, make sure to include the module's JavaScript file within the `<head>` tag of your HTML file. The module needs to be included _after_ the core. Also, SoundJS and SoundJS's FlashPlugin (if your game plans on providing a Flash fallback **strongly recommended**) will need to be included as well.

```html
<script src="bower_components/preloadjs/lib/preloadjs.min.js"></script>
<script src="bower_components/soundjs/lib/soundjs.min.js"></script>
<script src="bower_components/soundjs/lib/flashplugin.min.js"></script>
<script src="bower_components/cloudkid-framework/dist/core.min.js"></script>
<script src="bower_components/cloudkid-framework/dist/modules/sound.min.js"></script>
```

## Usage

### Initializing

The Sound module is a singleton and is globally available throughout your application. After initialize this object, it is accessible through `cloudkid.Sound.instance`. 

```js
cloudkid.Sound.init({
	// The path to the flashplugin.swf that
	// comes with SoundJS, this provides the
	// Web Audio API fallback support on
	// browsers such as Internet Explorer
	swfPath: 'js/vendor/soundjs/lib/', // default is 'assets/swfs/'
	ready: function() {
		// Sound is ready to use!
	}
});
// Ord alternately, with no options
cloudkid.Sound.init(function(){
	// Sound is ready to use!
});
```

### Loading Sounds

Before sounds can be played, the Sound module needs know they exist. The `cloudkid.Sound` class has a method called `loadConfig` to add a manifest of sound definitions. See this example:

```js
cloudkid.Sound.loadConfig({
	context: "sfx",
	path: "sounds/sfx/",
	soundManifest: [
		{id: "Water", src:"water-sound", volume:0.5},
		{id: "Crash", src:"crash-sound"},
		"Bang" // equivalent to {id: "Bang", src:"Bang", volume:1, loop:false}
	]
});

// Sound can now be played!
cloudkid.Sound.instance.play("Crash");
```

**Configuration Properties**

* **context** _string_ The user-defined sound group to add the sounds to. The context can be used to call `setContextMute`, `setContextVolume`, etc to control all sounds within the context. 
* **path** _string_ The relative folder-path to the audio files. If a `basePath` is defined on the `cloudkid.Application` instance, this is automatically prepended to this path.
* **soundManifest** _array_ The collection of sound definition resources (either an object or a string).

**Sound Definition Properties**

* **id** _string_ The alias for the sound. The alias is how a sound is played, stopped, muted, loaded, etc. 
* **src** _string_ The base file name.
* **volume** _number (default:1)_ The default volume from 0 to 1.
* **loop** _boolean (default:false)_ The optional looping property, useful for music or other sounds that loop.

### Preloading Sounds

If a sound is played via `cloudkid.Sound.instance.play(alias)` and the audio file has not been loaded, it will automatically load and stream the sound. Lazy loading audio is not desirable in many situation, so the audio files will need to be preloaded before they're played. 

```js
cloudkid.Sound.instance.preload(["Water", "Crash", "Bang"], function(){
	// The sound aliases are ready to use!
});
```

### Playing Sounds

The `play()` method is the best way to to play a sound by alias. There are a number of additional options that are provided to control the playback of sounds.

```js
cloudkid.Sound.instance.play("Crash", {
	complete: function(){ 
		// Finished playing "Crash"
	}
});
```

**Playing Options**

* **complete** _function (default:null)_ The optional function to call when the sound is done.
* **start** _function (default:null)_ The optional function to call when the sound has started playing.
* **interrupt** _boolean (default:false)_ If the sound should interrupt previous sounds (SoundJS parameter)
* **delay** _number (default:0)_ The delay to play the sound at in milliseconds(SoundJS parameter)
* **offset** _number (default:0)_ The offset into the sound to play in milliseconds(SoundJS parameter)
* **loop** _int (default: 0)_ How many times the sound should loop. Use -1 (or true) for infinite loops (SoundJS parameter). Default is no looping.
* **volume** _number (default:null)_ The volume to play the sound at (0 to 1). Omit to use the default for the sound.
* **pan** _number (default:0)_ The panning to start the sound at (-1 to 1). Default is centered (0).

## API Documentation

To see the full list of methods available to `cloudkid.Sound` please see the full [documentation](https://cloudkidstudio.github.io/CloudKidFramework/classes/Sound.html).