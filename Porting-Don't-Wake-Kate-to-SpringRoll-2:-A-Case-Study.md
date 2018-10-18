[Don't Wake Kate](https://pbskids.org/arthur/games/dont-wake-kate) is a SpringRoll game originally developed in Flash and recently ported to SpringRoll version 1. The game has only two scenes and simpler mechanics which makes it a great candidate for a port to SpringRoll v2. Below, I outline the process that I went through to make the port work. Note that the version linked above is the SpringRoll 1 version and _not_ the v2 ported version.

## Refactoring the Build Process

## `grunt-springroll`
`grunt-springroll` is [now deprecated](https://www.npmjs.com/package/grunt-springroll) in favor of more modern build tools, so I began by first replacing the build process with concatenation tasks. In general, the JavaScript tasks in `grunt-springroll` essentially concatenate files in the correct order, and then minify them. I emulated that with a custom script:

```javascript
const fs = require('fs');

const libraries = [
  'file1.js',
  'file2.js',
  // ...
];

var buffer = '';
libraries.forEach(filename => {
  buffer += fs.readFileSync(filename, 'utf8').toString()
});

fs.writeFileSync('deploy/assets/js/libraries.js', buffer);
```

Since the file list was included here, `springroll.json` was no longer needed. Note that the above example omits the distinction between debug and release builds. If needed, that case can be handed with appropriate parsing of `process.argv` or a library like [minimist](https://www.npmjs.com/package/minimist).

Moving forward, this sort of concatenation task will become less of a chore as more libraries (including SpringRoll 2) begin to adopt the ES2015 module pattern.

### Bower
[Bower](https://bower.io/) is also deprecated, so I updated the packages to be pulled in via NPM. I also updated the references in my concatenation script. In order to do so, I had to update the SpringRoll forks of SoundJS, PreloadJS, and EaselJS to have a package.json which would allow them to be consumed via NPM. The newest versions of these libraries are [already npm capable](https://www.npmjs.com/package/createjs), so I would recommend using the non-forked, mainstream versions moving forward.

## SpringRoll 1 Internals

### Rewriting State Management and Loader Chain
SpringRoll 1 had a built-in state management system which no longer exists in SpringRoll 2. So, I patched it by adding a new property to the app state called `scene` which I can set to trigger scene changes. Setting this value calls a listener which performs any loading needed, while also displaying the transition. It'll also call the old lifecycle methods on the existing state classes. Here's an example:

```javascript
app.state.addField('scene', null);
app.state.scene.subscribe(function(newScene, oldScene) {
  springroll.Debugger.log('info', 'Transitioning scene');
  
  // remove the old scene
  if(oldScene && oldScene.exit instanceof Function) {
    oldScene.exit();
    app.stage.removeChild(oldScene);
  }
  
  // show a loader transition
  const transition = new Transition();
  app.stage.addChild(transition);
  
  // load some assets
  const queue = new createjs.LoadQueue();
  const assets = app.config.assets[newScene.name];
  queue.installPlugin(createjs.Sound);
  queue.loadManifest(assets);
  
  // once everything's loaded show the new scene
  queue.on('complete', function() {
    // attach the assets where the scene can access it. Not the best...
    app.assets = app.assets || {};
    assets.forEach(asset => app.assets[asset.id] = queue.getResult(asset.id));

    app.stage.addChild(newScene);
    app.stage.removeChild(transition);
    newScene.enterDone();
  });
});

// once the app's ready, go to the first scene
app.state.ready.subscribe(function() {
  app.state.scene.value = new TitleScene();
});
```

An example usage of this pattern can be seen in the SpringRoll Seed project for [CreateJS](https://github.com/SpringRoll/Springroll-Seed/blob/templates/createjs/src/game.js#L66-L76) and [PIXI](https://github.com/SpringRoll/Springroll-Seed/blob/templates/pixi/src/game.js#L56-L62).

### Rewriting UI Components
SpringRoll provides an EaselJS component called a [`SoundButton`](https://github.com/SpringRoll/SpringRoll/blob/1.1.1/src/displays/easeljs/ui/SoundButton.js) which provides rollover and click states along
  with automatic sound effects. I rewrote this class to use SoundJS and minimal state management:
  
```javascript
(function() {
  var Button = function(image) {
    createjs.Bitmap.call(this, image);

    this.addEventListener('mouseover', this.setState.bind(this, 'hover'));
    this.addEventListener('mouseout', this.setState.bind(this, 'normal'));
    this.addEventListener('mousedown', this.setState.bind(this, 'down'));
    this.addEventListener('mouseup', this.setState.bind(this, 'normal'));
    this.setState('normal');
  };

  Button.prototype = new createjs.Bitmap();

  Button.prototype.setState = function(state) {
    var hasHoverState = this.image.height * 2 >= this.image.width;
    var hasDownState = this.image.height * 3 >= this.image.height;

    // since the spritesheet is vertically stacked, we can divide the image in thirds by height, and then just slice
    // the vertical third we want.
    var clippingRectangle = new createjs.Rectangle(0, 0, this.image.width, this.image.height / 3);
    if(hasHoverState && state === 'hover') {
      clippingRectangle = new createjs.Rectangle(0, this.image.height / 3, this.image.width, this.image.height / 3);
    } else if(hasDownState && state === 'down') {
      clippingRectangle = new createjs.Rectangle(0, 2 * this.image.height / 3, this.image.width, this.image.height / 3);
    }

    if(state === 'hover') {
      createjs.Sound.play('ButtonRollover');
    } else if(state === 'down') {
      createjs.Sound.play('ButtonClick');
    }

    this.sourceRect = clippingRectangle;
  };

  window.springroll.Button = Button;
})();
```

The Button spritesheet uses three images stacked vertically. The first image is the "normal" state, the second is the "hover" state, and the third is the "down" state for the button. Notice that I'm building the clipping rectangle manually. Ideally, this would all have been exported from TexturePacker, but alas it is not. However upgrading to using texture packer would not require major refactors to this class.

### Rewriting Sound Playing
SpringRoll v1 provides a pretty full-featured voPlayer that hooks into lots of internals of SoundJS and the old SpringRoll animator. Since that no longer exists, any sounds played had to be routed directly to SoundJS. For `app.sound` this was trivial:

```javascript
// mimic the old SpringRoll v1 Sound module by just forwarding through to SoundJS  
app.sound = {                                                                      
  play: createjs.Sound.play.bind(createjs.Sound),                                  
  stopAll: createjs.Sound.stop.bind(createjs.Sound)
}
```

However for `voPlayer` it was more complex. The VO Player can accept multiple types of arguments:
- A single sound id
- An array of sound ids
- Or even an array with sound ids and delays between playbacks!

So, I implemented a plugin to backfill this functionality:

```javascript
/**
 * This is a makeshift plugin to patch on the original VO player functionality to the application
 * which allows to old code work and be none the wiser :)
 */
class VOPlayerPlugin extends springroll.ApplicationPlugin {
  constructor() {
    super({ name: 'vo_player' });
  }

  setup(application) {
    application.voPlayer = {
      // for play, just pass through to this plugin's fancy play method
      play: this.play.bind(this),

      // For stop, just make SoundJS stop the audio. This isn't perfect, because if this is called
      // during a timeout the next audio could still play. So, it could use some polish to be
      // perfect
      stop: createjs.Sound.stop.bind(createjs.Sound)
    };
  }

  /**
   * A multi-purpose play function. If it's a single item it'll just call SoundJS directly.
   * Otherwise, do the fancy logic for chained VO
   */
  play(item) {
    if(item instanceof Array) {
      this.playMultiVo(item);
    } else {
      this.playSingleVo(item);
    }
  }

  /**
   * Plays an array of VO. It's recursive AND async. It'll process the first item in the array (a
   * wait or an actual sound id), then recursively call itself with a shorter items array.
   * Eventually the array will be empty and it'll finish
   */
  playMultiVo(items) {
    if(items.length === 0) {
      return;
    }

    var singleItem = items.shift();

    if(typeof singleItem === 'string') {
      this.playSingleVo(singleItem, this.playMultiVo.bind(this, items));
    } else {
      this.wait(singleItem, this.playMultiVo.bind(this, items));
    }
  }

  playSingleVo(id, callback) {
    callback = callback || function() {};
    var instance = createjs.Sound.play(id);
    instance.on('complete', callback);
  }

  wait(time, callback) {
    setTimeout(callback, time);
  }
}

springroll.Application.uses(new VOPlayerPlugin());
```

Note that it handles the three mentioned cases from above:

- `app.voPlayer.play('sound-id')`
- `app.voPlayer.play(['sound-id1', 'sound-id2'])`
- `app.voPlayer.play(['sound-id1', 500, 'sound-id2'])`

With a little more work, this could also take callbacks to notify completion and better handle pause/stop of playback.

### Manual Scale Management
SpringRoll v1 had a rich scale manager that would resize sprites automatically based off of a configuration file. It wasn't really understood well, nor documented much so it was not used much by developers. Moreover, it was directly tied to the renderer chosen by the developer. So, in version 2 we've refactored the Scale Manager to be more barebones.

This particular game _did_ use the SpringRoll v1 Scale Manager. The version 1 Scale Manager hooks into a lot of renderer internals, and instead of reproducing that behavior completely, I rewrote a simpler version. To be honest, it's not as robust; It just scales the canvas element using the new `ScaleManager` class rather than individual sprites:

```javascript
var canvas = document.querySelector('#stage');

var targetAspectRatio = canvas.width / canvas.height;

var scaleManager = new springroll.ScaleManager();

scaleManager.enable(function(scale) {
  var scaleFactor = 1;
  var top = 0;
  var left = 0;

  if(scale.ratio >= targetAspectRatio) {
    // its a wider screen that the target aspect ratio, fill vertically and center horizontally
    scaleFactor = scale.height / canvas.height;
    var targetWidth = scaleFactor * canvas.width;
    left = (scale.width - targetWidth) / 2;
  } else if(scale.ratio < targetAspectRatio) {
    // it's a narrower screen than the target aspect ratio, fill horizontally and center vertically
    scaleFactor = scale.width / canvas.width;
    var targetHeight = scaleFactor * canvas.height;
    top = (scale.height - targetHeight) / 2;
  }

  // apply the styles. I guess this is kinda inelegant...
  canvas.style.transform = 'scale(' + scaleFactor + ')';
  canvas.style.top = '' + top + 'px';
  canvas.style.left = '' + left + 'px';
});

// go ahead and trigger the scale manager up front so that the canvas fills the screen as early as possible
scaleManager.callback({
  width: window.innerWidth,
  height: window.innerHeight,
  ratio: window.innerWidth / window.innerHeight
});
```

If the initial ratio of the canvas is fairly large, this could be sufficient. However for smaller resolution games to scale properly, a developer would need to replicate this behavior on a sprite by sprite basis.

## Summary

Hopefully, this case study shows how certain SpringRoll v1 core classes and constructs can be replaced in SpringRoll v2. This is not, however, exhaustive. There's a couple of more classes that I'd like to cover in another case study:

- The SpringRoll `Animator` class (and plugin), which no longer exists in SpringRoll
- The updated hints functionality
- The updated languages module
