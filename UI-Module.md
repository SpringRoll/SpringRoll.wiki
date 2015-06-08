The Interface module provides a standard way handling the initial sizing and resize of your Application. The module allows for creating responsive and scalable game interfaces and consists of mainly one class: **UIScaler**. 

## Dependencies

* **[Core Module](https://github.com/SpringRoll/SpringRoll/wiki/Core-Module)** 
* **[EaselJS Display Module](https://github.com/SpringRoll/SpringRoll/wiki/EaselJS-Display-Module)** or **[PIXI Display Module](https://github.com/SpringRoll/SpringRoll/wiki/PIXI-Display-Module)**

## Installing

In order to use the UI Module, make sure to include the module's JavaScript file within the **springroll.json** project file. The module needs to be included _after_ the core.

```js
"libraries": [
	"components/springroll/dist/core.min.js",
	"components/springroll/dist/modules/easeljs-display.min.js", // or pixi-display
	"components/springroll/dist/modules/ui.min.js"
],
"librariesDebug": [
	"components/springroll/dist/core.js",
	"components/springroll/dist/modules/easeljs-display.js", // or pixi-display
	"components/springroll/dist/modules/ui.js"
]
```

## Usage

It is recommended when designing your game to plan for the smallest aspect ratio the game will be display and to allow the interface to work at a maximum aspect ratio. This will create a title-safe area for your game. For instance, if the minimum aspect ratio is 1.333 (iPad resolution 1024x768) and the max is 2.0 (widescreen Android), then you'd want to design your backgrounds and gameplay to accommodate a max size of 1536x768.

```
+----------+----------------------------------------+----------*
|          |                                        |          |
|          |                                        |          |
|          |                                        |          |
|          |                                        |          |
|          |              Title-safe                |          |
|          |              1024 x 768                |          |
|          |                                        |          |
|          |                                        |          |
|          |                                        |          |
+----------+----------------------------------------+----------*
       ^---------- Non-title-safe 1536 x 768 ------------^
```

Here's how to setup the UIScaler to automatically resize elements to fit a range of aspect ratios between 1.333 and 2.0.

```js
var scaling = {
	playButton : {
		x : 10,
		y : 10,
		align: 'top-left',
		minScale: 0.6,
		maxScale: 1.2 
	},
	closeButton : {
		x : 660,
		y : 10,
		align: 'top-right',
		titleSafe: true
	}
};

// The original designed size of the art
var scalingSize = { 
	width: 1024,
	height: 768,
	maxWidth: 1536
};

var app = new springroll.Application();

app.on('init', function()
{
	// Add the UI elements first
	//this.playButton = new Button();
	//this.closeButton = new Button();

	// Create the scaling
	this.scaling.size = scalingSize;
	this.scaling.addItems(this, scaling);
});
```