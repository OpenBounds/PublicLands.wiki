Generating GeoJSON files from sources

```
git submodule init
git submodule update
rm -rf generated/*
DOWNLOAD_CACHE=cache python ./Processing/process.py sources/ generated
```

Generating tiles from GeoJSON
```
cd generated
../Processing/vectorTiling.py ../tiles.mbtiles --catalog catalog.geojson
```
