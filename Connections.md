# Introduction

The OsmIntegrator project is about adding additional information to Open Street Map objects in a graphical way. One of the basic features of this project is to add information taken from the local transportation provider stops database to the OSM stop objects. It's done by making a visual connection between GTFS and OSM stop.

# Connection types

There are the following types of connection:
1. Imported - these connections already exist in Open Streat Map system. The OSM stop has a tag with the name `ref` and filled with the existing GTFS stop identifier. The user is able to remove imported connections and connect previously related steps to other stops.
[Here](https://www.openstreetmap.org/node/516535217) is an example of an imported connection - the `ref` tag is filled with an existing GTFS stop identifier.
2. User connections - these connections need to be established by the user. The user is able to add and remove these connections before exporting them to the OSM map.

