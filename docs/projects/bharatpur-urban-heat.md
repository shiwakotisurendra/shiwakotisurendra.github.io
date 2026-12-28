---
description: MSc thesis on urban growth and urban heat island effects in Bharatpur, Nepal, from Landsat time series.
---

# Urban growth and heat in Bharatpur

![Urban heat island zones of Bharatpur in 2021](../assets/images/bharatpur-uhi-2021.jpg)

[Read the thesis](https://doi.org/10.13140/RG.2.2.23684.90248){ .md-button .md-button--primary }
[View the code and maps](https://github.com/shiwakotisurendra/Master-thesis-Surendra){ .md-button }

## Overview

Bharatpur is a fast-growing metropolitan city in southern Nepal. For my MSc in Geoinformatics at the University of Münster, I used Landsat 8 images from 2013 to 2021 to study how its land cover changed and where urban heat islands formed.

**Supervisor:** Prof. Edzer Pebesma

**Tools:** Python (GDAL, GeoPandas, Rasterio, pandas), QGIS

## Method

1. Classified each image into forest, water, built-up, agriculture and uncultivated land with supervised classification.
2. Retrieved land surface temperature with a single-window algorithm.
3. Divided the city into heat island zones using temperature thresholds.
4. Compared temperature with vegetation and moisture indices to look for driving factors.

## Findings

- Built-up and uncultivated land expanded rapidly, replacing forest and farmland.
- Dense clusters of built-up and uncultivated land formed the strongest heat island zones.
- Water, forest and farmland, which hold more moisture, stayed largely outside the heat islands.

## Maps

![Land surface temperature of Bharatpur in 2021](../assets/images/bharatpur-lst-2021.jpg)

*Land surface temperature, 2021.*

![Land cover of Bharatpur in 2021](../assets/images/bharatpur-lulc-2021.jpg)

*Land cover, 2021.*
