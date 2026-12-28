---
description: Earth observation, web GIS and funded research projects by Surendra Shiwakoti.
hide:
  - toc
  - navigation
---

# Projects

## Earth observation

<div class="project-grid" markdown>

<div class="project-card" markdown>
![Satellite-derived land surface temperature of Chitwan, Nepal, 2025](../assets/images/chitwan-lst-2025.jpg)

### [Chitwan heat map](chitwan-heat-map.md)

Interactive surface temperature and vegetation maps for 2015–2026, updated by GitHub Actions without Google Earth Engine.

`Python` `Landsat` `STAC` `Leaflet`

</div>

<div class="project-card" markdown>
![Urban heat island zones of Bharatpur, Nepal, 2021](../assets/images/bharatpur-uhi-card.jpg)

### [Urban heat in Bharatpur](bharatpur-urban-heat.md)

MSc thesis on land cover change and urban heat islands from Landsat 8 imagery, 2013–2021.

`Python` `QGIS` `Landsat 8` `Streamlit`

</div>

</div>

## Funded research

<div class="project-grid" markdown>

<div class="project-card" markdown>

### [CoSite: climate adaptation portal](cosite.md)

Geodata services and climate risk visualisation for German municipalities, at TH Köln. 2024 to present.

`Google Earth Engine` `PostGIS` `GeoServer` `GeoNode`

</div>

<div class="project-card" markdown>

### [MariData: energy-efficient ship routing](maridata.md)

Route constraints and an OpenSeaMap database for 52°North's Weather Routing Tool. 2021–2023.

`Python` `PostGIS` `REST APIs`

</div>

<div class="project-card" markdown>

### [UKIS-PySAT: satellite data access](ukis-pysat.md)

Python tools and STAC catalogues for Sentinel and Landsat imagery, at DLR. 2021.

`pystac` `AWS S3` `COG`

</div>

</div>

## Tools and code

| Project | What it does | Built with |
|---|---|---|
| [Field Survey](https://github.com/shiwakotisurendra/field-survey) | Android app for collecting points, photos and clips, offline if needed, and saving them to a GeoNode layer | React Native, Leaflet, FastAPI |
| [LST Viewer](https://github.com/shiwakotisurendra/lst-viewer) | Web app design where a user draws an area and GitHub Actions computes its Landsat surface temperature | Leaflet, Cloudflare Workers, Rasterio |
| [Leverkusen UHI Viewer](https://github.com/shiwakotisurendra/leverkusen-uhi-viewer) | Yearly summer heat island maps for 2015–2025, with a temperature series for any point you click | Google Earth Engine |

[More on GitHub](https://github.com/shiwakotisurendra?tab=repositories){ .md-button }
