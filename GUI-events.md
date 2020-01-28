# GUI events
GUI events have three parameters:
* `id`: the id of the model or element that sends the event
* `name`: the name of the event
* `param`: which is a a table or value containing additional data associated with the event.

In this guide, the ui events are organized by prefix and by name.

## General events (no prefix)
### accept
Used when buying a vehicle in the vehicle manager.

* `id`: `vehicleManager`
* `param`: 
  * buying: `{ entity: -1, vehicleConfig: { 1: "vehicle/truck/asia/zis_150_tipper.mdl",  },  }`
  * selling: `{ entity: 24274, vehicleConfig: {  },  }`

### destroy
Used when a UI element is destroyed

* `id`: refers to the UI element that is destroyed
* `param`: `nil`

### hover
Raised when the user hovers over a game entity

* `id`: `mainView`
* `param`: `20503` (presumably, the id of the entity the user hovers over)

### trackEnded
Raised when a track ends.

* `id`: `musicPlayer`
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

## button
### button.click
Raised when a button is clicked

* `id`: `ingameMenu.quitButton`, `lineChooseButton`, `lineListButton`, `lineManager.newLine`, `menu.vehicleManager.cloneButton`, `vehicleManager.buyVehicles`
* `param`: `nil`

## camera
### camera.keyScroll
Raised when the user pans the view using the keyboard

* `id`: `mainView`
* `param`: `false`

### camera.mouseRotateTilt
Raised when the user uses the middle mouse wheel to rotate/tilt the camera

* `id`: `mainView`
* `param`: `true`

### camera.mouseWheel
Raised when the user zooms in or out

* `id`: `mainView`
* `param`: `7`

## tabWidget
### tabWidget.currentChanged
Used whenever the player changes the tab in a tab control.

* `id`: refers to the UI element that contains the tab control. Example: `menu.construction`.
* `param`: `{ id: "menu.construction.road", index: 1,  }`

## toggleButton
### toggleButton.toggle
Raised when a toggle button is toggled

* `id`: `lineWindow.addStation`, `menu.bulldozer`, `menu.lineManager`, `menu.speedButton0-3`, `menu.vehicleManager`
* `param`: `true` or `false`

## window
### window.close
Raised when a window is closed

* `id`: `guidesystem.window`
* `param`: `nil`
