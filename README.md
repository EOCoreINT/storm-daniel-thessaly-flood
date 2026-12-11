# Storm Daniel flood mapping with Sentinel-1 radar (Thessaly, Greece, September 2023)

This project maps the flood that Storm Daniel caused on the Thessaly plain in September 2023.
It uses only **Sentinel-1 radar images**, because radar sees through the clouds that are still
there after a storm. Everything runs in **one Jupyter notebook**, `thessaly_daniel_sar.ipynb`,
with the open-source [**pygeofetch**](https://github.com/EOCoreINT/pygeofetch) library
([doi 10.5281/zenodo.22087230](https://doi.org/10.5281/zenodo.22087230)). It needs **no Google Earth Engine and no SNAP**.

![Final flood map](figures/fig_08_final_map.png)

*The final map. Blue is flood water on 7 September 2023, dark blue is permanent water and faint
orange is ground that got brighter (mostly rain-soaked fields). The red outline is the Copernicus
EMS flood map (EMSR692) and the cyan line is the Pineios river.*

---

## Key results

All numbers come from the notebook run (`results.json`).

| What | Result |
|---|---|
| Study area | 4,771 km² of the eastern Thessaly plain and the Lake Karla basin |
| Images | 56 Sentinel-1 images found; 5 dates × 2 slices used (12.7 GB) |
| **Flood water on 7 September 2023** | **386.7 km²** (about 8% of the study area) |
| Could not be observed | 1,315 km², almost all of it steep hills that were masked out |
| Agreement with Copernicus EMS (EMSR692) | overall accuracy 0.79 · kappa 0.50 · precision 0.93 · recall 0.47 · F1 0.62 · IoU 0.45 |
| Flood under other threshold methods | 216 to 467 km² in total; 322 to 415 km² for the common methods |
| Flooded area over time | 387 km² (7 Sep) → 144 (19 Sep) → 173 (1 Oct, Storm Elias) → 124 (13 Oct) |
| Exposed | 351 km² of cropland, 288 buildings, 95 km of main roads |
| By regional unit | Karditsa and Trikala 261 km² · Larissa 111 km² · Magnesia 15 km² |

**How to read the validation.**
- **Precision 0.93:** almost everything this map calls flood is also flood in the Copernicus map.
- **Recall 0.47:** the map finds about half of the Copernicus flood. Copernicus used images from
  **10 September**, three days later, while the water was still spreading. Flooded crops also look
  *brighter*, not darker, so a darkening rule cannot detect them.

---

## The study area and the event

- **The storm.** Storm Daniel brought extreme rain to central Greece from 4 to 7 September 2023.
- **The flood.** The Pineios river and its tributaries overflowed onto the Thessaly plain, Greece's
  main farming region, and the water reached the old Lake Karla basin, which was drained in 1962.
- **The second storm.** At the end of September, Storm Elias flooded parts of the same area again.

![Study area](figures/fig_01_study_area.png)

*Left: Greece, with Thessaly in red. Middle: the study area box, the Pineios river and the towns.
Right: elevation of the study area.*

---

## Method

| Step | What happens | pygeofetch tool |
|---|---|---|
| 1. Search | Find Sentinel-1 GRD images. Keep one orbit (track 102, ascending) and both slices of each date | `client.search`, `select_stack` |
| 2. Download | Download from the Alaska Satellite Facility with a NASA Earthdata login. Resumable and checksum-verified | `client.download` |
| 3. Calibration | Turn raw values into backscatter and remove thermal noise | `GRDExtractor` |
| 4. Terrain correction | Place every pixel on the map with the precise orbit and the DEM, at 20 m in UTM 34N. Very dark water pixels are kept at a −30 dB floor instead of being dropped | `sar.terrain_correct` |
| 5. Mosaic and align | Join the two slices of each date and put every image on the same grid | `preprocess.mosaic`, `preprocess.collocate` |
| 6. Speckle filter | Lee filter, 5 × 5 (the smoothness measure ENL rose from 2.9 to 7.3) | `sar.despeckle` |
| 7. Flood map | Flooded = **at least 3 dB darker in VV** and below an automatic water threshold (split-based) | `sar.flood_classify` |
| 8. Threshold test | Recompute the flood with fixed and automatic thresholds | `flood_sensitivity` |
| 9. Masks | Exclude steep slopes (> 10°), layover and shadow, permanent water, built-up land and sea | `processing.masks` |
| 10. Validation | Compare pixel by pixel with the Copernicus EMS map | `post.accuracy` |
| 11. Flood over time | Repeat for 19 Sep, 1 Oct and 13 Oct, and count how often each pixel was wet | `sar.persistence` |
| 12. Exposure | Cropland, regional units, buildings and roads inside the flood water | `post.exposure` |

### Before and after the storm

![Before and after](figures/fig_09_before_after.png)

*Top: Sentinel-1 VV backscatter before (26 August) and after (7 September) the storm. Calm water
looks dark. Bottom: both dates together, with before in red and after in green and blue.*

- **Red:** ground that turned into water.
- **Black:** water on both dates, such as Lake Karla and the sea.
- **Cyan:** ground that got brighter.
- **Gold line:** the Pineios river.

### Calibration and speckle filtering

![Calibration](figures/fig_02_calibration.png)

![Speckle filter](figures/fig_03_speckle_filter.png)

### Change detection and the flood map

![Change and flood map](figures/fig_04_flood_map.png)

*Left: change in backscatter from 26 August to 7 September (red = darker, blue = brighter).
Right: the flood classes. Grey is no data or excluded land.*

**What "got brighter" means.**
- **Mostly rain-soaked soil:** wet soil reflects more radar signal.
- **Partly flooded crops and buildings:** water at the foot of crop stems or walls bounces the
  signal back to the satellite (double bounce).

The radar cannot tell these apart, so this class is **not** counted as flood.

### How much the answer depends on the threshold

![Threshold sensitivity](figures/fig_05_sensitivity.png)

### Agreement with Copernicus EMS

![Validation](figures/fig_06_validation.png)

*Blue: flood in both maps. Red: flood only in this map. Orange: flood only in the Copernicus map.*

### Flood over time

![Flood over time](figures/fig_07_flood_over_time.png)

*Left: flooded area per date. The rise on 1 October is a new flood from Storm Elias. Right: how many
of the four post-event images saw each pixel wet. The belt between Larissa and Lake Karla stayed wet
longest.*

---

## Data

| Data | Source | Used for |
|---|---|---|
| Sentinel-1 IW GRDH (VV + VH) | ESA Copernicus, via the Alaska Satellite Facility | the flood itself |
| Copernicus DEM GLO-30 | ESA / Airbus | terrain correction, slope mask |
| ESA WorldCover 2021 | ESA | land cover, built-up and sea masks |
| JRC Global Surface Water | European Commission JRC | permanent water |
| Copernicus EMS EMSR692 | Copernicus Emergency Management Service | validation reference |
| OpenStreetMap | © OpenStreetMap contributors, via Geofabrik | rivers, towns, buildings, roads |
| NUTS 2021 regions | Eurostat GISCO | regional units |

Only Sentinel-1 is used to detect the flood. The other layers are for masking, validation and
context.

---

## How to run it

### 1. Get the code and create the environment

```bash
git clone https://github.com/EOCoreINT/storm-daniel-thessaly-flood.git
cd storm-daniel-thessaly-flood
mamba env create -f environment.yml
conda activate thessaly-sar
```

### 2. Install pygeofetch from source

The notebook needs a pygeofetch version whose `sar.terrain_correct` has the `noise_floor_db`
option. It is on the `feat/s1-grd-hazard-workflow` branch of
[EOCoreINT/pygeofetch](https://github.com/EOCoreINT/pygeofetch).

```bash
git clone -b feat/s1-grd-hazard-workflow https://github.com/EOCoreINT/pygeofetch.git ../pygeofetch
pip install -e ../pygeofetch
```

### 3. Log in to NASA Earthdata once

The Sentinel-1 downloads need a free account at https://urs.earthdata.nasa.gov.

```bash
pygeofetch auth login alaska_satellite_facility
```

pygeofetch stores the login in the system keyring, so **no password or token is ever written in
the notebook**. Searching works without a login; only downloading needs one.

### 4. Run the notebook

```bash
jupyter lab thessaly_daniel_sar.ipynb
```

1. Set `REPORT_AUTHOR` in the first cell.
2. Run All.

**Time and disk.**
- **Full run:** about 13 GB of Sentinel-1 downloads, then roughly 20 minutes of processing on a
  laptop with 16 GB of RAM.
- **Shorter run:** set `LATER_DATES = []` to process only the before and after pair (about 5 GB),
  without the flood-over-time section.

### Settings you can change (first cell)

| Setting | Default | Meaning |
|---|---|---|
| `AOI` | `(22.0, 39.3, 23.0, 39.8)` | study area: west, south, east, north |
| `PRE_DATE`, `POST_DATE` | 26 Aug and 7 Sep 2023 | before and after images |
| `LATER_DATES` | 19 Sep, 1 Oct, 13 Oct | dates for flood over time |
| `TRACK`, `PASS` | 102, ASCENDING | one viewing geometry for every date |
| `NOISE_FLOOR_DB` | −30 | keeps very dark water pixels instead of dropping them |
| `CHANGE_DB` | −3 | how much darker a pixel must get to count as flood |
| `WATER_DB` | `"auto"` | water threshold (split-based) |
| `SLOPE_MAX` | 10 | slopes steeper than this (degrees) are excluded |
| `PERMANENT_WATER` | 80 | % of time water in the JRC record that counts as permanent |

---

## What the notebook produces

| File | Content |
|---|---|
| `figures/` | every figure, numbered in order |
| `results.json` | every number used in this README |
| `report.md`, `report.pdf` | a short report written from `results.json` |
| `outputs/` | the rasters: flood map, change map, masks, agreement map (not in git) |
| `data/` | downloaded images and context layers (not in git) |

The last cell runs these checks, and all of them passed on this run:
- The before and after images are on the same grid.
- No-data pixels are never classified.
- At least four threshold methods were tested.
- Every figure was saved.
- No Earth Engine or SNAP was used.

---

## Limitations

- **One image after the storm.** It cannot catch the exact flood peak.
- **Hidden water.** Water under crops or between buildings is hard for radar to see, because it
  shows up brighter, not darker.
- **False water.** Very smooth, dry soil can look like water.
- **Blind slopes.** Steep slopes facing away from the radar cannot be seen.
- **Imperfect reference.** The Copernicus map was made from other images, three days later, and has
  its own errors. The scores measure agreement, not absolute accuracy.
- **Mixed events.** Storm Elias mixes into the October record.
- **Exposure is not damage.** "Exposed" means inside the water when the satellite passed. Radar
  gives no water depth.

---
