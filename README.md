# Wildfire & Landscape Resilience Interagency Tracking System (ITS)

## Overview

The **Wildfire & Landscape Resilience Interagency Tracking System (ITS)** is a data integration and processing workflow developed for the California Wildfire and Forest Resilience Task Force. It consolidates, standardizes, validates, and enriches wildfire and landscape resilience management activity data from federal, state, and timber industry sources using GeoPandas and GDAL.

This repository uses git tagging to handle versioning. To pull historical version (ITS V2.0, ITS V2.2, etc):

```bash
git clone https://github.com/WLRDataHub/ITS-Data-Processing-GeoPandas.git
cd ITS-Data-Processing-GeoPandas
git fetch --tags
git checkout v2.0.0
```


## Features

- Data standardization according to the California Wildfire and Forest Resilience Task Force schema
- Automated spatial enrichment with reference attributes (vegetation cover type, land ownership, county, Task Force region, Wildland-Urban Interface (WUI), and year)
- End-to-end Quality Assurance / Quality Control (`InputQAQC`, `AppendQAQC`, and `OutputQAQC`)
- Interactive **Jupyter Notebook workflow** (recommended) tailored for the National Data Platform (NDP) and local use, backed by modular Python scripts
- Activity and Footprint reporting in ESRI File Geodatabase (`.gdb`) format along with Excel/CSV comparison summaries

---

## Prerequisites & Installation

### Option 1: Local Python Setup (Recommended for Local Users)

**Docker is completely optional.** If you are running locally or in an existing Python environment, you do **not** need Docker—simply install the Python dependencies from `requirements.txt`.

1. **Prerequisites**
   - Python 3.x
   - GDAL (with `OpenFileGDB` / `FileGDB` driver support; see [GDAL Download Guide](https://gdal.org/download.html)). For Linux/Ubuntu environments that need GDAL 3.8.4 compiled with Esri FileGDB API support, a helper script [`NDP_install_gdal_filegdb.sh`](NDP_install_gdal_filegdb.sh) is provided.

2. **Clone the repository**
   ```bash
   git clone https://github.com/WLRDataHub/ITS-Data-Processing-GeoPandas.git
   cd ITS-Data-Processing-GeoPandas
   ```

3. **Install required Python packages**
   ```bash
   pip install -r requirements.txt
   ```

   If you plan to run the Jupyter notebooks or multithreaded append steps locally, you may also want:
   ```bash
   pip install jupyter dask-geopandas pyyaml xlsxwriter
   ```

### Option 2: Docker Setup (Optional — National Data Platform / NDP Environment)

The included [`Dockerfile`](Dockerfile) is **completely optional** and is intended for setting up the **National Data Platform (NDP)** runtime environment (Ubuntu 22.04 with GDAL 3.8.4, Esri FileGDB API support, and all Python dependencies pre-installed).

- **On NDP launch**, you do not need to run Docker commands manually—simply enter the container image **pramonettivega/padl-gdbfile:v1** in the **"Bring your own image"** option when launching your NDP workspace.

---

## Data Processing Workflow

The ITS data processing pipeline consists of **6 sequential steps** (note: there is **no longer a Transform step**):

1. **InputQAQC** — Validate raw agency inputs (file types, layer names, geometry types, required schema fields, unique IDs, geometry validity, and activity attributes).
2. **Enrich Agency Data** — Standardize each agency's dataset to the Task Force schema and enrich with vegetation, land ownership, county, Task Force region, WUI classification, and year.
3. **Append** — Combine all enriched agency layers by geometry type (`point`, `line`, `polygon`), reapply domain standardization and `COUNTS_TO_MAS`, clip to the California state boundary (while retaining nonspatial Timber Industry records), and evaluate `CORE_CRITERIA`.
4. **AppendQAQC** — Run automated QA/QC assertions on the appended point, line, and polygon layers (geometry validity, mandatory fields, `ACTIVE` status rules, activity category logic, and null-value thresholds).
5. **Activity and Footprint Report** — Generate the **Activity Report** (reported effort/acres by agency and activity) and **Footprint Report** (non-overlapping treated geographic area by year).
6. **OutputQAQC** — Validate final Activity and Footprint outputs and compare them against previous releases via Excel pivot tables and CSV difference summaries.

---

## Primary Recommended Workflow: Jupyter Notebooks (`notebooks/`)

Running the **`NDP_ITS` and QAQC Jupyter notebooks** in [`notebooks/`](notebooks/) is the **primary recommended workflow**. The `NDP_ITS` enrichment notebooks support downloading input and reference datasets directly from Pelican/OSDF storage or Box shared links (`utils/download_from_box.py`), unzipping geodatabases, running enrichment, and writing standardized outputs.

### Step 1: InputQAQC
- **Notebook:** [`notebooks/InputQAQC.ipynb`](notebooks/InputQAQC.ipynb)
- **What it does:** Loads input file paths from `config.yaml` and validates raw datasets for CNRA (Point, Line, Polygon, Project, Activity), USFS (Regions 04, 05, 06), IFPRS, Timber Industry Spatial, Timber Industry Nonspatial, and CalTrans (Activity and Treatment). Checks file extensions, layer existence, geometry types, required columns, unique IDs, geometry validity, and activity status/quantity thresholds.

### Step 2: Enrich Agency Data
Run the corresponding `NDP_ITS` enrichment notebook for each agency dataset:

| Agency / Data Source | Notebook | Output Geometry |
| :--- | :--- | :--- |
| **IFPRS** (U.S. Dept. of Interior) | [`notebooks/NDP_ITS_IFPRS_enrichment.ipynb`](notebooks/NDP_ITS_IFPRS_enrichment.ipynb) | Polygon |
| **USFS** (FACTS Regions 04, 05, 06) | [`notebooks/NDP_ITS_USFS_enrichment.ipynb`](notebooks/NDP_ITS_USFS_enrichment.ipynb) | Polygon |
| **CNRA** (CA Natural Resources Agency) | [`notebooks/NDP_ITS_CNRA_enrichment.ipynb`](notebooks/NDP_ITS_CNRA_enrichment.ipynb) | Point, Line, Polygon |
| **CalTrans** (Vegetation Management) | [`notebooks/NDP_ITS_CalTrans_enrichment.ipynb`](notebooks/NDP_ITS_CalTrans_enrichment.ipynb) | Line |
| **PFIRS** (CARB Prescribed Fire) | [`notebooks/NDP_ITS_PFIRS_enrichment.ipynb`](notebooks/NDP_ITS_PFIRS_enrichment.ipynb) | Point / Polygon |
| **Timber Industry (Spatial)** | [`notebooks/NDP_ITS_Timber_Industry_enrichment.ipynb`](notebooks/NDP_ITS_Timber_Industry_enrichment.ipynb) | Polygon |
| **Timber Industry (Nonspatial)** | [`notebooks/NDP_ITS_Timber_Nonspatial_enrichment.ipynb`](notebooks/NDP_ITS_Timber_Nonspatial_enrichment.ipynb) | Point |

- **Optional Visualization:** Use [`notebooks/NDP_enrichment_visualization.ipynb`](notebooks/NDP_enrichment_visualization.ipynb) to inspect any enriched dataset with interactive maps and summary charts by agency, activity type, and vegetation type.

### Step 3: Append
- **Notebook:** [`notebooks/NDP_ITS_Append.ipynb`](notebooks/NDP_ITS_Append.ipynb)
- **What it does:** Discovers all enriched geodatabase layers in the target directory, concatenates them by geometry type (`appended_poly`, `appended_line`, `appended_point`), clips features to the California boundary using `dask-geopandas` (re-attaching nonspatial Timber Industry records), evaluates `CORE_CRITERIA`, and writes the combined layers to the output geodatabase.

### Step 4: AppendQAQC
- **Notebook:** [`notebooks/AppendQAQC.ipynb`](notebooks/AppendQAQC.ipynb)
- **What it does:** Runs 9 validation checks across `appended_point`, `appended_line`, and `appended_poly`:
  1. Geometric validity
  2. `ADMINISTERING_ORG` completeness (for `COUNTS_TO_MAS == "YES"`)
  3. `AGENCY` completeness (for `COUNTS_TO_MAS == "YES"`)
  4. `REGION` completeness
  5. `BROAD_VEGETATION_TYPE` completeness
  6. `PRIMARY_OWNERSHIP_GROUP` completeness
  7. `ACTIVE` status authorization (`ACTIVE` is restricted to `CNRA` for `COUNTS_TO_MAS` records)
  8. `ACTIVITY_CAT` completeness and `NOT_DEFINED` consistency logic
  9. Overall null-value threshold check (< 1% default across 13 core fields)

### Step 5: Activity and Footprint Report
- **Footprint Report Notebook:** [`notebooks/NDP_ITS_Footprint.ipynb`](notebooks/NDP_ITS_Footprint.ipynb) — Buffers points and lines by reported acreage, resolves overlapping treatments via Non-Overlapping Polygon (NOP) decomposition by year, and outputs annual treated footprint layers.
- **Activity Summary Notebook:** [`notebooks/NDP_ITS_Activity_Summary.ipynb`](notebooks/NDP_ITS_Activity_Summary.ipynb) — Aggregates and compares `ACTIVITY_QUANTITY` across releases by administering organization, activity description, activity category, and year.
- *(To generate the Activity Report geodatabase layer from the appended geodatabase, see [`process/activity_report.py`](process/activity_report.py) below.)*

### Step 6: OutputQAQC
- **Notebook:** [`notebooks/OutputQAQC.ipynb`](notebooks/OutputQAQC.ipynb)
- **What it does:** Loads the newly generated Activity and Footprint report geodatabases alongside the previous release, produces formatted Excel workbooks (`activity_stats.xlsx`, `footprint_stats.xlsx`) with pivot tables by year and attribute (`ADMINISTERING_ORG`, `PRIMARY_OWNERSHIP_GROUP`, `REGION`, `ACTIVITY_CAT`, `BROAD_VEGETATION_TYPE`), and exports a full CSV comparison table.

---

## Supplementary Workflow: Python Modules & CLI Scripts

All core processing logic is implemented in reusable Python modules under [`enrich/`](enrich/), [`process/`](process/), and [`tests/`](tests/). You can import these functions in custom scripts or execute them directly using [`config.yaml`](config.yaml).

### Configuration (`config.yaml`)

Update [`config.yaml`](config.yaml) with your local paths for the reference geodatabase (`a_Reference.gdb`), agency inputs/outputs, appended geodatabase, and report outputs before running standalone scripts.

### Agency Enrichment Modules (`enrich/`)

Each enrichment module can be imported in Python or executed directly from the `enrich/` directory (which reads paths from `../config.yaml`):

- **IFPRS** (`enrich/enrich_IFPRS.py`)
  ```python
  from enrich.enrich_IFPRS import enrich_IFPRS

  enrich_IFPRS(
      ifprs_gdb_path,
      ifprs_layer_name,
      a_reference_gdb_path,
      start_year,
      end_year,
      output_gdb_path,
      output_layer_name,
  )
  ```
- **USFS** (`enrich/enrich_USFS.py`)
  ```python
  from enrich.enrich_USFS import enrich_USFS

  enrich_USFS(
      usfs_gdb_path,
      usfs_layer_name,
      a_reference_gdb_path,
      start_year,
      end_year,
      output_gdb_path,
      output_layer_name,
  )
  ```
- **CNRA** (`enrich/enrich_CNRA.py`)
  ```python
  from enrich.enrich_CNRA import enrich_CNRA

  enrich_CNRA(
      cnra_gdb_path,
      cnra_polygon_layer_name,
      cnra_line_layer_name,
      cnra_point_layer_name,
      cnra_project_polygon_layer_name,
      cnra_activity_layer_name,
      a_reference_gdb_path,
      start_year,
      end_year,
      output_gdb_path,
      output_layer_name,
  )
  ```
- **CalTrans** (`enrich/enrich_CalTrans.py`)
  ```python
  from enrich.enrich_CalTrans import enrich_Caltrans

  enrich_Caltrans(
      caltrans_input_gdb_path,
      tree_activity_layer_name,
      tree_treatment_layer_name,
      road_activity_layer_name,
      road_treatment_layer_name,
      a_reference_gdb_path,
      start_year,
      end_year,
      output_gdb_path,
      output_layer_name,
  )
  ```
- **PFIRS** (`enrich/enrich_PFIRS.py`)
  ```python
  from enrich.enrich_PFIRS import enrich_PFIRS

  enrich_PFIRS(
      pfirs_folder_path,
      treat_poly_gdf,
      a_reference_gdb_path,
      lookup_table_path,
      start_year,
      end_year,
      output_gdb_path,
      output_layer_name,
  )
  ```
- **Timber Industry Spatial** (`enrich/enrich_Timber_Industry.py`)
  ```python
  from enrich.enrich_Timber_Industry import enrich_Timber_Industry

  enrich_Timber_Industry(
      ti_gdb_path,
      ti_layer_name,
      a_reference_gdb_path,
      start_year,
      end_year,
      output_gdb_path,
      output_layer_name,
  )
  ```
- **Timber Industry Nonspatial** (`enrich/enrich_Timber_Nonspatial.py`)
  ```python
  from enrich.enrich_Timber_Nonspatial import enrich_Timber_Nonspatial

  enrich_Timber_Nonspatial(
      tn_input_excel_path,
      a_reference_gdb_path,
      start_year,
      end_year,
      output_gdb_path,
      output_layer_name,
  )
  ```
- **Legacy Federal Modules:** Individual modules for BLM ([`enrich/enrich_BLM.py`](enrich/enrich_BLM.py)), NPS ([`enrich/enrich_NPS.py`](enrich/enrich_NPS.py)), and NFPORS ([`enrich/enrich_NFPORS.py`](enrich/enrich_NFPORS.py)) are also retained in `enrich/` for historical processing prior to IFPRS consolidation.

### Append, AppendQAQC, and Reporting Scripts

Run standalone scripts from their respective directories so relative `../config.yaml` paths resolve:

- **Append** ([`process/append.py`](process/append.py)):
  ```bash
  cd process
  python append.py --geom_type all   # choices: point, line, polygon, all
  ```
- **AppendQAQC** ([`tests/append_tests.py`](tests/append_tests.py)):
  ```bash
  cd tests
  python append_tests.py
  ```
- **Activity Report** ([`process/activity_report.py`](process/activity_report.py)):
  ```bash
  cd process
  python activity_report.py
  ```
  Combines `appended_point`, `appended_line`, and `appended_poly` for `COUNTS_TO_MAS == 'YES'`, converts geometries to representative points, assigns `ENTITY_TYPE` (`State`, `Federal`, `Timber Companies`), and saves the Activity Report layer.
- **Footprint Report** ([`process/footprint.py`](process/footprint.py)):
  ```bash
  cd process
  python footprint.py
  ```
---

## Repository Structure

```text
ITS-Data-Processing-GeoPandas/
├── notebooks/                  # Primary workflow: QAQC & NDP_ITS Jupyter notebooks
├── enrich/                     # Agency-specific enrichment Python modules
├── process/                    # Append, Activity Report, and Footprint scripts
├── tests/                      # AppendQAQC validation script (append_tests.py)
├── utils/                      # Shared spatial, domain, Box download, and GDB utilities
├── its_logging/                # Logging configuration
├── config.yaml                 # Pipeline paths and year-range configuration
├── requirements.txt            # Python package dependencies
├── Dockerfile                  # Optional Docker image for NDP ("Bring your own image")
├── NDP_install_gdal_filegdb.sh # Helper script to build GDAL 3.8.4 with FileGDB support
└── Domain_Tables_20231004.xlsx # Standardized Task Force domain lookup tables
```

## Output Formats

1. **ESRI File Geodatabase (`.gdb`)** — Standardized agency enriched layers, appended layers (`appended_point`, `appended_line`, `appended_poly`), Activity Report, and annual Footprint Report layers.
2. **QAQC & Comparison Reports (`.xlsx`, `.csv`)** — Pivot summaries and release-to-release comparisons generated by `OutputQAQC.ipynb` and `NDP_ITS_Activity_Summary.ipynb`.
