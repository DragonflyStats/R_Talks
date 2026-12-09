A self-contained R and DuckDB tutorial for performing a point-in-polygon spatial join completely inside an in-memory DuckDB instance, using Irish towns and county boundaries.

### Prerequisites & Setup

This workflow relies on `duckdb` (with its `spatial` extension) to execute the geometry operations and `sf` to handle the spatial objects on the R side.

```r
# Install packages if needed
# install.packages(c("duckdb", "DBI", "sf", "dplyr"))

library(DBI)
library(duckdb)
library(sf)
library(dplyr)

```

---

### 1. Prepare the Sample Data in R

First, set up a small data frame of Irish town coordinates (WGS 84 / EPSG:4326) and load your county shapefile. For this example, assume the shapefile is stored locally as `ireland_counties.shp`.

```r
# 1. Create a sample dataset of Irish towns (Longitude, Latitude)
towns_df <- data.frame(
  town_name = c("Mullingar", "Limerick", "Ballynacargy", "Galway", "Cork", "Kilkenny"),
  lon = c(-7.3389, -8.6267, -7.5414, -9.0568, -8.4756, -7.2448),
  lat = c(53.5259, 52.6638, 53.5750, 53.2707, 51.8985, 52.6541)
)

# 2. Load the Irish counties shapefile
# Replace with the actual path to your .shp or .gpkg file
counties_sf <- st_read("path/to/ireland_counties.shp", quiet = TRUE)

# Ensure the shapefile is in EPSG:4326 (WGS 84) to match the GPS coordinates
# (Alternatively, transform both to Irish Transverse Mercator EPSG:2157)
counties_sf <- st_transform(counties_sf, 4326)

```

---

### 2. Initialize DuckDB and the Spatial Extension

Connect to an in-memory DuckDB database and load the spatial extension. If `spatial` has never been installed on the machine, `INSTALL spatial;` downloads it automatically.

```r
# Connect to an in-memory DuckDB database
con <- dbConnect(duckdb::duckdb(), dbdir = ":memory:")

# Install and load the spatial extension
dbExecute(con, "INSTALL spatial;")
dbExecute(con, "LOAD spatial;")

```

---

### 3. Ingest Data into DuckDB

DuckDB’s `ST_Read()` function can ingest shapefiles directly from disk without needing `sf` as an intermediary, which keeps memory overhead low. For the towns data frame, register it as a virtual table in DuckDB and construct point geometries using `ST_Point()`.

```r
# 1. Register the R data frame as a view in DuckDB
duckdb::duckdb_register(con, "towns_raw", towns_df)

# 2. Create a spatial table of points in DuckDB
dbExecute(con, "
  CREATE TABLE towns_spatial AS
  SELECT 
    town_name,
    ST_Point(lon, lat) AS geom
  FROM towns_raw;
")

# 3. Load the county shapefile directly into DuckDB via ST_Read
# Note: Adjust 'COUNTY' to match the exact column name in your shapefile
dbExecute(con, "
  CREATE TABLE counties_spatial AS
  SELECT 
    COUNTY AS county_name,
    geom
  FROM ST_Read('path/to/ireland_counties.shp');
")

```

*(Note: If your shapefile is in ITM `EPSG:2157` rather than `EPSG:4326`, wrap `ST_Point(lon, lat)` in `ST_Transform(ST_Point(lon, lat), 'EPSG:4326', 'EPSG:2157', always_xy := true)` inside the SQL query so both layers share the same Coordinate Reference System).*

---

### 4. Execute the Point-in-Polygon Spatial Join

With both geometries stored natively inside DuckDB, run a standard SQL `LEFT JOIN` using `ST_Within()` (or `ST_Intersects()`).

```r
# Perform the point-in-polygon query
query <- "
  SELECT 
    t.town_name,
    c.county_name,
    ST_AsText(t.geom) AS wkt_point
  FROM towns_spatial t
  LEFT JOIN counties_spatial c
    ON ST_Within(t.geom, c.geom)
  ORDER BY t.town_name;
"

results_df <- dbGetQuery(con, query)
print(results_df)

```

---

### 5. Bring Results Back as an `sf` Object (Optional)

If you want to map or plot the joined results in R using `ggplot2` or `leaflet`, convert the DuckDB output back into an `sf` object via Well-Known Text (WKT) or Well-Known Binary (WKB), and clean up the database connection.

```r
# Convert the result back to an sf object
results_sf <- st_as_sf(results_df, wkt = "wkt_point", crs = 4326)

# Always close the connection when finished
dbDisconnect(con, shutdown = TRUE)

```

---

### Key Takeaways for Your Tutorial Readers

* **Zero-Copy Registration:** `duckdb_register()` exposes R data frames to SQL queries instantly without duplicating memory.
* **Direct Shapefile Ingestion:** `ST_Read()` leverages GDAL under the hood, allowing DuckDB to read `.shp`, `.gpkg`, or `.geojson` files straight from disk.
* **CRS Alignment:** DuckDB’s `GEOMETRY` type is CRS-agnostic—it treats coordinates as planar numbers. Always ensure both layers are projected into the same CRS (e.g., `EPSG:4326` or `EPSG:2157`) before running `ST_Within()`.
