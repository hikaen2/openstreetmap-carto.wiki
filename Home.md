Welcome to the openstreetmap-carto wiki!


memo

https://switch2osm.org/serving-tiles/



```
taro@ttg016 ~> cat /etc/renderd.conf
; BASIC AND SIMPLE CONFIGURATION:

[renderd]
stats_file=/run/renderd/renderd.stats
socketname=/run/renderd/renderd.sock
num_threads=4
tile_dir=/var/cache/renderd/tiles

[mapnik]
plugins_dir=/usr/lib/mapnik/3.1/input
font_dir=/usr/share/fonts/truetype
font_dir_recurse=true

; ADD YOUR LAYERS:
[s2o]
URI=/hot/
XML=/home/taro/src/openstreetmap-carto/mapnik.xml
HOST=localhost
TILESIZE=256
MAXZOOM=20
scale=2
```

