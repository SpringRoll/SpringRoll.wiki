## Getting Coordinates

This module has standard Application methods for getting the X and Y position and converting them into a normalized global position suitable for tracking with the [Learning Module](https://github.com/SpringRoll/SpringRoll/wiki/Learning-Module). See [`normalizePosition`](http://springroll.github.io/SpringRoll/classes/springroll.Application.html#method_normalizePosition) 
and [`currentPosition`](http://springroll.github.io/SpringRoll/classes/springroll.Application.html#method_currentPosition).

## Dwell Time Events

Dwell time is a common measure of duration that the user stays idle without making a selection or action. There's a utility for handling automatically tracking dwell time events. Check out [DwellTimer](http://springroll.github.io/SpringRoll/classes/springroll.easeljs.DwellTimer.html) for more information. 

```js
// Create DwellTimer, this will automatically 
// track events to the Learning module
DwellTimer.create(playButton); 

// Remove the tracking of dwell time events
DwellTimer.destroy(playButton);
```