# earthquake-spatial-analysis

**Spatial Data Science — ITU Lahore | Spring 2023**
**Muhammad Haider Mustafa | BSCS19032**
**Supervisor: Dr. Adnan Siddique**

> **Code availability:** Source code is not publicly available — the project notebooks are part of a submitted university assignment. This repository documents the methodology, datasets, and findings for professional review.

---

## Project

**Uncovering Spatial Patterns of Earthquake Epicenters and Analyzing Seismic Behaviour**

An Exploratory Spatial Data Analysis (ESDA) study of global earthquake epicenter data, examining whether earthquake depth and magnitude exhibit spatial clustering, and whether those clusters align with known tectonic fault lines.

---

## Problem Statement

Earthquake prediction and preparedness has been a global challenge. This ESDA-based project explores spatial patterns in earthquake occurrence data — specifically, whether earthquake epicenters with similar depth or magnitude values cluster spatially, and how those clusters relate to active fault line geography.

---

## Datasets

| Dataset | Source | Description |
|---|---|---|
| Global GIS Earthquake Epicenters (1973–2003) | Harvard Spatial Data Repository | Global earthquake epicenter coordinates with magnitude and depth values |
| GEM Global Active Faults Database | Global Earthquake Model (GEM) | Comprehensive global dataset of active fault traces of seismogenic concern |

---

## Methodology

```
Raw Data
    ↓
Data Cleaning & Wrangling (Pandas / GeoPandas)
    ↓
Visualisation
   ├── Seaborn — magnitude histogram
   ├── Folium — density/choropleth map of magnitude-intensive regions
   └── Matplotlib — scatter plots and spatial distributions
    ↓
Spatial Autocorrelation Analysis (PySAL / ESDA)
   ├── Global Moran's I  — measures overall spatial clustering tendency
   ├── Geary's C         — alternative global autocorrelation metric
   └── LISA Clustering   — Local Indicators of Spatial Association
                           (identifies local cluster types: HH, LL, HL, LH)
```

---

## Results

### Global Spatial Autocorrelation

| Metric | Variable | Value | p-value | Interpretation |
|---|---|---|---|---|
| **Moran's I** | Depth | **0.89** | 0.001 | Strongly clustered |
| **Moran's I** | Magnitude | **0.73** | 0.001 | Strongly clustered |
| **Geary's C** | Depth | **0.11** | 0.001 | Strongly clustered |
| **Geary's C** | Magnitude | **0.27** | 0.001 | Strongly clustered |

Both depth and magnitude are significantly spatially clustered (p < 0.001). Moran's I of 0.89 for depth and 0.73 for magnitude confirm strong positive spatial autocorrelation — nearby earthquakes tend to have similar depth/magnitude values.

### LISA Clustering

- **Depth:** LISA maps show high-high clusters (deep earthquake zones) that closely align with known tectonic fault line patterns
- **Magnitude:** LISA maps show low-low clustering on fault line patterns — large-magnitude events are more spatially dispersed than depth values

These findings are consistent with seismological theory: fault zones concentrate seismic activity by depth, while high-magnitude events are more broadly distributed across fault systems.

---

## Tech Stack

| Category | Tools |
|---|---|
| **Language** | Python |
| **Geospatial** | GeoPandas, PySAL, ESDA, Shapely |
| **Visualisation** | Folium, Seaborn, Matplotlib |
| **Data** | Pandas, NumPy |
| **Projections** | EPSG:4326 (WGS84), EPSG:3857 (Web Mercator) |

---

## Skills Demonstrated

- Exploratory Spatial Data Analysis (ESDA)
- Global and local spatial autocorrelation (Moran's I, Geary's C, LISA)
- Geospatial data processing with GeoPandas and Shapely
- Interactive choropleth and density mapping with Folium
- Spatial analysis interpretation and domain contextualization

---

## Course Context

| Field | Details |
|---|---|
| **Course** | Spatial Data Science |
| **Institution** | Information Technology University (ITU), Lahore |
| **Semester** | Spring 2023 |
| **Supervisor** | Dr. Adnan Siddique |
| **Student** | Muhammad Haider Mustafa (BSCS19032) |
