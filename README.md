<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Novandi Resya Riandika, Geospatial Data Engineer">
</picture>

### Engineering spatial data systems beyond traditional GIS.

Spatial database engineering · Geospatial automation · Data engineering · Geospatial applications

<br>

A map is the last step of a spatial system. Most of my work happens before it: how geometry is stored and indexed, how several people edit it at once, and how each change is checked before anyone relies on it.

## About

I'm Novandi, a geospatial data engineer with a background in geodetic engineering. I manage enterprise geospatial databases, design spatial data workflows, build automation pipelines, and modernize legacy GIS infrastructure.

My project work includes a system for managing territorial boundary data, a platform for plantation sensor readings, and automated fire hotspot alerts. These are internal systems, so their code is not public.

I'm now working toward open, database-centered spatial architecture: PostGIS at the core, columnar formats for analysis, and version control for the data itself.

## Technical ecosystem

Badges and **In practice** cover the tools and methods I work with. **Exploring** covers what I'm testing in personal projects.

#### Spatial database engineering

<img src="assets/badges/postgresql.svg" height="28" alt="PostgreSQL"> <img src="assets/badges/postgis.svg" height="28" alt="PostGIS"> <img src="assets/badges/sqlserver.svg" height="28" alt="Microsoft SQL Server"> <img src="assets/badges/arcsde.svg" height="28" alt="ArcSDE">

**In practice:** enterprise geodatabases, spatial indexing, SQL optimization, versioning, MVCC and concurrency<br>
**Exploring:** Git-style branching and merging on PostGIS

#### Geospatial data engineering

<img src="assets/badges/python.svg" height="28" alt="Python"> <img src="assets/badges/sql.svg" height="28" alt="SQL"> <img src="assets/badges/gdal.svg" height="28" alt="GDAL/OGR"> <img src="assets/badges/geopandas.svg" height="28" alt="GeoPandas">

**In practice:** Shapely, GeoPackage, spatial ETL, data interoperability<br>
**Exploring:** DuckDB, Apache Parquet, GeoParquet

#### Geospatial application development

<img src="assets/badges/webgis.svg" height="28" alt="Web GIS"> <img src="assets/badges/arcgissdk.svg" height="28" alt="ArcGIS SDK"> <img src="assets/badges/restapi.svg" height="28" alt="REST APIs">

**In practice:** feature services, WMS, spatial editing<br>
**Exploring:** offline synchronization, conflict resolution

#### Infrastructure and automation

<img src="assets/badges/linux.svg" height="28" alt="Linux"> <img src="assets/badges/windowsserver.svg" height="28" alt="Windows Server"> <img src="assets/badges/git.svg" height="28" alt="Git"> <img src="assets/badges/docker.svg" height="28" alt="Docker">

**In practice:** Ubuntu, VPS infrastructure, automated data pipelines<br>
**Exploring:** agentic engineering workflows

## Selected projects

### GeoBranch

*Can a team branch and merge a map the way it branches and merges code?*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/geobranch-dark.svg">
  <img src="assets/geobranch-light.svg" width="100%" alt="One branch splits a parcel while another edits its attribute. The merge keeps both changes.">
</picture>

An experimental spatial versioning system built on PostGIS. Editors work on separate branches, and creating a branch copies no features. A three-way merge compares geometry and individual attributes, then checks the result for overlaps, gaps, and containment before a reviewer approves it.

**Built with:** PostgreSQL, PostGIS, FastAPI, React, MapLibre<br>
**Status:** working prototype, tested on synthetic data only. Not production-ready, and the code is not public yet.

<br>

### Geospatial format benchmarking

*When does moving away from Shapefile pay off, and for which operations?*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/formats-dark.svg">
  <img src="assets/formats-light.svg" width="100%" alt="Shapefile stores data in separate files, GeoPackage uses SQLite with an R-tree, and GeoParquet uses columnar row groups.">
</picture>

Repeatable experiments comparing Shapefile, GeoPackage, and GeoParquet on full reads, single-column reads, map-window queries, attribute filters, and writes, along with file size and peak memory. The results describe a format together with its reader, so a different library can change the ranking.

**Built with:** Python, GeoPandas, GDAL, PyArrow, plus a separate Rust implementation<br>
**Status:** ongoing experiments. The code is not public yet.

<br>

### Geospatial data pipelines

*How do you know a spatial dataset is safe to publish?*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" width="100%" alt="Data moves from landing to bronze, silver, and gold, then through a quality gate before publishing. Rejected records go to quarantine.">
</picture>

Automated workflows that convert source files to GeoParquet, clean and reproject geometry, and build analysis-ready tables. Rejected records are kept with the reason they failed, and a failed quality check stops the run.

**Built with:** Python, DuckDB Spatial, GDAL, GeoPandas, Prefect<br>
**Status:** the full pipeline is a local lab and is not public. Two related projects are:

- [**hotspot_fetch**](https://github.com/nrriandika/hotspot_fetch) collects NASA FIRMS fire detections for the last 24 hours, brings MODIS and VIIRS into one schema, and adds province and regency names with a spatial join.
- [**spatiolity-bot**](https://github.com/nrriandika/spatiolity-bot) is a Telegram bot that assesses weather and disaster risk for a site in Indonesia, using public data sources and optional PostGIS layers.

## Current explorations

- **Legacy modernization:** moving enterprise GIS from traditional ArcSDE architectures toward PostgreSQL and PostGIS
- **Concurrent editing:** spatial versioning, conflict resolution, and editing architectures for web and mobile
- **Modern formats:** where GeoParquet and other cloud-friendly formats fit in everyday spatial workflows
- **Agentic pipelines:** using AI agents to build and run geospatial data workflows, with validation at each step
- **Weather data:** localized rainfall forecasting, calibrated against historical observations

## Contact

I'm glad to talk about spatial databases, GIS modernization, and geospatial data engineering.

[Website](https://nrriandika.com) · [LinkedIn](https://id.linkedin.com/in/novandi-resya-riandika-163143a8) · [Email](mailto:nr.riandika@gmail.com)

<sub>This repository also contains the source code of my personal website.</sub>
