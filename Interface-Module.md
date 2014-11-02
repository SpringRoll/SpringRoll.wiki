The Interface module provides a standard way handling the initial sizing and resize of your Application. The module allows for creating responsive and scalable game interfaces and consists of mainly one class: **UIScaler**. 

## Dependencies

* **[Core Module](https://github.com/SpringRoll/SpringRoll/wiki/Core-Module)** 
* **[CreateJS Display Module](https://github.com/SpringRoll/SpringRoll/wiki/CreateJS-Display-Module)** or **[PIXI Display Module](https://github.com/SpringRoll/SpringRoll/wiki/PIXI-Display-Module)**

## Installing

In order to use the Interface module, make sure to include the module's JavaScript file within the `<head>` tag of your HTML file. The module needs to be included _after_ the core.

```html
<script src="bower_components/springroll/dist/core.min.js"></script>
<script src="bower_components/springroll/dist/modules/display-createjs.min.js"></script>
<!-- <script src="bower_components/springroll/dist/modules/display-pixi.min.js"></script> -->
<script src="bower_components/springroll/dist/modules/interface.min.js"></script>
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
var items = {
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
var designedSize = { 
	width: 1024,
	height: 768,
	maxWidth: 1536
};

var stage = springroll.Application.instance.display.stage;
var scaler = new springroll.UIScaler(stage, designedSize, items);
```