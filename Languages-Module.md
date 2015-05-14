The Languages Module provides assistance in managing language specific assets.

## Dependencies

* **[Core Module](https://github.com/SpringRoll/SpringRoll/wiki/Core-Module)** 

## Installing

In order to use the Languages Module, make sure to include the module's JavaScript file within the `<head>` tag of your HTML file. The module needs to be included _after_ the core.

```html
<script src="bower_components/springroll/dist/core.min.js"></script>
<script src="bower_components/springroll/dist/modules/languages.min.js"></script>
```

## Usage

```js

// Reference to your app (should already be created)
var app = new springroll.Application();

// Load up or create the locale configuration data
var config = {
	"default":"en",
	"replace":"%LANG%",
	"languages":[
		"en",
		"es",
		"en-gb"
	]
};

app.on('init', function()
{
	// Create the Language object
	this.setConfig(config);

	// Set the language, if desired (already set to the browser preferences)
	this.languages.setLanguage("es");

	// load an asset - the replace value will be replaced with the current locale id
	this.loader.load("assets/%LANG%/myImage.png");
});

```

When setting the language, you can use a single locale id, or an array of locale ids in order of preference. Language will check each id to see if the configuration says it is supported, and will also check to see if a general version of a language is supported if a specific dialect is not.

```js
// This will set the language to "es", as a fallback from "es-mx"
this.languages.setLanguage(["es-mx", "en-gb"]);
```

If no requested language is supported, the default will be used, as specified in the configuration data.