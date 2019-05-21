1. go to https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.html
2. download the shapes file for states (latest as of writing: `cb_2017_us_state_500k.zip`)
3. extract contents of zip to folder
4. run `shp2pgsql -I -s 4326 cb_2017_us_state_500k.shp > cb_2017_us_state_500k.sql`
5. open `cb_2017_us_state_500k.sql` and each state will be listed as an insert record (see example below)

```
INSERT INTO "cb_2017_us_state_500k" ("statefp","statens","affgeoid","geoid","stusps","name","lsad","aland","awater",geom) VALUES ('54','01779805','0400000US54','54','WV','West Virginia','00','62265662566','489840834','...');
```

6. grab the data from the `geom` column to use in a migration