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