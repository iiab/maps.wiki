#### Quickly Display Bounding Boxes for Mbtiles
1. Place the regional.mbtiles files in a direcetory, and copy the mbdir2bbox.py program into the same directory.
1. Run it "./mbdir2bbox.py"
1. This will create an ./output/ directory and write a file named bboxes.geojson to it.
1. Move the bboxes.geojson in /library/www/osm-vectory-maps/viewer/assets/ to bboxes.geojson.orig
1. Copy the new file (./output/bboxes.geojson) to the assets directory.
1. Edit the /library/www/osm-vector-maps/viewer/viewer-bundle.js by placing a line "found = true;" at Line 449.