The VOPlayer class lives within the Sound Module and uses the [Sound Class](https://github.com/CloudKidStudio/CloudKidFramework/wiki/Sound-Class) (and optionally the [Captions Module](https://github.com/CloudKidStudio/CloudKidFramework/wiki/Captions-Module)) to play voice-over audio. This is great for paying instructions.

## Usage

```js
var player = new cloudkid.VOPlayer();
player.play('IntroLine', function(){
	// Line is finished
});
```

## Methods

###play(idOrList, [callback, [cancelledCallback]])

**Parameters**
* **idOrList** _array|string_ The alias of the audio file to play or the array of items to play/call in order. Acceptable items in the list include int (millisecond days), audio alias strings, and functions. 
* **callback** _function_ (optional) The callback function when the play completes.
* **cancelledCallback** _function_ (optional) The callback when the stopped is called before the audio is finished playing.

**Example**

In this example a sound "WouldYouLike" is played, followed by 400 milliseconds of silence, then a sound "Sandwich", then a function call, finally the sound "ForLunch";

```js
var player = new cloudkid.VOPlayer();
var startAnimation = function()
{
	// Show the sandwich on stage!
};
player.play(['WouldYouLike', 400, 'Sandwich', startAnimation, 'ForLunch']);
```

###stop()

Stop the audio or playlist from playing.

###unloadSound()

Unloads all audio this VOPlayer has played. If `trackSound` is false, this won't do anything. Please see the `trackSound` class property for more information.

###destroy()

Cleans up the VOPlayer and remove any references, stops any sounds.

## Properties

###captions

* Type: [cloudkid.Captions](https://github.com/CloudKidStudio/CloudKidFramework/wiki/Captions-Module)
* Default: null

The optional reference to the Caption object.

###playing

* Type: boolean

If VOPlayer is currently playing either audio or a timer delay in the playlist.

###trackSound

* Type: boolean
* Default: false

If the VOPlayer should keep a list of all audio it plays for unloading later.