# Introduction

Public transport providers usually keep data in GTFS format. This is a format introduced by google and you can read more about it on [this](https://en.wikipedia.org/wiki/General_Transit_Feed_Specification) wiki page.

There are a lot of files containing valuable information about routes and lines but we are interested in bus stops information only.

# Stops

All of the bus stop information is stored in the `stop.txt` file which is in CSV format.

Example data has been presented below:

```
stop_id,stop_code,stop_name,stop_desc,stop_lat,stop_lon,stop_url,location_type
157806,1,Szombierki Osiedle,,50.332576,18.890240,/rozklady/przystanek/157806/,0
157961,1,Chorzów Stabika,,50.310214,18.950133,/rozklady/przystanek/157961/,0
158112,1,Leszczyny Czereśniowa,,50.136452,18.634695,/rozklady/przystanek/158112/,0
```

Important data for `Osmintegrated` is as follow:

1. Stop id (`stop_id`) - GTFS stop identifier
2. Stop number (`stop_code`) - GTFS stop number. It's a common situation that there are name groups of stops contained with at least two stops. The stop number helps identify the particular stop by easy to understand number e.g. `1, 2, 3` for bus stops or `1t, 2t, 3t` for tram stops.
3. Stop name (`stop_name`) - this is full stop name
4. Latitude (`stop_lat`) - latitude position of the stop
5. Longitude (`stop_lon`) - longitude position of the stop