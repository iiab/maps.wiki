## Recipe for Generating Map Regions
( For a General description see https://openmaptiles.org/docs/generate/create-custom-extract/)
1. Start with a Ubuntu 20.04 vbox instance that has at least 400GB on the virtual hard drive.
1. Try to find a more recent vector rendition of the planet. I just noticed that there is a new updated 2020-10 version of the planet at 
https://archive.org/download/osm-vector-mbtiles/regions.
1. Clone http://github.com/iiab/maps, https://github.com/iiab/maptools, and https://github.com/georgehunt/extracts into /opt/iiab/. Checkout the iiab branch in the extracts repo "git checkout -b iiab".
1. A bounding box can be selected by navigating to https://www.openstreetmap.org/export. No actually, the csv at https://boundingbox.klokantech.com/ might be more useful, because you can cut and paste the values without human intervention.
1. Install the nodejs packages via https://www.npmjs.com/package/@mapbox/tilelive and https://www.npmjs.com/package/node-mbtiles.
1. Download the vector tiles for the whole planet. These will be the source for the regional abstracts you are going to generate.
1. Download the current map-catalog.json from ukids -- i.e. unleashkids.org:/var/www/d.iiab.io/content/OSM/vector-tiles/map-catalog.json.
1. Edit the map-catalog to reflect the new regions, added or modified, to reflect the the new scheme.
1. Create a new comma separated value spec file that is used by the create-extract utility. The python program in maptools mkcsv.py writes to /opt/iiab/extracts/data/iiab.csv, which in turn becomes input for create-extracts.sh, which in turn runs create_extracts.py which repeatedly calls tilelive-copy to create the individual regional subset files. The chain is: determine bounding box -> map-catlog.json -> iiab.csv -> create-extracts.sh -> create_extracts.py -> tilelive-copy -> desired regional extract.


