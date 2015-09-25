The VOPlayer class lives within the Sound Module and uses the [Sound Class](https://github.com/SpringRoll/SpringRoll/wiki/Sound-Class) (and optionally the [Captions Module](https://github.com/SpringRoll/SpringRoll/wiki/Captions-Module)) to play voice-over audio. This is great for paying instructions.

## Usage

```js
var app = new springroll.Application();

app.on('init', function()
{
	// voPlayer is ready when the application inits
	this.voPlayer.play('IntroLine', function(){
		// Line is finished
	});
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
var startAnimation = function()
{
	// Show the sandwich on stage!
};
// Great for creating dynamic/templated audio
app.voPlayer.play([
	'WouldYouLike',
	400, 
	'Sandwich',
	startAnimation, 
	'ForLunch'
]);
```

## API Documentation

To see the full list of methods available to `springroll.VOPlayer` please see the full [documentation](https://springroll.github.io/SpringRoll/docs/classes/springroll.VOPlayer.html).