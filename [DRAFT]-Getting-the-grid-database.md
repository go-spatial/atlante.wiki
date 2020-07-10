The shape files for the GID Grid Layers can be found at the [National Geospatial-intelligence agency website](https://earth-info.nga.mil/GandG/update/index.php?action=home#tab_coord-data)

To import the data into postgres run the following commands.


1. create a new database `psql -U postgres -C "CREATE DATABASE utm_grid"`
2. enable postgis `psql -U postgres -d utm_grid -C "CREATE EXTENSION postgis;"`

go into the directory where you download the data set and run the following ogr2ogr script:
`ogr2ogr -skipfailures -f "PostgreSQL" PG:"port=5434 user=postgres dbname=utm_grid"  .`
