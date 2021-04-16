# Introduction

The process of dividing the world into the tails has been described in this chapter.

Make sure that you understand the [[Basic knowledge]] before reading this article.

# Concept

## User interface

* The map is split into tails
* Each tile contains `X` and `Y` coordinates
* Each tile contains `Lat` and `Lon` coordinates of the left upper corner
* Each tile contains `With` and `Length` properties
* Each tile has its size and covers the specified area
* Each tile has information on how many GTFS (ZTM) and OSM stops belong to that tile
* ~~There is information, how many editors are assigned to the tile (green icon and number)~~ Each tile can have only one editor assigned. There is no possibility that more than one editor can edit a tile at the same time.

<img width="570" src="https://user-images.githubusercontent.com/8320198/107819115-ee830880-6d78-11eb-9a4e-b3c8624a389b.png">

## Tiles and connection rules

1. [Supervisor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#supervisor) is able to assign a tile to the [editor](https://github.com/technologiesforaccessibility/osmintegrator-wiki/wiki/Credentials#editor) by using the map.
2. Editor is able to open and edit a tile assigned to him by the supervisor:
    1. When the editor clicks on a tile there will be loaded stops from the selected tile and also surrounding stops. This mechanism was created to avoid the situation that the editor is not able to connect stops situated on neighboring tiles because he is not able to open both tiles at once or has no permission to the nearest tile. The size of the margin is about 10% of the current tile width/height.
    2. Editor is able to make a connection between GTFS and OSM stop from inside and outside selected tile only when OSM stop belongs to a selected tile

<img width="800" alt="Tiles concept" src="https://user-images.githubusercontent.com/8320198/114819521-e61d6d00-9dbd-11eb-93fc-92dfb1ba1b0f.png">

Read more about connections on [[Connections]] page.

## How to assign GTFS stops to tiles

### Existing stops database

Stops have been uploaded to the database from the GTFS file and are organized in a similar way as below:

`Table: Stops`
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

### How does the tile X, Y coordinates works?

You can find it at [this](https://developers.google.com/maps/documentation/javascript/coordinates) link. It's very simple:

<img width="500" alt="Tiles concept" src="https://developers.google.com/maps/documentation/images/tileCoordinates.png">

The image has been taken from https://developers.google.com/ and used as an example.

You can see on this image `X, Y` coordinates with corresponding Latitude and Longitude position.

<img width="570" src="https://user-images.githubusercontent.com/8320198/107819668-d364c880-6d79-11eb-938d-09558c4c2086.png"/>

### Assing tile to the stop

We can find a tile X, Y coordinates for the stop by using the following `python` code or any other placed on [this](https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames#C.23) site:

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

Now we know what is the tile identifier for each stop. It looks that `Ligota Akademiki 1 and 2` stops are situated on tile with coordinates `X: 36219, Y:22164` and all `Katowice Piotra Skargi` stops are situated on tile with coordinates `X:36230, Y:22151`.

This is how we can find tile coordinates.
We can now create a relational table with the tile X and Y coordinates.

`Table: Tiles`
| Id | TileX | TileY |
| --- | --- | --- |
| 1 | 36219 | 22164 |
| 2 | 36230 | 22151 |

and add information to the `Stops` table as follow:

`Table: Stops`
| Id | Name | Number | Lat | Lon | TileId |
| --- | --- | --- | --- | --- | --- |
| 11| Ligota Akademiki | 1 | 50,2180732433988 | 18,958726041019 | **1** |
| 12 | Ligota Akademiki | 2 | 50,2176742 | 18,9576626 | **1** |
| 13 | Katowice Piotra Skargi | 4 | 50,2621266039114 | 19,0180809795856 | **2** |
| 14 | Katowice Piotra Skargi | 3 | 50,2620367978516 | 19,01830393821 | **2** |
| 15 | Katowice Piotra Skargi | 2 | 50,2618824767807 | 19,01864759624 | **2** |
| 16 | Katowice Piotra Skargi | 1 | 50,2616400630889 | 19,0192142128944 | **2** |

## How to get a tile GPS coordinates

To get tile's Lat and Lon you need to use this `python` code below or any other presented on [that](https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames#C.23) page:

```python
def num2deg(x_tile, y_tile, zoom):
    n = 2.0 ** zoom
    lon_deg = x_tile / n * 360.0 - 180.0
    lat_rad = math.atan(math.sinh(math.pi * (1 - 2 * y_tile / n)))
    lat_deg = math.degrees(lat_rad)
    return lat_deg, lon_deg
```

So when we calculate a GPS position for our tile X, Y coordinates we'll receive the following results:

```python
print(num2deg(36219, 22164, 16))
print(num2deg(36230, 22151, 16))
```

Output:

```python
(50.21909462044747, 18.9569091796875) # Tile with Ligota Akademiki stops
(50.264765411875544, 19.017333984375) # Tile with Piotra Skargi stops
```

That means that our tiles have positions printed above. This also means that we can upgrade our `Tiles` table with those positions to not calculating it in runtime, but it's not necessary.

`Table: Tiles`
| Id | TileX | TileY | Lat | Lon |
| --- | --- | --- | --- | --- |
| 1 | 36219 | 22164 | **50.21909462044747** | **18.9569091796875** |
| 2 | 36230 | 22151 | **50.264765411875544** | **19.017333984375** |

## How to calculate the tile bounding box?

So when we have a tile on `X, Y` position `1,1`, we need to get `Lat, Lon` for tile on position `2,2`. So the pattern is as follows: if we want to get a GPS position for tile with coordinates `X, Y`, we need to find a GPS position for the tile with coordinates `X+1, Y+1`. Remember that `latitude` is responsible for the `Y` coordinate.

```python
print(num2deg(36230, 22151, 16)) # X, Y
print(num2deg(36231, 22152, 16)) # X+1, Y+1
```

Output:

```python
(50.264765411875544, 19.017333984375) # Lat_max (Y), Lon_min (X)
(50.26125382758471, 19.0228271484375) # Lat_min (Y+1), Lon_max (X+1)
```
## How to download stops from the OSM for specific tiles?

When we have coordinates of the left upper and bottom right corner, we are able to use Overpass API to get objects situated in the specific area. **Remember that latitude and Y-axis are in revert direction.**

To check the selected stops in this tile go to the https://overpass-turbo.eu/ page and insert the following query:

```
node(50.26125382758471, 19.017333984375, 50.264765411875544, 19.0228271484375)["public_transport"="stop_position"];
out meta;
```

Remember that the bounding box in Overpass is constructed as follow: 

```
node(Lat_min (Y+1), Lon_min (X), Lat_max (Y), Lon_max (X+1))["public_transport"="stop_position"];
out meta;
```

You should be able to see all stops in the selected tile.
More about Overpass API can be found at [this](https://wiki.openstreetmap.org/wiki/Overpass_API/Language_Guide) link.

We can see on this image that we were able to find our stops.

<img width="658" alt="KatowicePiotraSkargi" src="https://user-images.githubusercontent.com/8320198/107829973-25621a00-6d8b-11eb-9e46-d948292f5f55.png">

# Links

* Quad Tiles: https://wiki.openstreetmap.org/wiki/QuadTiles
* https://gis.stackexchange.com/questions/109115/getting-map-tiles-for-polygon
* https://svn.openstreetmap.org/applications/routing/pyroute/tilenames.py
* https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames