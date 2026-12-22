# Subdivision growth in Laramie County, Wyoming, by year of plat

Laramie County's plat records go back to 1870. This project uses them to date the county's growth, map the rural subdivisions outside the towns by year, measure how much of that platted land has been built on, and compare lot supply with Census building permits.

Project page: https://sandy9687.github.io/projects/laramie-subdivision-growth/

## Results

- 46,957 lots in 2,392 subdivisions platted since 1870.
- 41% of lots platted since 2000 are in rural subdivisions outside the towns, covering about 90,000 acres.
- Rural acres platted: 19,269 in the 1970s, 43,832 in the 2000s, 35,004 in the 2010s. Most of the 2010s total is one plat, Sweetgrass (2019), at 27,410 acres.
- In the 2000s, 18% of new rural parcels were 35 to 40 acres, just above the size Wyoming exempts from subdivision review.
- Build-out by about 2019 (Microsoft footprints): 73 to 85% of rural parcels platted from the 1950s to 1990s had a building, 63% of 2000s plats and 44% of 2010s plats.
- 2,315 of 8,505 rural parcels platted 1970 to 2015 (27%) had no building: 35,106 acres.
- 1990 to 2024: 14,997 lots platted against 11,957 single-unit homes permitted (1.25 lots per home). The ratio was 1.53 in the 2000s and 0.89 in the 2010s. Yearly lots and permits correlate at 0.69.

## Method

The notebook `subdivision_growth.ipynb` has one section for each step, each with a note on what it does and why.

1. **Plat records.** Subdivision (layer 15) and lot (layer 14) attributes from the county's `Laramie_County_GIS_Overlay` map service. The service returns attributes but not shapes.
2. **Rural parcels.** Unincorporated parcels from the county's `SmartGovParcels` feature service, non-personal fields only. Each parcel takes its subdivision's plat year through the subdivision code (99% match).
3. **Growth by year and decade**, split into rural and town lots.
4. **Lot sizes** by decade, including the 35 to 40 acre class.
5. **Build-out.** Microsoft US Building Footprints, one point per building, joined to parcels.
6. **Permits.** Census Building Permits Survey annual county files, 1990 to 2024.
7. **Figures and export.** Subdivisions are dissolved from parcels for the web map, so no parcel-level data is published.

## Limits

- Shapes cover only the unincorporated county.
- Plat year is the recording year, and replats can renew an old area's date.
- The footprints predate 2020, so recent build-out is a lower bound.
- Lot counts include commercial and agricultural tracts.

## Data

All public, no login needed:

- Laramie County GIS map and feature services;
- Microsoft US Building Footprints;
- Census cartographic boundaries;
- Census Building Permits Survey.

No owner names, addresses or parcel numbers are downloaded or published.

## Run it

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute subdivision_growth.ipynb
```

Downloads are cached in `data/raw/`, which is not in the repository.
