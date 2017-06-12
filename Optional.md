# Making your own vector tiles with TippeCanoe! 

Export your data to GeoJSON. For example with ogr2ogr or export from Qgis. 

Then use tippeCanoe to make your vector tiles. 

## Tips:
Tippecanoe only supports WGS84 and 5387 so transfrom your data to this!

Get the code form https://github.com/mapbox/tippecanoe

Or use docker:

	docker run niene/tippecanoe

	docker run -it --rm \
	  -v /tiledata:/data \
	  tippecanoe:latest \
	  tippecanoe --output=/data/output.mbtiles /data/example.geojson



# Get tiles from OSM

http://osm2vectortiles.org/
