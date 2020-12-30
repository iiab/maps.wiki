## Recipe for Generating Map Regions

(For a General description see https://openmaptiles.org/docs/generate/create-custom-extract/)

1. Start with Ubuntu 20.04.1+, 400+ GB of SSD space, and 8+ GB of RAM.
2. Find a recent OSM vector rendition of the planet, in the correct .mbtiles format.  For example, there's a 83.4GB version from 2020-11-19 in https://archive.org/download/osm-vector-mbtiles, that can takes several days to download (Step 6. below).
3. Clone http://github.com/iiab/maps, https://github.com/iiab/maptools, and https://github.com/georgejhunt/extracts into /opt/iiab/.  Check out the extracts repo's iiab branch:
    ```
    sudo su -    # Run everything as root
    mkdir /opt/iiab
    cd /opt/iiab
    git clone https://github.com/iiab/maps
    git clone https://github.com/iiab/maptools
    git clone https://github.com/georgejhunt/extracts -b iiab    # Or, follow up with "git checkout -b iiab"
    ```
4. A bounding box can be selected by navigating to https://www.openstreetmap.org/export.  But Far Easier: use https://boundingbox.klokantech.com to generate the 4 latitude/longitude numbers you need (in a CSV, separated by commas) by changing the "Drag & Drop" drop-down from "MARC" to "CSV RAW" (then you can cut & paste those 4 values directly, in Step 8. below).
5. Install the Node.js packages (https://www.npmjs.com/package/@mapbox/tilelive and https://www.npmjs.com/package/node-mbtiles) as follows:
   ```
   cd /opt/iiab/extracts
   npm install
   # Line below not nec, as /opt/iiab/extracts/packages.json (with "npm install") takes care of this!?
   # npm i -g @mapbox/tilelive @mapbox/mbtiles
   ```
6. Download the (giant) aforementioned OSM vector tiles file, for the whole planet: (this will be the source data, for every .mbtiles region you extract)
   ```
   cd /opt/iiab/extracts/data
   wget https://archive.org/download/osm-vector-mbtiles/2020-10-planet-14.mbtiles 
   ```
7. Download IIAB's current map-catalog.json: <from unleashkids.org:/var/www/d.iiab.io/content/OSM/vector-tiles/map-catalog.json -->
   ```
   wget http://d.iiab.io/content/OSM/vector-tiles/map-catalog.json
   ```
8. Edit your interim/local copy of map-catalog.json to reflect the new region(s), adding or modifying any 20-line sections as necessary (that you will be extracting).  For now, only these 5 things matter: the region's name (should start with "osm-" or "sat-") and its 4 metadata fields indicating the bounding box's lat/long numbers (north, south, east, west).
9. Create a new comma separated value spec file that is used by the create-extract utility, by running "[mkcsv.py](https://github.com/iiab/maptools/blob/main/mkcsv.py) > /opt/iiab/extracts/data/iiab.csv", which in turn becomes input for [create-extracts.sh](https://github.com/georgejhunt/extracts/blob/iiab/create-extracts.sh), which in turn runs [create_extracts.py](https://github.com/georgejhunt/extracts/blob/iiab/create_extracts.py), which repeatedly calls tilelive-copy to create the individual regional subset files.
    * The format of iiab.csv can be understood by looking at legacy file [extracts.csv](https://github.com/georgejhunt/extracts/blob/master/extracts.csv) &mdash; of course we generally don't put anything in the "country" and "city" fields when generating larger extracts.
    * All programs direct their output to stdout, as you can see with mkcsv.py above, to keep you involved in naming your own output files.  **(QUESTION: does the next program down-the-line / down-the-chain sometimes need its input filename specified?)**
10. The overall chain is: determine bounding box -> map-catalog.json -> iiab.csv -> create-extracts.sh -> create_extracts.py (invokes tilelive-copy, this is the slowest step w/ Node.js etc, can take overnight!) -> desired regional extract .mbtiles file(s).    
11. George has a program that helps auto-generate some of the ~20 fields needed in map-catalog.json so that can be publicly published etc (future work, alongside the explanations at https://github.com/iiab/maps/wiki/Map-Catalog-Format-and-Definitions !)
12. The programs in the maptools repo, mostly take input from the current directory, and write to stdout (the screen).  Typical use:
    ```
    cd /opt/iiab/extracts/data
    wget http://d.iiab.io/content/OSM/vector-tiles/map-catalog.json 
    ../../maptools/mkcsv.py  # writes csv for inspection to screen
    ../../maptools/mkcsv.py > iiab.csv  # creates input file for ./create-extract.sh to use
    ```
    The ../../maptools/make_bboxes.py, and ../../check_catalog.py can safely be executed to inspect their respective outputs. The check_catalog.py now updates the values of some fields, and can be modified to make any changes to the map-catalog.json that may be desired.
13. The create-extracts.sh and create_extracts.py programs will need to be modified to specify inputs and outputs.
14. Publish/Upload all the resulting files (each .mbtiles, map-catalog.json, and others?!)