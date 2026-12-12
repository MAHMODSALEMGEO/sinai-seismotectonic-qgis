# sinai-seismotectonic-qgis
Seismotectonic &amp; Geospatial Characterization of the Sinai Subplate (1973-2026) using QGIS, Python, &amp; USGS Earthquake Catalog
# Seismotectonic & Geospatial Characterization of the Sinai Subplate (1973–2026)

![Sinai Seismotectonic Map](Sinai_Seismotectonic_Map_300DPI.png)

**Author:** Mahmoud Mohammed Ahmed Salem  
**Academic Background:** B.Sc. in Geophysics (First in Division) & Pre-Master Coursework in Applied Geophysics, Zagazig University  
**Portfolio:** [github.com/MAHMOUDSALEMGEO](https://github.com/MAHMOUDSALEMGEO)  

---

## 1. Project Objective
This open-source GIS project builds a reproducible seismotectonic and cartographic characterization of the **Sinai Subplate** and its active plate boundaries (**Gulf of Suez Rift**, **Gulf of Aqaba–Dead Sea Transform Fault**, and **Red Sea Triple Junction**). Initiated as a technical post-graduation expansion of a B.Sc. literature-synthesis seminar topic, this workflow integrates real instrumental earthquake catalogs (`1973–2026`) with satellite imagery and regional tectonic reference boundaries in **QGIS 3.44.15** and **PyQGIS**.

---

## 2. Data Sources & Attribution
All layers in this repository rely strictly on open, verifiable datasets and transparently cited academic literature:

1. **Instrumental Earthquake Catalog (`1973-01-01` to `2026-12-11`):**  
   - **Source:** U.S. Geological Survey (USGS) FDSN Event Web Service (`eventtype=earthquake`).  
   - **Spatial Extent:** Latitude `26.5°–32.0° N`, Longitude `32.0°–36.0° E`.  
   - **Attributes Used:** `latitude`, `longitude`, `depth`, `mag`, `time`.
2. **Satellite Basemap:**  
   - **Source:** Esri World Imagery accessed via the `QuickMapServices` plugin in QGIS.
3. **Study Area Bounds & Tectonic Context:**  
   - **Reference:** Fathy, K., Zahran, K. H., Radwan, A. H., Sabet, H. S., & Hamed, D. (2014). *Gravity observations at Sinai Peninsula and its geophysical and geodetic applications*. NRIAG Journal of Astronomy and Geophysics, DOI: `10.1016/j.nrjag.2013.12.003`.  
   - **Reference Bounds:** Latitude `27°30'–30°00' N`, Longitude `32°30'–34°55' E` (`~61,000 km²`).

---

## 3. Methodology & Tools
- **Software & Automation:** `QGIS Desktop 3.44.15`, `QuickMapServices`, and `PyQGIS` (`QgsVectorLayer`, `QgsPrintLayout`).
- **Coordinate Reference Systems:** Vector ingestion in `EPSG:4326` (WGS 84) with on-the-fly projection and layout mapping in `EPSG:3857`, overlaid with a `1° × 1°` WGS 84 coordinate grid.
- **Dual-Layer Seismic Analysis:**
  1. **Graduated Magnitude Symbology (`0.0 – 7.2`):** Displays spatial distribution and relative strength of individual events.
  2. **Magnitude-Weighted Kernel Density Heatmap (`35 km` radius at scale):** Highlights regional seismic energy concentration zones.
- **Automated Cartography (`PyQGIS`):** Programmatic generation of reproducible `.geojson` vector layers and automated `300 DPI` (`PNG` & `PDF`) print layout export including an Egypt overview inset map, filtered legend, scale bar (`0–150 km`), north arrow, and source metadata.

---

## 4. Key Geophysical & Spatial Observations
- **Transform vs. Rift Asymmetry:** Both epicenter clustering and the magnitude-weighted heatmap show dominant seismic energy concentration along the **Gulf of Aqaba–Dead Sea Transform** and the **Sinai Triple Junction**, compared to lower, more dispersed seismicity along the **Gulf of Suez Rift**.
- **Structural Alignment:** Earthquake epicenters align closely with the active NNE–SSW transform margin and NW–SE rift trend, consistent with the differential African–Arabian–Sinai subplate kinematics discussed in regional literature.

---

## 5. Repository Contents & Reproducibility
| File | Description |
| :--- | :--- |
| `Sinai_Tectonics_Seismicity.qgz` | Saved QGIS 3.44 project file with styling and print layout |
| `Sinai_Seismotectonic_Map_300DPI.png` | High-resolution (`3507 × 2480 px`, `300 DPI`) final map |
| `Sinai_Seismotectonic_Map.pdf` | Publication-ready vector/raster PDF layout |
| `sinai_earthquakes_usgs.csv` / `query.csv` | Raw USGS instrumental earthquake catalog (`1973–2026`) |
| `sinai_study_area_fathy2014.geojson` | Reference study area polygon (`~61,000 km²`) |
| `sinai_tectonic_trends.geojson` | Simplified regional tectonic reference axes |
| `sinai_geophysical_landmarks.geojson` | Key geological and geophysical reference landmarks |

**To Reproduce:** Download all files into a single local folder and open `Sinai_Tectonics_Seismicity.qgz` in **QGIS 3.x** (ensure `QuickMapServices` is installed for the satellite basemap).

---

## 6. Scientific Limitations & Academic Integrity
- **Exclusion of Proprietary Terrestrial Gravity Data:** The `950` ground gravity measurements analyzed in Fathy et al. (2014) belong to NRIAG and are not publicly distributed. Rather than tracing or fabricating values from published figures, this project strictly uses open USGS seismic data and openly cites the literature bounds.
- **Schematic Reference Overlays:** The three tectonic axes and five landmarks are simplified regional reference overlays compiled from published literature rather than field-mapped fault traces.
- **Catalog Completeness:** Global USGS catalogs are less sensitive to low-magnitude micro-seismicity (`M < 2.5`) than dense national Egyptian seismic networks; unrated/zero-magnitude catalog entries appear as `0 - 0` in the graduated legend.
