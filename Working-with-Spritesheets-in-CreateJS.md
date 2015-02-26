The CreateJS Display module contains several classes to make it easier to use spritesheets/texture atlases.

## BitmapUtils

The [BitmapUtils class](http://springroll.github.io/SpringRoll/classes/springroll.createjs.BitmapUtils.html) contains static methods to allow spritesheets or scaled images to be used with your CreateJS animations that have been published from Flash. The primary method for this is BitmapUtils.loadSpriteSheet():

```js
//JSON data, from TexturePacker's JSON Hash format or Flash's JSON format, for example
var spritesheetData;
//The spritesheet image
var spritesheetImage;
//Have BitmapUtils disseminate each frame to lib so that they can be used as normal images by animations
springroll.createjs.BitmapUtils.loadSpriteSheet(spritesheetData.frames, spritesheetImage);
```

BitmapUtils.loadSpriteSheet() replaces Bitmap definitions in the global _lib_ object with a Container that holds a Bitmap representing just the sprite for the image, so that an animation published from Flash can't tell the difference. This needs to happen after the javascript for the animation has been added to the page, but before the animation has been instantiated.

## BitmapMovieClip
The [BitmapMovieClip class](http://springroll.github.io/SpringRoll/classes/springroll.createjs.BitmapMovieClip.html) is an analog of MovieClip that uses a spritesheet for all art.

```js
//JSON data, from TexturePacker's JSON Hash format or Flash's JSON format, for example
var spritesheetData;
//The spritesheet image
var spritesheetImage;
//JSON data describing the movieclip, as described by the BitmapMovieClip docs or exported by
//"tools/Export BitmapMovieClip.jsfl"
var movieclipData;
//create a TextureAtlas so that BitmapMovieClip can pull data from it.
var textureAtlas = new springroll.createjs.TextureAtlas(spritesheetImage, spritesheetData);
//create a BitmapMovieClip.
var clip = new springroll.createjs.BitmapMovieClip(textureAtlas, movieclipData);
```

BitmapMovieClips use the TextureAtlas class to allow you greater control over how much art is contained in a spritesheet, as well as allowing you to have multiple BitmapMovieClips stored in one TextureAtlas with less duplication of spritesheet parsing.

To assist in the creation of BitmapMovieClips, there is a [JSFL script](https://github.com/SpringRoll/SpringRoll/blob/master/tools/Export%20BitmapMovieClip.jsfl) that will export both the BitmapMovieClip data and a spritesheet for that movieclip directly from Flash. The script will also scale your movieclip for you, if you need to make a lower or higher resolution version.
