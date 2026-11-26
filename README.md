# Sentinel-1 SAR and Machine Learning Flood Mapping and Prediction: Bayelsa State, Nigeria

**Recurrent Flood Mapping and Inundation Frequency Analysis in Bayelsa State, Nigeria, Using Sentinel-1 SAR Data and Machine Learning Prediction**

**Authors:** Adebayo Ilias Akinola and Olamilekan Ibitoye

**Affiliation:** Department of Surveying and Geoinformatics, Federal University of Technology, Akure (FUTA), Nigeria

An end to end remote sensing and machine learning pipeline that maps, explains, and forecasts flood risk across Bayelsa State (about 9,807 km², Niger Delta). It uses Sentinel-1 SAR imagery, a Random Forest classifier, an LSTM forecaster, and multi source validation. This repository accompanies the manuscript in `PAPER_DRAFT.md`.

![Study area map of Bayelsa State](figures/study_area.jpg)

## Why this is hard

Standard SAR flood mapping assumes flooding appears as a drop in radar backscatter, because open water is smooth and reflects the signal away from the sensor. In the Niger Delta's mangrove and swamp forest the opposite happens. Flooded vegetation causes double bounce scattering: the signal bounces off the water surface and the tree trunks back to the sensor, so backscatter increases during flooding.

In this study the dominant forest class (about 94% of sampled pixels) showed a backscatter increase of 0.36 dB between the 2022 flood composite and the dry season baseline. A classifier built only on the textbook assumption that flood means dark would be expected to miss flooded vegetation. The classifier here uses a multi feature design and an explicit wetland exclusion step to handle both signatures.

## Results

| Component | Headline result |
|---|---|
| Random Forest flood classification | 74.6% held out accuracy, kappa 0.493 (70/30 split, balanced classes) |
| Independent validation (Sentinel-2 NDWI) | 98.0% agreement on open water. Overall agreement is lower (kappa 0.221), which is expected because NDWI cannot see flooded vegetation double bounce |
| Wet season flood frequency (2015 to 2025) | Mean frequency of 51.5% across valid pixels, from 44 wet season monthly classifications. Permanent water (6.2% of the state) and persistent wetland (a further 16.3%) are masked out |
| LSTM backscatter forecasting | MAE 0.116 dB and R² 0.895 on the 2024 to 2025 test period, about 22% better than a persistence baseline |
| Geospatial prioritization | Yenagoa, Brass, and Kolokuma/Opokuma rank highest by population weighted flood exposure, with corridor level embankment siting within each |

## Maps and figures

### Wet season inundation frequency (2015 to 2025)

The fraction of sampled wet season months (August to November) in which each pixel was classified as flooded, with permanent water and persistent wetland masked out.

![Wet season inundation frequency map](figures/flood_frequency_map.jpg)

### Classified flood extent for the documented flood years (2019, 2020, 2022)

![Classified flood extent for 2019, 2020 and 2022](figures/flood_extent_2019_2020_2022.jpg)

### LSTM zonal flood risk index by LGA

![LSTM flood risk index by local government area](figures/lstm_risk_index_by_lga.jpg)

### 2026 to 2030 no trend baseline

This is a reference line built from historical climatology. It is not a prediction of 2030 conditions, and it excludes climate change, sea level rise, and land use change.

![Statewide flood risk index by calendar month, 2026 to 2030 baseline](figures/baseline_flood_risk_chart.png)

### Priority local government areas

![Priority LGAs identified by the composite ranking](figures/priority_lgas.jpg)

### Priority embankment corridors

Corridors are pixels with wet season flood frequency of 0.6 or more and within 500 m of a permanent water channel, shown for the three highest priority LGAs.

![Priority embankment corridors in Yenagoa, Kolokuma/Opokuma and Brass](figures/embankment_corridors.png)

## Methodology

1. **SAR processing.** Sentinel-1 GRD IW (VV and VH), ascending orbit 103, Refined Lee speckle filtering, and despeckled flood event and dry baseline composites.
2. **Random Forest classification and inundation frequency.** The feature stack is VV, VH, the VH minus VV difference, three GLCM texture bands, and DEM slope. Training labels are generated semi automatically from SAR anomaly thresholds. Elevation and river distance are used only to constrain label generation and are not classifier features, because including them caused feature leakage (a spurious 100% resubstitution accuracy). Monthly classifications are aggregated into an 11 year chronic flood frequency map.
3. **LSTM forecasting.** Zonal (LGA level) monthly VV, VH and rainfall time series, a 6 month lookback, and a chronological train and test split. The model is extended to a flat 2026 to 2030 climatological baseline and then downscaled to pixel resolution.
4. **Multi source validation.** Sentinel-2 NDWI cross check, NEMA and SEMA disaster record cross check, and Cohen's kappa.
5. **Geospatial intelligence.** Population weighted LGA priority ranking (WorldPop 2020) and pixel level embankment corridor siting.

Full detail on every design decision is in `PROJECT_PLAN.md`. A plain language index of every script is in `CODE_SUMMARY.md`.

## Repository structure

| Folder or file | Contents |
|---|---|
| `src/` | Reusable modules: SAR processing, feature engineering, classification, Earth Engine utilities |
| `scripts/` | Phase by phase pipeline scripts (plain .py files, run in order, not Jupyter notebooks) |
| `data/` | AOI boundary, LGA polygons, Random Forest training samples, LSTM time series |
| `figures/` | Maps and charts shown in this README |
| `outputs/tables/` | Result tables in CSV format |
| `outputs/geotiffs/` | Classified and forecast rasters (regenerated locally, not tracked) |
| `outputs/models/` | Trained LSTM weights (regenerated locally, not tracked) |
| `PROJECT_PLAN.md` | Full project log: methodology, decisions, and reasons |
| `PAPER_DRAFT.md` | The paper in Markdown |
| `CODE_SUMMARY.md` | One sentence purpose for every script |
| `FORECAST_COMPARISON_REPORT.md` | 2026 to 2030 baseline versus observed, with charts |

Large regenerable outputs (raw SAR composites, the consolidated GeoPackage, the trained .keras model) are excluded from version control. They can be reproduced by re running the scripts, which pull directly from Google Earth Engine.

## Tech stack

Python, Google Earth Engine (earthengine-api, geemap), scikit-learn (Random Forest), TensorFlow and Keras (LSTM), rasterio and geopandas (geospatial I/O), and QGIS compatible GeoPackage output.

## Reproducing

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
earthengine authenticate
```

On macOS or Linux, activate the environment with `source venv/bin/activate`. Run the scripts in `scripts/` in the order grouped in `CODE_SUMMARY.md` (Phase 1 to Phase 5). Each one is a standalone .py script.

## Study scope

Sentinel-1 provides reliable coverage over the Niger Delta from 2015 onward, so all SAR analysis starts in 2015, with 2019, 2020, and 2022 as the primary documented flood years, cross checked against NEMA and SEMA disaster records. The 2012 Nigeria flood predates usable SAR coverage and is used only as background motivation, not as a modeling target.

## Limitations

1. Training labels were generated semi automatically with no manual digitizing, so the 74.6% accuracy reflects both label noise and a harder classification problem in mangrove and swamp forest.
2. NDWI cannot detect flooded vegetation double bounce, so kappa against Sentinel-2 is low (0.221) by design. The 98.0% figure applies to open water only.
3. The LSTM forecasts zonal backscatter, not classified flood extent, and it underpredicts the sharp September to October peak.
4. The 2026 to 2030 products are a no trend baseline and a statistical downscaling, not independent forecasts.
5. Sentinel-2 validation used a single date (3 November 2022), with possible residual cloud contamination.

## Citation

Akinola, A. I., and Ibitoye, O. *Recurrent Flood Mapping and Inundation Frequency Analysis in Bayelsa State, Nigeria, Using Sentinel-1 SAR Data and Machine Learning Prediction.* Federal University of Technology, Akure.

## License

MIT License. See the `LICENSE` file.
