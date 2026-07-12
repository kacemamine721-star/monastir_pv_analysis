# Monastir University Campus — Serverless WebGIS Spatial Datasets

This repository hosts the spatial datasets generated for the Monastir University Campus solar suitability and energy integration workflow. The published layers are packaged in cloud-native formats so they can be consumed directly from static hosting without requiring a dedicated GIS server.

## Overview

This project provides a serverless-ready geospatial data package for:

- solar rooftop suitability analysis,
- photovoltaic yield estimation,
- urban building energy modeling,
- and regional AgriPV suitability assessment.

The data is organized into two complementary layers:

- Vector datasets in FlatGeobuf format (.fgb)
- Raster datasets in Cloud-Optimized GeoTIFF format (.cog.tif)

## Why These Formats?

FlatGeobuf and Cloud-Optimized GeoTIFF are ideal for modern cloud-based geospatial distribution because they support efficient partial reads over HTTP. Instead of downloading an entire file, GIS clients can request only the features or map tiles needed for the current view.

This makes the workflow:

- lightweight,
- fast to load,
- bandwidth-efficient,
- and fully compatible with serverless hosting.

## Quick Start in QGIS

### Vector Layers (.fgb)

1. Copy the raw GitHub URL of the desired vector layer.
2. In QGIS, open Layer > Add Layer > Add Vector Layer.
3. Choose Source Type: Protocol: HTTP(S), cloud, etc.
4. Set the protocol to HTTP and paste the raw URL.
5. Click Add.

### Raster Layers (.tif)

1. Copy the raw GitHub URL of the desired raster layer.
2. In QGIS, open Layer > Add Layer > Add Raster Layer.
3. Choose Source Type: Protocol: HTTP(S), cloud, etc.
4. Set the protocol to HTTP and paste the raw URL.
5. Click Add.

> Important: Use the raw GitHub link rather than the standard webpage link. The correct URL should begin with https://raw.githubusercontent.com/...

---

## Spatial Data Catalog

### Vector Datasets (FlatGeobuf)

| Dataset | File | Raw GitHub URL |
|---|---|---|
| Campus boundary | [campus_boundary.fgb](WEBGIS_SERVICE/data/vector/campus_boundary.fgb) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/campus_boundary.fgb |
| Campus buildings | [campus_buildings.fgb](WEBGIS_SERVICE/data/vector/campus_buildings.fgb) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/campus_buildings.fgb |
| Delegations | [delegations.fgb](WEBGIS_SERVICE/data/vector/delegations.fgb) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/delegations.fgb |
| Electricity grid | [electricity_grid.fgb](WEBGIS_SERVICE/data/vector/electricity_grid.fgb) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/electricity_grid.fgb |
| Existing solar panels | [existing_solar_panels.fgb](WEBGIS_SERVICE/data/vector/existing_solar_panels.fgb) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/existing_solar_panels.fgb |
| Governorate boundary | [governorate_boundary.fgb](WEBGIS_SERVICE/data/vector/governorate_boundary.fgb) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/governorate_boundary.fgb |
| Schools in Monastir | [schools_monastir.fgb](WEBGIS_SERVICE/data/vector/schools_monastir.fgb) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/schools_monastir.fgb |
| Scored buildings (governorate) | [scored_buildings_governorate.fgb](WEBGIS_SERVICE/data/vector/scored_buildings_governorate.fgb) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/scored_buildings_governorate.fgb |

### Raster Datasets (Cloud-Optimized GeoTIFF)

| Dataset | File | Raw GitHub URL |
|---|---|---|
| AgriPV suitability | [agripv_suitability_cog.tif](WEBGIS_SERVICE/data/raster/agripv_suitability_cog.tif) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/agripv_suitability_cog.tif |
| AgriPV suitability tiers | [agripv_tiers_cog.tif](WEBGIS_SERVICE/data/raster/agripv_tiers_cog.tif) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/agripv_tiers_cog.tif |
| GHI at 30 m | [ghi_30m_cog.tif](WEBGIS_SERVICE/data/raster/ghi_30m_cog.tif) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/ghi_30m_cog.tif |
| PV output at 30 m | [pvout_30m_cog.tif](WEBGIS_SERVICE/data/raster/pvout_30m_cog.tif) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/pvout_30m_cog.tif |
| Corrected PV yield | [pv_yield_corrected_cog.tif](WEBGIS_SERVICE/data/raster/pv_yield_corrected_cog.tif) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/pv_yield_corrected_cog.tif |
| Rooftop suitability | [rooftop_suitability_cog.tif](WEBGIS_SERVICE/data/raster/rooftop_suitability_cog.tif) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/rooftop_suitability_cog.tif |
| Roof irradiation | [roof_irradiation_cog.tif](WEBGIS_SERVICE/data/raster/roof_irradiation_cog.tif) | https://raw.githubusercontent.com/kacemamine721-star/monastir_pv_analysis/main/roof_irradiation_cog.tif |

---

## Methodology Summary

This dataset package supports two complementary spatial workflows:

- Governorate-scale AgriPV suitability assessment using land cover classification and multi-criteria decision analysis.
- Campus-scale solar PV and urban building energy modeling, including rooftop suitability, solar yield estimation, and energy demand evaluation.

Together, these layers form a serverless-ready geospatial dataset collection suitable for planning, research, and GIS-based decision support.

---

## License

This repository is licensed under the MIT License.
