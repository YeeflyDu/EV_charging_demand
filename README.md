# EV Charging Demand Dataset

This repository provides the processed electric vehicle (EV) charging-demand dataset associated with the manuscript:

**Optimal Co-planning of a Distribution Network and Electric Vehicle Charging Stations with a Parking-Attendant Service Using Urban Electric Vehicle Trajectory Data**

Authors: Zhen Wang, Zhihua Wu, Cheng Chen, and Yunfei Du.

## Dataset

The downloadable file contains:

- `final_subarea_charging_demand.geojson`: charging demand and spatial geometry for 30 demand subareas.

Each feature includes a subarea identifier (`group`), its spatial geometry, and 24 hourly charging-demand fields from `demand_h00_kwh` to `demand_h23_kwh`. For example, `demand_h00_kwh` denotes the charging demand during 00:00-01:00, expressed in kWh.

## Access

After extracting the ZIP archive, the GeoJSON file can be opened directly in GIS software such as QGIS or ArcGIS, or read using software libraries that support the GeoJSON format.

## Citation

When using this dataset, please cite the associated manuscript and this repository. The full article citation will be added after publication.
