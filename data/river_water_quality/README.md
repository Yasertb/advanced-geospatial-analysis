# River water quality: nitrate, England, 2025

This dataset supports A01 (Spatial Dependence) and A02 (Spatial Neighbourhoods).

## Source and licence

Environment Agency Water Quality Explorer / Water Quality Archive:
- [Dataset metadata](https://environment.data.gov.uk/dataset/8034d47a-ba8a-4978-aca0-bd5d6e870536)
- API endpoint: https://environment.data.gov.uk/water-quality/data/observation

© Environment Agency copyright and/or database right 2025. All rights reserved.

The source data are made available under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). The processed dataset contains derived Environment Agency data and retains the source attribution. The repository's software and educational licences do not replace the data licence.

## Acquisition and processing

- Retrieved: 26 December 2026 (23:26 UTC).
- Requested period: 1 January to 31 December 2025.
- Determinand: 0117 (nitrate as N).
- Sample material: 2AZZ; sampling point type: F6.
- Requested CRS: EPSG:27700 (British National Grid).
- Combined observations: 48,039; distinct observation identifiers: 48,039; distinct stations: 4,634.
- Final annual dataset: 2,143 stations, after the quality and temporal coverage criteria documented in A01.

The source archive can change over time. The archived files preserve the snapshot used for the original analysis.

## File layout

| Path | Contents |
| --- | --- |
| `raw/EA_River_Nitrate_2025.csv` | Combined original observations (17 columns) |
| `raw/metadata.json` | Original retrieval metadata |
| `raw/EA_Water_Quality.zip` | Original archive, including 20 response-page CSVs, combined CSV and metadata |
| `processed/River_Nitrate_2025.gpkg` | Final point dataset; layer `annual_nitrate`, EPSG:27700 |

The files are to be uploaded separately. Until they are present, A01 can retrieve the data from the source API and A02 can read the GeoPackage produced by A01. The archived CSV avoids the full dataset download; the earlier discovery and test cells still require internet access.

## Integrity checks

The supplied CSV has 48,039 unique observation IDs. Concatenating the 20 original response pages reproduces the combined CSV's records and ordering. The GeoPackage passed SQLite integrity checks and contains 2,143 unique station IDs and no missing annual mean concentrations.

SHA-256 checksums for the supplied snapshot:

```text
51498993d81b0b3b3e22195af2fb3a0bdf7d82ead4d66bd3e10d20e589b0b76f  raw/EA_River_Nitrate_2025.csv
81114d3dffa8887efc166dac69859c4776b9af0e2e65408e12aefccc7e689892  raw/metadata.json
29a02d5c49b718f0ccf9dcf900c9429cad049c6ec22e77d80eb1582095e0ab6c  raw/EA_Water_Quality.zip
485434d71ae4ee1e71efbd1a90c100a6f4a6b0cc594b56c1fe83073859ecdee7  processed/River_Nitrate_2025.gpkg
```

The original metadata records the test query's limit of 100 and separately records the requested full-download page size of 2,500. The actual download consists of 20 response pages.
