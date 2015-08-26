The Learning module is design to create a dynamically generated API to match an event specification for tracking Learning Analytic events. This makes it easy to implement as well as verify events coming from an application. The Learning modules create handy "tray" which can be use to check event validation when build in debug mode.  

## Dependencies

* **[Core Module](https://github.com/SpringRoll/SpringRoll/wiki/Core-Module)** 

## Installing

In order to use the Learning module, make sure to include the module's JavaScript file within the **springroll.json** file within your project. The module needs to be included _after_ the core. Notice that **learning.css** is only added to the `librariesDebug` list. 

```json
"libraries": [
	"components/springroll/dist/core.min.js",
	"components/springroll/dist/modules/learning.min.js"
],
"librariesDebug": [
	"components/springroll/dist/core.js",
	"components/springroll/dist/modules/learning.js",
	"components/springroll/dist/modules/learning.css"
]
```

<hr>
## Application Plugin

The Captions module options and properties that are added to the Application.

### Events

* **learningEvent** Event dispatched when a new learning event has been dispatched. 

 * @param `object` **data** The event data
 * @param `string` **data.game_id** The unique game id
 * @param `string` **data.event_id** The unique event id
 * @param `object` **data.event_data** The data attached to event
 * @param `int` **data.event_data.event_code** The code of the event


### Properties

* **learning** (`springroll.Learning`) The reference to main Learning object.

<hr>

## Default Event Codes

Here's the complete list of Learning Analytics event codes that are mapped to pre-existing methods. 

```json
{
	"2000": "startGame",
	"2010": "endGame",
	"2020": "startRound",
	"2030": "endRound",
	"2040": "startLevel",
	"2050": "endLevel",
	"2060": "startTutorial",
	"2070": "endTutorial",
	"2075": "skipTutorial",
	"2080": "startMovie",
	"2081": "skipMovie",
	"2083": "endMovie",
	"3010": "startInstruction",
	"3110": "endInstruction",
	"3020": "startIncorrectFeedback",
	"3120": "endIncorrectFeedback",
	"3021": "startCorrectFeedback",
	"3121": "endCorrectFeedback",
	"4010": "selectLevel",
	"4020": "selectAnswer",
	"4030": "startDrag",
	"4035": "endDragOutside",
	"4070": "offClick",
	"4080": "dwellTime",
	"4090": "clickHelp",
	"4095": "clickReplay",
	"4100": "submitAnswer"
}
```