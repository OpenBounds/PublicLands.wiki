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
python ../Processing/vectorTiling.py ../tiles.mbtiles --catalog catalog.geojson
```

Uploading new tiles to s3
```
python ./Processing/upload_mbtiles.py  tiles.mbtiles s3://data.openbounds.org/publiclands/tiles/
```