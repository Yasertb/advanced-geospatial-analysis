# River water quality data

The river water quality examples use nitrate monitoring data from England, river water body catchments and the OS Open Rivers network. The notebooks download the source data and create the spatial datasets used in A01 and A02. Data files are not distributed with the repository.

## Run the notebooks

Clone the repository and open it in JupyterLab. Use a Python environment with NumPy, pandas, SciPy, GeoPandas, Shapely 2, Pyogrio, Matplotlib, Contextily, NetworkX, Pillow and Requests installed. An internet connection is required for downloading data and displaying online basemaps. Run the notebooks in the following order, restarting the kernel between notebooks if necessary.

| Order | Notebook | Data preparation and analysis |
| --- | --- | --- |
| 1 | [A01: Spatial Dependence](../../code/A01_Spatial_Dependence.ipynb) | Retrieve 2025 river nitrate observations, assess data quality and temporal coverage, calculate annual mean concentrations and save monitoring station geometries. |
| 2 | [D02: WFD Catchment Preparation](D02_WFD_Catchment_Preparation.ipynb) | Download the 2022 full-resolution catchment dataset, check geometry and topology, and save the validated GeoPackage. |
| 3 | [D03: River Network Preparation](D03_River_Network_Preparation.ipynb) | Download OS Open Rivers, validate links and nodes, construct the directed network and match the A01 monitoring stations to river links. |
| 4 | [A02: Spatial Neighbourhoods](../../code/A02_Spatial_Neighbourhoods.ipynb) | Use the prepared datasets to define and compare point-based, polygon-based and river-network neighbourhoods. |

Each notebook contains explanations of the methods, code and diagnostic checks. Paths are relative to the repository root. Run all cells in order within each notebook; no data directories need to be created manually.

## Generated spatial datasets

| Dataset | Local path (relative to repository root) | Layer |
| --- | --- | --- |
| Annual nitrate monitoring stations | `outputs/A01_Spatial_Dependence/River_Nitrate_2025.gpkg` | `annual_nitrate` |
| Validated river catchments | `data/river_water_quality/processed/WFD_Catchments/2022/WFD_River_Catchments_2022_Validated.gpkg` | Source layer |
| Prepared river network | `data/river_water_quality/processed/OS_Open_Rivers/OS_Open_Rivers_Prepared.gpkg` | `river_links`, `hydro_nodes` |
| Matched monitoring stations | `data/river_water_quality/processed/OS_Open_Rivers/Station_Matching/Nitrate_Stations_Matched_To_Rivers.gpkg` | `matched_stations` |

Original downloads are retained in `data/river_water_quality/raw/`. Quality checks, relationship tables and figures are written to the corresponding lesson folders in `outputs/`. Distances are calculated in the British National Grid (EPSG:27700).

## Data sources

- [Environment Agency Water Quality Archive](https://environment.data.gov.uk/dataset/8034d47a-ba8a-4978-aca0-bd5d6e870536): river nitrate as nitrogen (determinand 0117), 1 January to 31 December 2025. The API is queried in A01.
- [Environment Agency WFD River Water Body Catchments, Cycle 3, 2022 full resolution](https://www.data.gov.uk/dataset/8d618f67-7d01-4240-9915-5cda2bf1654b/water-framework-directive-wfd-river-water-body-catchments-cycle-3-classification-2022-full-reso): downloaded and validated in D02.
- [Ordnance Survey OS Open Rivers](https://www.ordnancesurvey.co.uk/products/os-open-rivers): national GeoPackage obtained through the OS Downloads API in D03.

© Environment Agency copyright and/or database right 2025. All rights reserved.

The source datasets are subject to their original licence terms, including the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Retain the source attribution and any copyright notices supplied with the downloads. OpenStreetMap basemap attribution is included on the relevant maps. See [repository licensing](../../LICENSING.md) for the distinction between course materials and third-party data.

## Reproducibility

The original nitrate analysis used 48,039 observations and retained 2,143 monitoring stations after the temporal coverage checks. The original catchment dataset contained 4,080 features. The river-network analysis used 1,784 stations accepted by the geographical matching criteria. Data providers may revise their datasets; the source metadata, download files and processing diagnostics should be retained locally if exact reproduction of a particular run is required. Results obtained from a later download may differ from those presented in the course.
