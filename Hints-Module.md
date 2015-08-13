The Hints module can be used for the playback of instructional voice-over, animation, or custom functions upon pressing of the Container's helpButton, and/or on a timer.

## Features
* Play hints on timeout
* Play hints on helpButton click
* Hint tiering (sequential) and/or randomization
* Controls the enabled state of the Container's helpButton.
* Will use the LearningMedia module's playInstruction() method (if present) to fire Start/End Instruction events for AnimatorHints or VOHints.

## Dependencies
* **[Sound Module](https://github.com/SpringRoll/SpringRoll/wiki/Sound-Module)**
* Either: **[EaselJS Animation Module](https://github.com/SpringRoll/SpringRoll/wiki/EaselJS-Animation-Module)** or: **[Pixi.js Animation Module](https://github.com/SpringRoll/SpringRoll/wiki/Pixi.js-Animation-Module)**
* **[Container Module]()** (optional) Required for external (Container) helpButton integration
* **[Learning Media Module](https://github.com/SpringRoll/SpringRoll/wiki/Learning-Media-Module)** (optional) Required for automatic firing of Start/End Instruction events 

## Usage
If the Hints module is included in a project, a [HintsPlayer](http://springroll.github.io/SpringRoll/classes/springroll.HintsPlayer.html) object will be added as a property called 'hints' to the Application. This instance is used to control all Hints module functionality. (All functions and properties referenced here will be properties of app.hints)

####Setting
First, a hint must be set - only one hint at a time may be set, but a GroupHint may be used in cases where multiple hints should be randomized or played in sequentially each time the HintsPlayer is told to play(). Hints may be set by calling anim() to set an AnimatorHint, vo() to set a VOHint, group() to set a GroupHint, or func() to set a FunctionHint (more on these types of hints below).

####Playing
Once a hint is set, it will play either by manually calling play(), when the Container's helpButton is pressed, or at an interval set by calling startTimer(<duration>). startTimer's duration argument is optional, and defaults to 12000ms, or whatever the most recently set duration was (can be also changed by setting timerDuration). Once a timer has been started, it may be stopped by calling stopTimer() (or removeTimer()). The timer may be reset to 0 (and continue running) by calling resetTimer(). 

#### helpButton
When a hint starts playing, the Container's helpButton will automatically be disabled. For basic hint types, this button will be re-enabled when the hint finishes playing, unless the hint is cancelled early such as by VOPlayer.play() being called or Animator.play() being called for the same MovieClip instance. The Container's helpButton can be manually enabled and disabled by setting the HintsPlayer's boolean property, 'enabled'. It is recommended to manually disable this button during the playback of instruction or feedback, or any other time when interrupting gameplay with a hint may cause undesirable behavior.

### Basic Hints
The simplest types of hints are the AnimatorHint and VOHint, which use the Animator or VOPlayer classes respectively to play the event or sequence of events specified. 