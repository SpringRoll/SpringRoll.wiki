The Captions module provides a standard way for playing back captions within your Application. The captions are relatively simple and work both with CreateJS and Pixi Text field objects.

## Installing

In order to use the Captions module, make sure to include the module's JavaScript file within the `<head>` tag of your HTML file. The module needs to be included _after_ the core.

```html
<script src="bower_components/preloadjs/lib/preloadjs.min.js"></script>
<script src="bower_components/cloudkid-framework/dist/core.min.js"></script>
<script src="bower_components/cloudkid-framework/dist/modules/captions.min.js"></script>
```

## Usage

Creating a caption is pretty straightforward. Captions will work with both createjs

```js
var dictionary = {
	"Alias1": [{
		"start":0, 
		"end":2000, 
		"content":"Ohh that looks awesome!"
	}],
	"Alias2": [{
		"start":0, 
		"end":2000, 
		"content":"Love it, absolutely love it!"
	},{
		"start":2100,
		"end": 4500,
		"content":"Alright, let's do it again!"
	}]
};

// Create a next text field for your renderer
var field = new createjs.Text("", "bold 18px Helvetica, sans-serif", "#000000");

// Create the captions object
var captions = new cloudkid.Captions(dictionary, field);
captions.play("Alias1");

// Provide the update to captions
Application.intance.on('update', captions.update.bind(captions));
```

##Methods

###Caption(dictionary[, field])
Constructor for creating a new Captions object.

**Parameters**
* **dictionary** _object_ The captions dictionary object. 
* **field** _createjs.Text|PIXI.Text|PIXI.BitmapText|string|DOMElement_ (optional) the text field to output the caption to. This supports different text field objects include DOM elements. If a string is set as the field parameter, then that should be the id attribute of a DOMElement.

**Example**

Here's an example if a DOMElement was going to display the captions. 

```html
<div id="captions"></div>
```
```js
var captions = new Captions(dictionary, "captions");
```

###play(alias[, callback])
Play a caption by alias.

**Parameters**
* **alias** _string_ The alias of the caption to play.
* **callback** _function_ (optional) The callback function to call when finished playing.

###stop()
Stop the current caption from playing. 

###update(progress)
Function to update the amount of time elapsed for the caption playback. Call this to advance the caption by a given amount of time.

**Parameters**
* **progress** _int_ The time elapsed since the last frame update in milliseconds (See Application's update event)

###setDictionary(dictionary)
Sets the dictionary object to use for captions. This overrides the current dictionary, if present.

**Parameters**
* **dictionary** _object_ The dictionary object to use for captions.

###hasCaption(alias)

Returns if there is a caption under that alias or not.
**Parameters**
* **alias** _string_ The alias to check against. 

**Return** _boolean_ Whether the caption was found or not


###getFullCaption(alias, [separator=''])

A utility function for getting the full text of a caption by alias this can be useful for debugging purposes.

**Parameters**
* **alias** _string_ The alias to check against. 
* **separator** _string_ (optional) The separation between each line.

###setMuteAll(muteAll) _static_
Mute all of the captions objects at once. 

**Parameters**
* **muteAll** _boolean_ Whether to mute (true) or unmute (false)

###getMuteAll() _static_
If the captions are all currently muted.

**Return** _boolean_ Whether all captions are muted or not.