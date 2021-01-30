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

## Choose display area view

* when the user press the `Choose area` button the area list will be displayed
* user is able to pick the area from the list
* (optional) the user is able to select the area on the map by clicking on a rectangle with description
* when the user clicks on the specific area, OSM and GTFS points will be loaded from the server and displayed on the map

## Display area view

The display area is a map where stops are displayed.

* OSM and GTFS stops are displayed in different colours
* when the user clicks on `Back to the area` button, the map will return to the currently loaded area. It will prevent the user to get lost when he will too much zoom in/out or move the map

## Display object properties

* when the user selects stop object or connection its properties will appear in a `property grid`
* (optional) the user is able to modify, add and remove object properties

## Connection between two points

* create a new connection between GTFS and OSM stop. There is no possibility to create a connection between OSM and OSM or GTFS and GTFS stop. The connection is always one to one type so connecting two OSM stops to one GTFS stop is impossible.
* remove the connection between two points

# Adding comment

There could be some special situations when connecting the points. Comments will be added when a user doesn't know what to do with that situation.

* the user is able to add the comment for each stop or connection object
* changes are saved automatically

# Saving changes

(to consider) There are two types of changes in the database:
1. `main changes` - this is a database which contains final data which can be imported to the OSM
  * there is a history for each modification
1. `local changes` - when the user modifies something on the map it will be automatically saved as a local modification

The flow is as follow:
1. Data initialization
1. User modification (local)
1. User saved data (saved)
1. Supervisor checked data (checked)
1. Supervisor uploaded data (uploaded)

Requirements

* when the user makes any change like adding and removing connection or changing properties, it will be saved on the server just for him
* (to consider) when the user press `Save` button local changes will be saved to objects table
* (to consider) the user needs to add a comment when saving
* the conflicts will be solved on the supervisor level (find more in [[Credentials]])

