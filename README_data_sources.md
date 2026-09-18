# Data sources and prepared files

## Core daily weather

- **Source:** `../boulderdaily.complete.txt`, NOAA/ESRL Boulder daily-station record.
- **Analysis period:** 1898–2025. The raw file also contains 1897 documentation-era rows; the reproducible notebook begins analysis in 1898.
- **Fields:** daily maximum and minimum temperature, precipitation, snowfall, and snow cover.
- **Missing-value codes:** `-998` and `-999`; these must always be converted to missing values before calculations.

## Reported weather hazards

- **Source:** NOAA Storm Events records, filtered to Boulder County and consolidated in `boulder_storm_events.csv`.
- **Coverage:** 1996–2025; 385 reported events.
- **Prepared file:** `boulder_county_hazard_daily_1996_2025.csv` has one row per calendar day. A zero means no event in this prepared county record, not proof that no hazardous weather occurred.
- **Use:** describe event-day conditions and event types. Do **not** use changing annual counts as a direct climate trend because recording practices and coverage can change.

## Traffic crashes: impact case-study candidate

- **Official source:** Boulder County Crashes 2013–2022 ArcGIS Feature Service: https://services5.arcgis.com/eZ3AleDZdwnqtB9E/ArcGIS/rest/services/Boulder_County_Crashes_2013_2022/FeatureServer/219
- **Downloaded fields:** crash date/time, location fields, injuries, deaths, vehicles, road condition, and officer-reported weather condition.
- **Prepared files:**
  - `boulder_county_crashes_2013_2022.csv`: 10,642 incident records.
  - `boulder_county_crash_daily_2013_2022.csv`: one row per date, including zero-crash days.
  - `boulder_daily_weather_hazards_crashes_2013_2022.csv`: a date-matched analysis table joining daily station weather, reported hazards, and crash outcomes.
- **Important scope:** this is Boulder **County**, not necessarily the City of Boulder. It overlaps the weather/storm records from 2013–2022. Weather associations are observational and must not be reported as causal. Precipitation, snowfall, and snow-cover values contain missing days, so analyses of those variables must use complete cases and report the available-day count.

## Heat-related illness: not yet suitable for direct local daily analysis

- **Official starting point:** CDC Heat & Health Tracker: https://ephtracking.cdc.gov/Applications/heatTracker/
- The Tracker supplies heat-related emergency-department information by HHS region and heat-risk information by county; it does not currently provide a verified, downloadable Boulder County daily heat-illness series for this report. The public dashboard was also under planned maintenance at the time of source audit.
- **Decision:** do not use health illness as a quantitative chapter unless a Boulder County date-resolved series is obtained and documented. It may be cited as public-health context instead.
