# Introduction

The OSM data format will be presented in this chapter. 

# Data format

## Downloaded data

Downloaded data is data downloaded from an Open Street Map server by using Overpass API.
You can download the example data set by following the process described on the [[Overpass API]] page.

> :warning: **Please note that tags are not case sensitive**: Tag `name` is the same as `Name`.

### Example

```xml
<osm version="0.6" generator="Overpass API 0.7.56.8 7d656e78">
<!--Other tags-->
  <node id="1594658056" lat="50.2716081" lon="19.0189751">
    <tag k="bus" v="yes"/>
    <tag k="highway" v="bus_stop"/>
    <tag k="name" v="Koszutka Kościół"/>
    <tag k="network" v="Zarząd Transportu Metropolitalnego"/>
    <tag k="public_transport" v="stop_position"/>
    <tag k="ref" v="159339"/>
    <tag k="route_ref" v="0;30;50;193;296;30N"/>
    <tag k="url" v="https://rj.metropoliaztm.pl/rozklady/przystanek/159339/"/>
    <tag k="local_ref" v="2"/>
  </node>
<!--Other nodes-->
</osm>
```

### Explanation

The above code presents data for a single bus stop. It contains the following elements:

#### Node data

1. OSM id: `1594658056`
1. Latitude: `50.2716081`
1. Longitude: `19.0189751`

#### Important data contained in tags used in OsmIntegrator

1. Name: `Koszutka Kościół` (tag: `name`) - name set by the user. It will be changed to the GTFS name
1. GTFS stop identifier: `159339` (tag: `ref`) - identifier from the GTFS system
1. GTFS stop number: `2` (tag: `local_ref`) - easy to understand identifier for the stops group with the same name

#### Other important data in tags

1. Tag `bus=yes`. [More info.](https://wiki.openstreetmap.org/wiki/Tag:bus%3Dyes)
2. Tag `highway=bus_stop` determines that it's a bus or tram stop. It can be [highway](https://wiki.openstreetmap.org/wiki/Key:highway) or [railway](https://wiki.openstreetmap.org/wiki/Key:railway).
3. Tag `public_transport=stop_position` determines that this is a place where the bus will stop. [More info](https://wiki.openstreetmap.org/wiki/Key:public_transport).

## Uploaded data

These are data that will be uploaded to the OSM system. Changed data are kept in [OsmChange](https://wiki.openstreetmap.org/wiki/OsmChange) format.

### Example

```xml
<osmChange generator="iD" version="0.6">
  <create/>
  <modify>
    <node id="1594658056" lat="50.2716081" lon="19.0189751" version="8">
      <tag k="bus" v="yes"/>
      <tag k="highway" v="bus_stop"/>
      <tag k="name" v="Koszutka Kościół"/>
      <tag k="network" v="Zarząd Transportu Metropolitalnego"/>
      <tag k="public_transport" v="stop_position"/>
      <tag k="ref" v="159339"/>
      <tag k="route_ref" v="0;30;50;193;296;30N"/>
      <tag k="url" v="https://rj.metropoliaztm.pl/rozklady/przystanek/159339/"/>
      <tag k="local_ref" v="2"/>
    </node>
  </modify>
  <delete if-unused="true"/>
</osmChange>
```

#### How does it work?

OSM makes updates on all of the changes in node or way. So if we want to change the `name` tag only, we need to upload all node elements unchanged and tag `name` changed to the desired value.