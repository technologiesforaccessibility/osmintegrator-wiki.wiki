# Editor Flow

The editor flow is allowed for users with [editor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#editor) role activated. 
> :warning: **Make sure that you understood how does the [[Tile maps]] works before reading this artice.

## Pick area view

URL: `/Editor/PickArea`

Authorization: `Registered user`

Credentials: `editor`

* When the user press the `Choose area` button the area list will be displayed
* User is able to pick the area from the list
* (optional) The user is able to select the area on the map by clicking on a rectangle with description
* When the user clicks on the specific area, OSM and GTFS points will be loaded from the server and displayed on the map

## Display objects

URL: `/Editor` + `parameter in cookies?`

Authorization: `Registered user`

Credentials: `editor`

The display area is a map where stops are displayed.

* OSM and GTFS stops are displayed in different colours
* When the user clicks on the object it will be marked as selected. It concerns stop and connection objects.
* When the user clicks on `Back to the area` button, the map will return to the currently loaded area. It will prevent the user to get lost when he will too much zoom in/out or move the map

## Display object properties

URL: `/Editor/Stop/<id>` or `/Editor/Connection/<id>` 

Authorization: `Registered user`

Credentials: `editor`

* When the user selects stop object or connection its properties will appear in a [property grid](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Components#property-grid)

## (optional) Change object properties

URL: `/Editor/Stop/<id>` or `/Editor/Connection/<id>` + POST object as a data

Authorization: `Registered user`

Credentials: `editor`

* (optional) The user is able to modify, add and remove object properties

## Connection between two points

URL: `/Editor/CreateConnection/ + OSM and GTFS stop identifiers

Authorization: `Registered user`

Credentials: `editor`

* Create a new connection between GTFS and OSM stop. There is no possibility to create a connection between OSM and OSM or GTFS and GTFS stop. The connection is always one to one type so connecting two OSM stops to one GTFS stop is impossible.
* Remove the connection between two points

## Adding a comment

URL: `/Editor/StopComment/<id>` or `/Editor/ConnectionComment/<id>`

Authorization: `Registered user`

Credentials: `editor`

There could be some special situations when connecting the points. Comments will be added when a user doesn't know what to do with that situation.

* The user is able to add the comment for each stop or connection object
* Changes are saved automatically
* The comment can be removed by the user

## Saving changes

Authorization: `Registered user`

Credentials: `editor`

Read more about saving on [[Saving changes]] page.

### (optional) Undo and redo

URL: `/Editor/Undo` or `/Editor/Redo`

* (optional) The user is able to press on `Undo` or `Redo` button to undo or redo changes

### View changes

URL: `/Editor/Change/<id>` or `/Editor/NextChange` or `/Editor/PreviousChange`

* User is able to see his data before saving them
* There is a list with modifications: added or removed connection, added, removed or modified property, added or removed comment
* The user is able to click on the modification. The map will be centred on the modified object and the object will be selected

### Save

URL: `/Editor/Save` + Comment as a POST object

* When the user makes any change like adding and removing connection or changing properties, it will be saved on the server just for him
* (to consider) When the user press `Save` button local changes will be saved to objects table
* The user is obligated to add a comment when saving data
* Conflicts will be solved on the [supervisor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#supervisor) level
* Supervisor is informed by the email that he can verify modified data

### Clear changes

URL: `/Editor/Clear`

Authorization: `Registered user`

Credentials: `editor`

* (to consider) When the user press on the `Remove changes` button, his data will be removed
* The user will be asked if he is absolutely sure to remove changes

## (optional) Manipulate objects

URL: 
* `/Editor/Add/Gtfs`
* `/Editor/Add/Osm`
* `/Editor/Remove/Gtfs/<id>`
* `/Editor/Remove/Osm/<id>`

Authorization: `Registered user`

Credentials: `editor`

* User is able to add or remove OSM or GTFS object on the map
* User is able to move OSM or GTFS object to the new location