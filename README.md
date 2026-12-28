# GIS mini-project: buildings close to water and ground elevation in Westervoort

## Question
How many buildings in Westervoort are close to water, and what is the ground elevation there?

This is a screening exercise. Being close to water does **not** prove that a building will flood.

## Data
- Buildings and water: OpenStreetMap, downloaded with OSMnx. Attribution: © OpenStreetMap contributors, ODbL.
- Ground elevation: AHN (Actueel Hoogtebestand Nederland), terrain model (DTM) at 0.5 m, downloaded from the PDOK Web Coverage Service. Heights are in metres relative to NAP, the Dutch height reference.

## Method
1. Downloaded building, waterway and water-area features for Westervoort, Netherlands.
2. Kept only polygon and multipolygon building footprints: 12,006 buildings.
3. Converted coordinates to EPSG:28992, the Dutch national grid in metres.
4. Made a 50 m and a 100 m buffer around all water, and counted the buildings that intersect each buffer.
5. Summarised the buildings within 100 m of water by building type, and listed the 20 largest.
6. Downloaded the AHN terrain raster for the same area and summarised its heights.

## Results
- Buildings within 50 m of water: 3,188 (26.6%).
- Buildings within 100 m of water: 6,920 (57.6%).
- Most of them are houses (3,556) and buildings tagged only as `yes` (3,239), which means the type is not recorded in OpenStreetMap. Apartments come next (49), then industrial buildings (31).
- The largest building within 100 m of water has a footprint of 6,250 m² and is tagged only as `yes`. The largest named one is Emptepol, an industrial building of 5,861 m².
- Ground elevation: minimum 7.5 m, median 10.5 m, maximum 38.0 m above NAP. 90% of the raster cells lie between 9.7 m and 12.2 m, so almost the whole town is flat. Only 1.2% of the cells are above 20 m.

![Westervoort: buildings within 100 m of water](westervoort_buildings_near_water.png)

![Westervoort: ground elevation and its distribution](westervoort_elevation.png)

## Limitation
Distance to water and the height of the open ground do not show flood risk.
A real flood-risk study also needs the flood maps, the dikes and their height, the river water level during a flood, and the height of the building floor above the ground.
A building 100 m from a ditch, on ground 11 m above NAP, is not in the same position as a building next to the IJssel.

## Files
- `gis_water_elevation_westervoort.ipynb`: the full workflow, with results and conclusion
- `westervoort_buildings_near_water.png`: map of the buildings within 100 m of water
- `westervoort_elevation.png`: elevation map and histogram
- `buildings_near_water_by_type.csv`: buildings within 100 m of water, by type
- `largest_buildings_near_water.csv`: the 20 largest buildings within 100 m of water

## Tools
Python, OSMnx, GeoPandas, Matplotlib, tifffile
