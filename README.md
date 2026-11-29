# Citi Bike functional neighbourhoods

The hand-in is `city_bike.ipynb`. It asks which
NYC stations form communities in the trip graph and which stations share similar
arrival and departure patterns. Graph clustering and station-profile clustering
are the course methods. Directed Infomap is the method beyond the curriculum.

## Set up the notebook

To use Conda, run these commands from the repository root.

```bash
conda env create -f environment.yml
conda activate city-bike
python -m ipykernel install --user --name city-bike --display-name "Python (city-bike)"
jupyter lab city_bike.ipynb
```

Select **Python (city-bike)** as the notebook kernel.

Alternatively, use a virtual environment.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab city_bike.ipynb
```

Select the Python kernel from this repository's `.venv`.

The notebook contains all project functions in folded cells under
**Implementation and setup**. Run All executes those cells before the analysis.
Expand a cell to inspect the code. Folding appearance depends on the viewer.
The notebook includes standalone package installation instructions.

## Prepare the data

The study window is September 2025 through August 2026. The data source is NYC
Citi Bike's [public trip-history archive](https://citibikenyc.com/system-data).
By default the notebook reads prepared aggregates. Put `stations.parquet`,
`edges.parquet`, and `profiles.parquet` under `data/processed/`. Include
`cleaning_report.csv` if available. Use files from the same preprocessing run.

To build everything from the public source, set `REBUILD_DATA = True` in the
folded **Imports and settings** cell and run the notebook. This downloads missing
monthly archives (about 8.3 GB for all 12 months), converts them, cleans trips,
and rebuilds graphs and profiles. Allow additional disk space for the generated
files. Keep `REBUILD_DATA = False` to use prepared tables.

The download and conversion stages reuse complete files in `data/raw/` and
`data/parquet/`. The cleaning and feature stages rebuild outputs from those
inputs. Data and the virtual environment are ignored by Git. The data pipeline
and clustering helpers were adapted from the earlier
[CTDS project](https://github.com/Lyngsberg/CTDS_project).

## Notebook contents

Section 2 uses Jonathan's `louvain_own` as the primary Louvain implementation.
It checks known graphs and compares modularity, runtime, and partition agreement
with `louvain_igraph` over 20 seeds. Infomap, spectral clustering, and geographic
k-means provide additional comparisons with matched community counts. Section 3
fits annual and period-specific Infomap communities on a shared station set,
with five seeds and five internal trials per seed. It reports station/trip
coverage, ARI agreement within and across periods, retention under annual and
period-specific boundaries, community counts, and geographically located station
changes. All functions are defined in the notebook.

Temporal tables are regenerated under `data/processed/temporal/` by Run All.
The comparison measures optimization variability and in-sample structure.
Sampling uncertainty and held-out temporal evaluation remain possible extensions.

Section 4 compares k-means with Ward clustering on normalized hourly net flows.
PCA provides a two-dimensional view of station profiles. The final hand-in still
needs the group discussion and individual contributions.

## Run or share the hand-in

Keep `city_bike.ipynb` beside the `data/processed/` folder containing the three
required Parquet tables, select the environment, and run all cells from a fresh
kernel. All helper definitions, preprocessing steps, and analysis calls are
included in the notebook. `requirements.txt` and `environment.yml` provide
convenient setup in this repository. Saved outputs let the reader inspect the
reported results before running the analysis.
