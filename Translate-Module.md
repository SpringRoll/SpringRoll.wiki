The Translate module provides assistance in managing language specific assets.

## Dependencies

* **[Core Module](https://github.com/SpringRoll/SpringRoll/wiki/Core-Module)** 

## Installing

In order to use the Translate module, make sure to include the module's JavaScript file within the `<head>` tag of your HTML file. The module needs to be included _after_ the core.

```html
<script src="bower_components/springroll/dist/core.min.js"></script>
<script src="bower_components/springroll/dist/modules/translate.min.js"></script>
```

## Usage

Creating the Language singleton is easy, and just requires one configuration object. Language modifies all urls that are prepared using the CacheManager attached to Loader, including sounds through springroll.Sound.

```js
// Load up or create the locale configuration data
var config = {
	"default":"en",
	"replace":"%LANG%",
	"languages":{
		"en":{
			"name":"English"
		},
		"es":{
			"name":"Español"
		},
		"en-gb":{
			"name":"English (Great Britain)"
		}
	}
};

// Create the Language object
var language = new springroll.Language(config);

// Set the language, if desired (already set to the browser preferences)
springroll.Language.instance.setLanguage("es");

// load an asset - the replace value will be replaced with the current locale id
springroll.Loader.instance.load("assets/%LANG%/myImage.png");
```

When setting the language, you can use a single locale id, or an array of locale ids in order of preference. Language will check each id to see if the configuration says it is supported, and will also check to see if a general version of a language is supported if a specific dialect is not.

```js
// This will set the language to "es", as a fallback from "es-mx"
springroll.Language.instance.setLanguage(["es-mx", "en-gb"]);
```

If no requested language is supported, the default will be used, as specified in the configuration data when creating the Language singleton.