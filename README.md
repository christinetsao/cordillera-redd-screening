# Cordillera Azul REDD+ Screening

A satellite check on whether forest loss in Cordillera Azul National Park (Peru) and its surrounding leakage belt is consistent with the protection and baseline claimed by the Verra REDD+ project VCS-985.

Final project for ENVST 372 (NYU).

## Question
Does observed forest loss in the park and the leakage belt match what the project claims?

## Data
- Hansen Global Forest Change v1.13 (tree cover 2000, year of loss 2001–2025)
- Sentinel-2 Surface Reflectance Harmonized, cloud-masked with Cloud Score+
- Project area boundary (Verra VCS-985) and GADM 4.1 district boundaries
- Modeled baseline from the Verra Project Description (Table 3.11)

## Method
1. Build two zones: the park and the leakage belt (16 districts minus the park)
2. Sum Hansen forest loss in hectares by year and zone (forest = at least 30% tree cover in 2000)
3. Compare 2009–2018 loss with the project's modeled baseline
4. Cross-check with Sentinel-2 NDVI change, 2019 to 2024 (June–September median composites)

## Key results
- 2009–2018 loss rate: park 0.40%, belt 7.5% (18.7× lower in the park)
- Park loss was about 8% of the modeled baseline (5,415 ha vs 68,352 ha)
- Hansen loss pixels showed a much larger NDVI decline than stable forest in both zones

## Files
- `gee/` Earth Engine script
- `qgis/` QGIS project and exported maps
- `data/` loss table (CSV) and zone layers

## Links
- Verra registry page for the project: <https://registry.verra.org/app/projectDetail/VCS/985>
- Earth Engine script: <https://code.earthengine.google.com/d3ab2e2181c19f0c30f0b6ee8b7b6a12>

## Limitations
Hansen counts all tree-cover loss, not only deforestation. The leakage belt is not a matched control. This is a screening, not an audit of carbon credits.
