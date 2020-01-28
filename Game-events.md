# Game events
Game events have four parameters:
* `src`: the source of the event. This is usually a script name lile `"guidesystem.lua"`
* `id`: the event type, like `"saveevent"`
* `name`: which is present in all files but as far as I know always is an empty string.
* `param`: which is a table containing additional data associated with the event.

In this guide, the game events are organized by source and then by id.

## guidesystem.lua
This subsystem seems to handle construction planning.

### saveevent
This event occurs every tick when dragging for construction purposes. The param looks like this:

``` json
{ 
  timeLastProposal: 69.6, 
  active: true, 
  timeLastGuide: 34.4, 
  completedGuides: { 
    rotateConstructions: true, 
    mouseWheel: true, 
    unpause: true, 
    mouseRotate: true, 
    mousePan: true, 
    buildStreets: true, 
    keyScroll: true,  
  }, 
  time: 69.8,  
}
```
