# Forest Cover Loss Analysis (AOI 1 & AOI 2)
This project aimed to help reduce greenhouse gas emissions from deforestation and forest degradation (REDD), and to promote improved sustainable forest management, leading to emission reductions and protection of carbon stocks.
This repository contains a GIS + Remote Sensing workflow to identify and quantify forest cover loss areas (forest degradation and deforestation) in two Areas of Interest:

- **AOI 1 (Area 1)**
- **AOI 2 (Area 2)**

The workflow extracts forest loss from FACET land cover / loss classes, converts raster outputs to vector polygons, filters polygons to retain only areas **≥ 10 hectares**, and generates buffer zones around each loss polygon.

## Objectives

1. Identify forest cover loss polygons (degradation and deforestation) in **AOI 1** and **AOI 2**.
2. Retain only loss polygons with area **≥ 10 ha**.
3. Generate buffer zones around each eligible polygon:
   - 200 m
   - 500 m
   - 1 km
   - 10 km
4. Produce summary statistics and export tables (CSV/XLSX) and map outputs (PDF/PNG).

## Data Sources

- **FACET** (Forests of Central Africa Evaluated by Remote Sensing): raster classes representing land cover and forest loss.
- Administrative boundary layers used to delineate **AOI 1** and **AOI 2**.

> Note: Raw datasets may be restricted. This repo is structured to support reproducibility with or without publishing the raw rasters.

## Tools

- **ArcGIS/QGIS** for GIS processing
- **ENVI** for remote sensing processing
- Optional open-source equivalents:
  - GDAL / Rasterio
  - GeoPandas / Shapely
  - QGIS

## Methodology Summary

### 1) AOI Delineation
AOI boundaries are created from administrative units grouped to form two study basins:
- **AOI 1**
- **AOI 2**

Outputs:
- `data/processed/aoi*_boundaries.gpkg`

### 2) Extract Forest Loss Classes (FACET)
From the FACET land cover scheme, only loss-related classes are retained:
- Loss in **primary forest**
- Loss in **secondary forest**
- Loss in **wooded savanna**

These are merged into a single "forest loss" layer (degradation + deforestation).

### 3) Post-classification Processing
Loss rasters are cleaned using:
- filtering / sieving (remove small isolated pixels)
- smoothing
- grouping of contiguous loss areas

### 4) Raster-to-Vector Conversion
The cleaned forest loss raster is converted to vector polygons.

Outputs:
- `data/processed/aoi1_loss_polygons.gpkg`
- `data/processed/aoi2_loss_polygons.gpkg`

### 5) Filter by Minimum Area (≥ 10 ha)
Only polygons with area **≥ 10 hectares** are kept.

Outputs:
- `data/processed/aoi1_loss_polygons_10ha.gpkg`
- `data/processed/aoi2_loss_polygons_10ha.gpkg`

### 6) Buffer Generation
Buffers are created around each polygon:
- 200 m
- 500 m
- 1 km
- 10 km

Because larger buffers can overlap heavily when loss polygons are contiguous, buffer sizes are assessed for practical usability. In many mapping contexts, **200 m** buffers provide the best balance between precision and interpretability.

Outputs:
- `data/processed/buffers_200m.gpkg`
- `data/processed/buffers_500m.gpkg`
- `data/processed/buffers_1km.gpkg`
- `data/processed/buffers_10km.gpkg`

### 7) Statistics & Reporting
Area statistics are computed per AOI and exported as tables.

Outputs:
- `data/exports/aoi1_stats.xlsx`
- `data/exports/aoi2_stats.xlsx`
- `outputs/tables/summary_aoi1.md`
- `outputs/tables/summary_aoi2.md`

## Key Results (from the original study run)

- **AOI 1 total area:** 11,254,680 ha  
- **AOI 2 total area:** 15,704,936.28 ha  
- **AOI 1 loss polygons ≥ 10 ha identified:** 2,511  
- **AOI 2 loss polygons ≥ 10 ha identified:** 6,277  

## Reproducible Workflow

Run scripts in order:

1. `scripts/01_define_aoi.py`
2. `scripts/02_extract_loss_classes.py`
3. `scripts/03_raster_to_vector.py`
4. `scripts/04_filter_min_10ha.py`
5. `scripts/05_generate_buffers.py`
6. `scripts/06_compute_statistics.py`

## Outputs

- Maps: `outputs/maps/`
- Tables: `outputs/tables/`
- Processed layers: `data/processed/`

## Suggested Citation

If you use this workflow, please cite it as below.
authors:
  - family-names: Cedric
    given-names: Singa
date-released: 2026
version: 1.0
repository-code: https://github.com/csinga/Forest-Cover-Loss-Analysis-GIS-Project/tree/main

## Author

**Cedric**
