## Recipe for Generating Map Regions
* Start with a Ubuntu 20.04 vbox instance that has at least 400GB on the virtual hard drive.
* Try to find a more recent vector rendition of the planet. I just noticed that there is a new updated 2020-10 version of the planet at https://archive.org/download/osm-vector-mbtiles/2020-10-planet-14.mbtiles.
* Clone http://github.com/iiab/maps and https://github.com/georgejhunt/maptools into /opt/iiab/.
* A bounding box can be selected by navigating to https://www.openstreetmap.org/export#map=2/41.5/-105.2
* Install the nodejs packages via https://www.npmjs.com/package/@mapbox/tilelive and https://www.npmjs.com/package/node-mbtiles.
* Download the vector tiles for the whole planet. These will be the source for the regional abstracts you are going to generate.

