# Introduction

The process of dividing world to the tails has been described in this chapter. This is a conceptual phase so it's highly possible that it'll be modified in the future.

# Concept

## User interface

* The map is split to tails
* Each tile contains `X` and `Y` coordinates
* Each tile contains `Lat` and `Lon` coordinates of the left upper corner
* Each tile contains `With` and `Length` properties
* Each tile has its size and covers the specified area
* Each tile has information how many GTFS (ZTM) and OSM stops belongs to that tile
* (optional) There is information, how many editors are assigned to the tile (green icon and number)

<img width="651" alt="Tiles concept" src="https://user-images.githubusercontent.com/8320198/106808754-154f8980-666b-11eb-94ac-984c4dcb08e6.png">

1. [Supervisor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#supervisor) is able to assign a tile to the [editor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#editor) by using the map.
1. Editor is able to open and edit a tile assigned to him by the supervisor:
  * all stops from neighbouring elements are loaded too
  * editor is able to make a connection between GTFS and OSM stop from neighbouring tile only when one of the stops belongs to a central tile (the tile opened by editor)

<img width="500" alt="Tiles concept" src="https://user-images.githubusercontent.com/8320198/106803238-47a9b880-6664-11eb-9fcb-379e799e62a6.png">

## How to assign GTFS stops to tiles

### Existing stops database

Stops have been uploaded to the database from the GTFS file and are organized in a similar way as below:

| Id | Name | Number | Lat | Lon |
| --- | --- | --- | --- | --- |
| 11| Ligota Akademiki | 1 | 50,2180732433988 | 18,958726041019 |
| 12 | Ligota Akademiki | 2 | 50,2176742 | 18,9576626 |
| 13 | Katowice Piotra Skargi | 4 | 50,2621266039114 | 19,0180809795856 |
| 14 | Katowice Piotra Skargi | 3 | 50,2620367978516 | 19,01830393821 |
| 15 | Katowice Piotra Skargi | 2 | 50,2618824767807 | 19,01864759624 |
| 16 | Katowice Piotra Skargi | 1 | 50,2616400630889 | 19,0192142128944 |

There is no information about the stop's belonging tile at this point.
This is the way how we can obtain the value:

### Assing tile to the stop

We can find a tile X, Y identifier for the stop by using the following python code:

```python
def deg2num(lat_deg, lon_deg, zoom):
    lat_rad = math.radians(lat_deg)
    n = 2.0 ** zoom
    x_tile = int((lon_deg + 180.0) / 360.0 * n)
    y_tile = int((1.0 - math.asinh(math.tan(lat_rad)) / math.pi) / 2.0 * n)
    return x_tile, y_tile
```

The function below takes stop coordinates and find a tile X, Y coordinates.
So at zoom equals to 16 we have the following results for our stops:

```python
print(deg2num(50.2180732433988, 18.958726041019, 16)) # Ligota Akademiki 1
print(deg2num(50.2176742, 18.9576626, 16)) # Ligota Akademiki 2
print(deg2num(50.2621266039114, 19.0180809795856, 16)) #  Katowice Piotra Skargi 4
print(deg2num(50.2620367978516, 19.01830393821, 16)) #  Katowice Piotra Skargi 3
print(deg2num(50.2618824767807, 19.01864759624, 16)) #  Katowice Piotra Skargi 2
print(deg2num(50.2616400630889, 19.0192142128944, 16)) #  Katowice Piotra Skargi 1
```

Output:

```python
(36219, 22164) # Ligota Akademiki 1
(36219, 22164) # Ligota Akademiki 2
(36230, 22151) # Katowice Piotra Skargi 4
(36230, 22151) # Katowice Piotra Skargi 3
(36230, 22151) # Katowice Piotra Skargi 2
(36230, 22151) # Katowice Piotra Skargi 1
```

Now we know what is the tile identifier for each stop. It looks that `Ligota Akademiki 1 and 2` are situated on tile with coordinates `X: 36219, Y:22164` and all Katowice Piotra Skargi stops are situated on tile with coordinates `X:36230, Y:22151`.

# Links

* Quad Tiles: https://wiki.openstreetmap.org/wiki/QuadTiles
* https://gis.stackexchange.com/questions/109115/getting-map-tiles-for-polygon
* https://svn.openstreetmap.org/applications/routing/pyroute/tilenames.py
* https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames