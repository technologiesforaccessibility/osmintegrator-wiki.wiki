# Basic information

Overpass API allows to make a query to OpenStreetMap API and download filtered objects.

# Example query

Go to https://overpass-turbo.eu/ and run the following query.

```
node(50.26125382758471, 19.017333984375, 50.264765411875544, 19.0228271484375)["public_transport"="stop_position"];
out meta;
```

Please note that your map should be located at the Katowice center. You can find it by searching "Katowice Rondo" bus stop.

Then click on the `Data` tab in the right upper corner. The example data will be displayed.

Read more about [[OSM Data format]].

# Links

* https://overpass-turbo.eu/
* https://wiki.openstreetmap.org/wiki/Overpass_API