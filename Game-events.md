# Game events
Game events have four parameters:
* `src`: the source of the event. This is usually a script name lile `"guidesystem.lua"`
* `id`: the event type, like `"saveevent"`
* `name`: the event name, like `OnToArriveAtDestination`.
* `param`: which is a table containing additional data associated with the event.

Frankly, the way src, id and name are used seems to be a little inconsistent. Probably there is an excellent reason for it but I haven't figured it out yet.

In this guide, the game events are organized by source and then by id.
## (src: "")
### SimCargoSystem
* `name`: OnToArriveAtDestination
* `param`: an int. I am not sure what it is. It doesn't seem to be the destination entity or the vehicle. Maybe it's a trip number?

### __missionCallback__
This event is used to handle events that have to do with your vehicles. The type of event depends on the `type` field of the param parameter.
* `name`: JOURNAL_ENTRY
* `param`: 
  * Delivery: `{ type: "VEHICLE_INCOME", amount: 152645, time: 1370800, params: { entity: 24274, cargoUnloaded: { STONE: 15,  },  },  })`
  * Maintenance: `{ type: "VEHICLE_MAINTENANCE", amount: 1310, time: 1320000, params: { entity: 24534,  },  })`

## guidesystem.lua
This subsystem seems to handle construction planning.

### saveevent
This event occurs every tick when dragging for construction purposes. The param looks like this:

```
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
