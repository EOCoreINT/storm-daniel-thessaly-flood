# Flood mapping with Sentinel-1: Storm Daniel, Thessaly (September 2023)


## 1. Study area
The study area covers 4771.4 km² of the eastern Thessaly plain and Lake Karla.
![](figures/fig_01_study_area.png)

## 2. Workflow
pygeofetch 2.7.3.8. 56 Sentinel-1 images found; each date is two slices covering
100.0 % of the area together (best single slice: 56.7 %). 12.72 GB downloaded.
Calibration → terrain correction → mosaic → Lee filter (ENL 2.9 → 7.3) → change detection.

## 3. Results
**386.7 km² flooded** on 2023-09-07;
1315.0 km² could not be observed. Global Otsu admissible: False.
![](figures/fig_09_before_after.png)
![](figures/fig_04_flood_map.png)
![](figures/fig_05_sensitivity.png)

| reference   |   overall |   kappa |   precision |   recall |    F1 |   IoU |
|:------------|----------:|--------:|------------:|---------:|------:|------:|
| EMS EMSR692 |     0.787 |   0.497 |       0.927 |    0.471 | 0.624 | 0.454 |

![](figures/fig_06_validation.png)

| label      |   water_km2 |   unobserved_pct | event   |
|:-----------|------------:|-----------------:|:--------|
| 2023-09-07 |     386.728 |          26.5775 | Daniel  |
| 2023-09-19 |     144.399 |          26.5724 | Daniel  |
| 2023-10-01 |     173.244 |          26.5654 | Elias   |
| 2023-10-13 |     123.518 |          26.5786 | Elias   |

![](figures/fig_07_flood_over_time.png)

| layer      | geometry   |   n_features |   n_exposed |   n_unobserved |   area_km2 |   exposed_area_km2 |   length_km |   exposed_length_km |
|:-----------|:-----------|-------------:|------------:|---------------:|-----------:|-------------------:|------------:|--------------------:|
| buildings  | polygon    |        15713 |         288 |            530 |          5 |                  0 |       nan   |               nan   |
| main roads | linestring |         6075 |         278 |            388 |        nan |                nan |      2846.8 |                94.9 |

## 4. Limitations
One post-event image misses the flood peak; slopes facing away from the radar are blind; smooth bare fields look like water;
flooded towns get brighter, not darker; the reference maps have their own errors and dates; Storm Elias mixes into the October
record; exposure is not damage.

## 5. Reproducibility
Data, versions and checksums: `data/`, `environment.yml`; run the notebook top to bottom.
