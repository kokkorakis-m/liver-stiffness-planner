# Liver Stiffness Planner

## Overview

Interactive page on who should undergo liver stiffness measurement (LSM) first. For a patient, it applies a proposed strategy, the 2023 guidance of the American Association for the Study of Liver Diseases (AASLD), and the 2026 pathway of the American Gastroenterological Association (AGA). For every US county and state, it shows how many adults would undergo LSM under each and how many of them have elevated stiffness.

https://kokkorakis-m.github.io/liver-stiffness-planner/

Definitions and methods are on the Methods page (`?view=methods`). All values are national or area-level estimates. The results have not been peer reviewed.

## Running locally

The site is static and has no dependencies. Serve the folder and open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Files

| File | Contents |
|---|---|
| `index.html` | Page, styles, and code |
| `data/counties.csv`, `data/states.csv` | Estimates with 95% confidence intervals |
| `data/places.json` | The same estimates as read by the page, and the cities of the search field |
| `data/study.json` | National results of the survey |
| `data/shapes.json` | County boundaries (TopoJSON, projected, with Alaska and Hawaii as insets), keyed by FIPS code |

## Links to a view

| Address | View |
|---|---|
| `?county=22071` | County, by FIPS code |
| `?state=MS` | State, by postal abbreviation |
| `?view=counties` | Map of all counties |
| `?view=methods` | Methods, definitions, downloads, and citation |

## Data fields

### `data/places.json`

| Field | Description |
|---|---|
| measures | Order of the numbers: `aasld` (AASLD 2023 guidance), `aga26` (AGA 2026 pathway), and `first` (first priority under the proposed strategy), each with `selected` (adults undergoing LSM) and `identified` (those with elevated stiffness) |
| nation | Adults, distance, numbers |
| states | FIPS code, name, postal abbreviation, adults, distance, numbers |
| counties | FIPS code, name, adults, distance, numbers |
| cities | Name, state, FIPS code of the county |

Distance: adults needing LSM under AASLD 2023 guidance who reside more than 25 miles from the nearest clinician known to perform it (%); 0 and 100 mean none and all, and other values are limited to 0.1 to 99.9. Numbers: per 1,000 adults, as estimate, lower limit, and upper limit of the 95% confidence interval.

### `data/study.json`

| Field | Description |
|---|---|
| groups | Adults with a stiffness of 8 kPa or more (%), with 95% confidence interval, by fibrosis-4 index (FIB-4), diabetes, and body mass index (BMI) |
| nation | Adults undergoing LSM and identified, per 1,000 adults, and adults identified in millions |
| change | Proposed strategy compared with each guideline (%) |

Groups: `high` and `middle` are adults with diabetes or obesity and a high or indeterminate FIB-4, and `aga26` those for whom only the AGA 2026 pathway recommends LSM. In the others, FIB-4 is low: `both` is diabetes with a BMI of 35 or more, `diabetes_` and `none_` are adults with and without diabetes, followed by the lower limit of the BMI class (0 for a BMI below 30).

## Sources

- National Health and Nutrition Examination Survey, 2017 to 2023. https://wwwn.cdc.gov/nchs/nhanes/
- American Community Survey 5-year estimates, 2020 to 2024. https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/
- CDC PLACES, 2025 release (https://data.cdc.gov/d/cwsq-ngmh) and, for Kentucky and Pennsylvania, 2024 release (https://data.cdc.gov/d/ai6z-tcin)
- Medicare Physician & Other Practitioners, by Provider and Service, 2024. https://data.cms.gov/provider-summary-by-type-of-service/medicare-physician-other-practitioners/medicare-physician-other-practitioners-by-provider-and-service
- CMS Doctors and Clinicians National Downloadable File, November 2026. https://data.cms.gov/provider-data/dataset/mj5m-pzi6
- Census Gazetteer files, 2024. https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2024_Gazetteer/
- Census cartographic boundary files, 2022. https://www2.census.gov/geo/tiger/GENZ2022/shp/
- NCHS urban-rural classification scheme for counties, 2023. https://www.cdc.gov/nchs/data-analysis-tools/urban-rural.html
- AASLD 2023 guidance (https://doi.org/10.1097/HEP.0000000000000323) and AGA 2026 pathway (https://doi.org/10.1053/j.gastro.2026.01.047)
- FIB-4 (https://doi.org/10.1002/hep.21178) and its cutoff in older adults (https://doi.org/10.1038/ajg.2016.453)

Version 1.0, December 24, 2026.
