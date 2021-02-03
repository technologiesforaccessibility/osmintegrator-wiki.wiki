# Introduction

The process of dividing world to the tails has been described in this chapter. This is a conceptual phase so it's highly possible that it'll be modified in the future.

# Concept

## User interface

* The map is split to tails
* Each tile has its size and covers the specified area
* Each tile has information how many GTFS (ZTM) and OSM stops belongs to that tile
* (optional) There is information, how many editors are assigned to the tile (green icon and number)

<img width="651" alt="Tiles concept" src="https://user-images.githubusercontent.com/8320198/106799911-18914800-6660-11eb-88c7-5e6a96721c0d.png">

1. [Supervisor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#supervisor) is able to assign a tile to the [editor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#editor) by using the map.
1. Editor is able to open and edit a tile assigned to him by the supervisor:
  * all stops from neighbouring elements are loaded too
  * editor is able to make a connection between GTFS and OSM stop from neighbouring tile only when one of the stops belongs to a central tile (the tile opened by editor)

<img width="500" alt="Tiles concept" src="https://user-images.githubusercontent.com/8320198/106803238-47a9b880-6664-11eb-9fcb-379e799e62a6.png">

## How to assign GTFS stops to tiles

Stops have been uploaded to the database from the GTFS file and are organized in a similar way as below:

| Id | Name | Number | Lat | Lon |
| --- | --- | --- | --- | --- |
| 1 | Piotra Skargi | 1 | 

# Links

* Quad Tiles: https://wiki.openstreetmap.org/wiki/QuadTiles