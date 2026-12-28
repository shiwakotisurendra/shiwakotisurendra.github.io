---
description: Yearly Landsat surface temperature and vegetation maps of Chitwan, Nepal, from an automated open Python pipeline.
---

# Chitwan heat map

![Land surface temperature of Chitwan, Nepal, March to May 2025. Brighter areas are hotter.](../assets/images/chitwan-lst-2025.jpg)

*Land surface temperature, March–May 2025. Brighter is hotter; the colour scale runs from 25 to 50 °C.*

[Open the live map](https://shiwakotisurendra.github.io/geosuren/map.html){ .md-button .md-button--primary }
[View the code](https://github.com/shiwakotisurendra/geosuren){ .md-button }

## Overview

An interactive map of surface temperature and vegetation around Bharatpur and the northern part of Chitwan National Park in Nepal. A year slider compares the hot pre-monsoon season from 2015 to 2026.

The whole chain runs on open data and free infrastructure, with no Google Earth Engine account.

## How it works

1. **Search:** find Landsat 8/9 Collection 2 Level-2 scenes through the Microsoft Planetary Computer STAC API.
2. **Clean:** mask clouds pixel by pixel.
3. **Composite:** take the March–May median for each year at 30 m resolution.
4. **Publish:** GitHub Actions rebuilds the layers monthly, and Leaflet displays them.

## Results by year

| Year | Mean surface temperature (°C) | Hottest 5% above (°C) | Mean NDVI | Scenes |
|---|---|---|---|---|
| 2015 | 29.9 | 34.8 | 0.60 | 9 |
| 2016 | 32.1 | 39.4 | 0.49 | 11 |
| 2017 | 30.1 | 34.7 | 0.56 | 11 |
| 2018 | 31.5 | 36.8 | 0.53 | 11 |
| 2019 | 32.7 | 38.1 | 0.58 | 9 |
| 2020 | 29.1 | 35.7 | 0.61 | 10 |
| 2021 | 29.7 | 34.8 | 0.47 | 7 |
| 2022 | 30.7 | 35.5 | 0.61 | 19 |
| 2023 | 32.2 | 38.5 | 0.53 | 20 |
| 2024 | 31.1 | 37.2 | 0.57 | 17 |
| 2025 | 32.9 | 38.7 | 0.56 | 19 |
| 2026 | 28.2 | 32.6 | 0.60 | 22 |

These are surface temperatures, not air temperatures. The number of usable scenes differs between years, so part of the year-to-year variation comes from the weather on the days Landsat passed over.
