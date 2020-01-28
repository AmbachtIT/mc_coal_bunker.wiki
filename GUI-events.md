# GUI events
GUI events have three parameters:
* `id`: the id of the model or element that sends the event
* `name`: the name of the event
* `param`: which is a a table or value containing additional data associated with the event.

In this guide, the ui events are organized by prefix and by name.

## General events (no prefix)
### destroy
Used when a UI element is destroyed

* `id`: refers to the UI element that is destroyed
* `param`: `nil`

### visibilityChange
This event is raised whenever the visibility of a UI element is changed. You can use this for instance to add functionality whenever the player opens the vehicle purchase screen.

* `id`: refers to the UI element that was shown/hidden. Some examples: `vehicleStore`, `window.locateButton`, `menu.construction.road.settings`.
* `param`: `true` or `false`

## builder
### builder.apply
Raised when user confirms network construction

* `id`: `streetBuilder`, `constructionBuilder`
* `param`: `{ proposal: userdata: 000002331C436FD8, result: userdata: 000002331C437398, data: userdata: 000002331C437058,  }`

### builder.proposalCreate
Raised during construction

* `id`: `streetBuilder`, `constructionBuilder`
* `param`: `{ proposal: userdata: 000002321DEAB528, data: userdata: 000002321DEAB9A8,  }`

### builder.rotate
Raised when user rotates the construction

* `id`: `constructionBuilder`
* `param`: `nil`

## camera
### camera.keyScroll
Raised when the user pans the view using the keyboard

* `id`: `mainView`
* `param`: `false`

### camera.mouseWheel
Raised when the user zooms in or out

* `id`: `mainView`
* `param`: `7`

## tabWidget
### tabWidget.currentChanged
Used whenever the player changes the tab in a tab control.

* `id`: refers to the UI element that contains the tab control. Example: `menu.construction`.
* `param`: `{ id: "menu.construction.road", index: 1,  }`


