# Information

* "to consider" - we need to think about it
* "optional" - it's not necessary to implement in the first version
* area is
* region is
* `property grid` is a grid which allows to:
  * display `key-value` object data as a rows
  * remove the selected row
  * add a new row

# Editor Flow

The editor flow is allowed for users with [editor]() role activated.

## Choose display area view

* when the user press the `Choose area` button the area list will be displayed
* user is able to pick the area from the list
* (optional) the user is able to select the area on the map by clicking on a rectangle with description
* when the user clicks on the specific area, OSM and GTFS points will be loaded from the server and displayed on the map

## Display objects

The display area is a map where stops are displayed.

* OSM and GTFS stops are displayed in different colours
* when the user clicks on the object it will be marked as selected. It concerns stop and connection objects.
* when the user clicks on `Back to the area` button, the map will return to the currently loaded area. It will prevent the user to get lost when he will too much zoom in/out or move the map

## Display object properties

* when the user selects stop object or connection its properties will appear in a `property grid`
* (optional) the user is able to modify, add and remove object properties

## Connection between two points

* create a new connection between GTFS and OSM stop. There is no possibility to create a connection between OSM and OSM or GTFS and GTFS stop. The connection is always one to one type so connecting two OSM stops to one GTFS stop is impossible.
* remove the connection between two points

## Adding a comment

There could be some special situations when connecting the points. Comments will be added when a user doesn't know what to do with that situation.

* the user is able to add the comment for each stop or connection object
* changes are saved automatically
* the comment can be removed by the user

## Saving changes

(to consider) There are two types of changes in the database:
1. `main changes` - this is a database which contains final data which can be imported to the OSM
  * there is a history for each modification
1. `local changes` - when the user modifies something on the map it will be automatically saved as a local modification

The flow is as follow:
1. **Data initialization** - when the data was uploaded by the [uploader](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#uploader)
1. **User modification (local)** - when the user made a modification it will be automatically saved. This type of data can be removed.
1. **User saved data (saved)** - when the user pressed on `Save` button
1. **Supervisor checked data (checked)** - [supervisor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#supervisor) needs to accept user modifications
1. **Supervisor uploaded data (uploaded)** - supervisor is able to push data into the OpenStreetMapServer

### Requirements

* when the user makes any change like adding and removing connection or changing properties, it will be saved on the server just for him
* user is able to see his data before saving them
  * there is a list with modifications: added or removed connection, added, removed or modified property, added or removed comment
  * user is able to click on the modification. The map will be centred on the modified object and the object will be selected.
* (to consider) when the user press `Save` button local changes will be saved to objects table
* (to consider) when the user press on the `Remove changes` button, his data will be removed
* (optional) the user is able to press on `Undo` or `Redo` button to undo or redo changes
* the user is obligated to add a comment when saving data
* conflicts will be solved on the [supervisor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#supervisor) level
* supervisor is informed by the email that he can verify modified data

## (optional) Manipulate objects

* user is able to add or remove OSM or GTFS object on the map
* user is able to move OSM or GTFS object to the new location