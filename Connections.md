# Introduction

The OsmIntegrator project is about adding additional information to Open Street Map objects in a graphical way. One of the basic features of this project is to add information taken from the local transportation provider stops database to the OSM stop objects. It's done by making a visual connection between GTFS and OSM stop.

# Connection types

There are two types of connection:
1. Imported - these connections already exist in Open Streat Map system. The OSM stop has a tag with the name `ref` and filled with the existing GTFS stop identifier. The user is able to remove imported connections and connect previously related steps to other stops.
[Here](https://www.openstreetmap.org/node/516535217) is an example of an imported connection - the `ref` tag is filled with an existing GTFS stop identifier.
2. User connections - these connections are created by the user. The user is able to add and remove these connections before exporting them to the OSM map.

# Rules

## Connections between stops

1. New connection needs to be established between two different types of stops: OSM and GTFS. There is no possibility to establish a connection between the same types of stops.
2. If there is no imported connection between two stops with different types, the user is able to add and remove that connection.
3. If there is an imported connection between two stops with different types, the user is able to remove that connection and connect disconnected stops with others.
4. The connection connects two stops only. One stop cannot have more than one connection assigned.

![Connections](https://user-images.githubusercontent.com/8320198/115047554-eb230f00-9ed8-11eb-887b-57a83a926fbe.png)

## Connections on tiles

1. The user is able to connect GTFS and OSM stops only when the OSM stop is located on the selected tile. It prevents making parallel connections on neighboring tiles by different users.

Read more about connections on tiles on [[Tile maps]] page.

# Validation tips

## Add connection

Establishing a connection between two stops is possible when:
1. Two stops are of different type
2. OSM stop is located on the selected tile
3. Any of the stops is not connected to another stop. The exception is a situation when the imported connection was removed by the user.
4. There is no existing (added by user) connection between these stops
5. There is no imported (imported from OSM) connection between these stops

## Remove connection

The connection can be removed when:
1. There is a connection between two stops of different type eighter existing (added by user) or imported (imported from OSM)
