# Monastir University Campus — Serverless WebGIS Spatial Datasets

This repository hosts the spatial vector and raster datasets of the solar suitability and energy integration framework developed for the Monastir University Campus in Monastir, Tunisia. 

All datasets are packaged in cloud-native formats designed for serverless consumption:
* **Vector Layers:** Packaged in the **FlatGeobuf (`.fgb`)** format.
* **Raster Layers:** Packaged in the **Cloud-Optimized GeoTIFF (`.cog.tif`)** format.

## Why Cloud-Native Formats (FlatGeobuf & COG)?

Unlike traditional geospatial formats (like Shapefiles or standard GeoTIFFs), both **FlatGeobuf** and **COGs** are designed for high-performance cloud distribution. They feature internal structural indexes (Hilbert R-tree for FlatGeobuf; internal tiling and overviews for COGs) that allow GIS clients (such as QGIS, ArcGIS Pro, or MapLibre GL JS) to retrieve features and pixels dynamically using **HTTP Range Requests**. 

Rather than downloading the entire dataset, the client only queries the specific bounding box or resolution level currently visible in the map canvas. This drastically saves bandwidth, reduces latency, and enables complete serverless spatial hosting directly out of a standard web server or repository.

---

## How to Consume Datasets in QGIS

### 1. Vector Datasets (`.fgb`)
1. Copy the raw file URL of any vector dataset from the catalog below.
2. In QGIS, navigate to the top menu and select: **Layer > Add Layer > Add Vector Layer...**
3. Under **Source Type**, select **Protocol: HTTP(S), cloud, etc.**
4. Under **Protocol**, set:
   * **Protocol type:** `HTTP`
   * **URL:** *(Paste the raw GitHub URL)*
5. Click **Add**. QGIS will stream only the visible vector features as you pan and zoom.

### 2. Raster Datasets (`.tif`)
1. Copy the raw file URL of any raster dataset from the catalog below.
2. In QGIS, navigate to the top menu and select: **Layer > Add Layer > Add Raster Layer...**
3. Under **Source Type**, select **Protocol: HTTP(S), cloud, etc.**
4. Under **Protocol**, set:
   * **Protocol type:** `HTTP`
   * **URL:** *(Paste the raw GitHub URL)*
5. Click **Add**. QGIS will read the internal metadata, fetching only the required zoom pyramids and image blocks on the fly.

> [!WARNING]
> You must copy the **raw file link** starting with `https://raw.githubusercontent.com/...` instead of the main GitHub repository webpage UI link (`https://github.com/...`). Standard GitHub webpage URLs contain HTML wrapper code and will return an invalid data source error or connection timeout in QGIS.
>
> * **Correct (Raw Link):** `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/campus_buildings.fgb`
> * **Incorrect (Webpage Link):** `https://github.com/kacemamine721-star/monastir_pv_analysis/blob/main/campus_buildings.fgb`

---

## Spatial Data Catalog (EPSG:4326 / WGS 84)

All raw vector and raster layers are hosted permanently on GitHub Raw:

### Vector Datasets (FlatGeobuf)

| Dataset / File | Features | Size | Raw GitHub URL |
| :--- | :---: | :---: | :--- |
| **Campus Buildings** <br>`campus_buildings.fgb` | 195 | 155 KB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/campus_buildings.fgb` |
| **Existing Solar Panels** <br>`existing_solar_panels.fgb` | 38 | 9 KB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/existing_solar_panels.fgb` |
| **Governorate Scored Buildings** <br>`scored_buildings_governorate.fgb` | 23,785 | 12.7 MB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/scored_buildings_governorate.fgb` |
| **Monastir Schools** <br>`schools_monastir.fgb` | 76 | 82 KB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/schools_monastir.fgb` |
| **Electricity Grid (OSM)** <br>`electricity_grid.fgb` | 161 | 89 KB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/electricity_grid.fgb` |
| **Governorate Boundary** <br>`governorate_boundary.fgb` | 1 | 62 KB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/governorate_boundary.fgb` |
| **Delegations Boundaries** <br>`delegations.fgb` | 13 | 142 KB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/delegations.fgb` |
| **Campus Boundary** <br>`campus_boundary.fgb` | 1 | 1.6 KB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/campus_boundary.fgb` |

### Raster Datasets (Cloud-Optimized GeoTIFF)

| Dataset / File | Resolution / Bands | Size | Raw GitHub URL |
| :--- | :---: | :---: | :--- |
| **Campus Solar Irradiation Map** <br>`campus_solar_irradiation.tif` | 1m / 1 Band | *[Insert Size]* MB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/campus_solar_irradiation.tif` |
| **Land Cover Classification (Sentinel-2)** <br>`agripv_land_cover.tif` | 10m / 1 Band | *[Insert Size]* MB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/agripv_land_cover.tif` |
| **Digital Surface Model (DSM)** <br>`campus_dsm.tif` | 1m / 1 Band | *[Insert Size]* MB | `https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/campus_dsm.tif` |

---

## Framework Methodologies Summary

* **Governorate-Scale Agrivoltaic Suitability (AgriPV):** Land cover classification (bare soil/fallow) extracted using Random Forest classification on Sentinel-2 multi-spectral bands, evaluated using MCDA Siting (AHP) against road, grid, and slope criteria.
* **Campus-Scale Solar PV & UBEM Integration:** Buildings-only LoD1 DSM generated by intersecting extruded 1 m footprints with a DTM. Monthly global, diffuse, and direct solar irradiation modeled via GRASS GIS `r.sun`. Real-world temperature-corrected yield calculated using NOCT models.
* **UBEM Energy Demand & Indicators:** Energy demand modeled per building archetype (Classroom, Lab, Administrative, Library, Dormitory) mapped to Gross Floor Area (GFA) and validated using active solar array overlays on FSM campus blocks.

## License

This repository is licensed under the [MIT License](LICENSE).
