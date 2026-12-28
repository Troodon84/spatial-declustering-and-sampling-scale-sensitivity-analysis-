[README.md](https://github.com/user-attachments/files/36940430/README.md)
# Spatial declustering and sampling-scale sensitivity analysis of bedding measurements

Code and data supporting **Supplementary Material 4** of:

> PINTO, E.F. da S.; OLIVEIRA, R.S.; CORRÊA, L.F.A.; NETO, A.C. de S.; FELIX, W.Q.; OLIVEIRA, G.C.C.A.; BRAGA, A.A. de J. 2027.
> *Challenging the Brazilian intracratonic paradigm: evidence of Cenozoic contractional tectonics in the Amazonas Basin, northern Brazil.*

Field measurements of bedding are rarely evenly distributed: they concentrate where outcrops are accessible, producing spatial clustering and redundant observations.
This repository contains a reproducible Python notebook that (i) quantifies the clustering and spatial autocorrelation of the bedding dataset,
(ii) reduces the clustering by spatial declustering, and (iii) tests how the results depend on the declustering scale.

## Repository contents

| File | Description |
|---|---|
| `Spatial_declustering_analysis.ipynb` | Notebook with the complete analysis (outputs included) |
| `Acamamentos.zip` | Input point shapefile (692 bedding measurements; fields `DIP`, `DIR`) |
| `Supplementary Material 4_Spatial declustering methods.pdf` | Methods, results and figures of the analysis |
| `requirements.txt` | Python dependencies (pinned versions) |
| `CITATION.cff` | Citation metadata |
| `LICENSE` | MIT license (code) |

## What the notebook does

1. Loads the bedding point shapefile.
2. Builds regular square grids (250 m and 750 m) sharing the same origin.
3. Diagnoses clustering: nearest-neighbour distances and Clark–Evans index.
4. Diagnoses spatial autocorrelation: semivariograms of dip angle and a circular semivariogram of dip direction; Moran's *I* by distance band with permutation tests (for dip direction, *I* is computed on sin and cos components).
5. Sensitivity analysis: one randomly selected point per cell for cell sizes of 100, 250, 500, 750, 1000, 1500 and 2000 m, plus minimum-distance thinning (250 and 750 m), with 200 random draws per configuration. Reported descriptors: number of points, Clark–Evans *R*, mean resultant length, circular mean direction, Rayleigh test and Moran's *I* of dip direction.
6. Exports the declustered point shapefiles, the summary table (CSV) and the figures.

## Requirements

Tested with Python 3.12 and:

```
pyshp==3.2.0
numpy==2.5.4
scipy==1.18.1
matplotlib==3.11.2
```

## How to run

```bash
git clone https://github.com/Troodon84/spatial-declustering-and-sampling-scale-sensitivity-analysis-.git
cd spatial-declustering-and-sampling-scale-sensitivity-analysis-

pip install -r requirements.txt
pip install jupyterlab

unzip Acamamentos.zip                      # creates the folder Acamamentos/
jupyter lab Spatial_declustering_analysis.ipynb
```

Run all cells in order (about 20 seconds). All results are written to the `outputs/` folder.
The input path (`SHP_PATH`), the random seed, the cell sizes and the number of random draws can be changed in the configuration cell at the top of the notebook.

## Input data

`Acamamentos.zip` contains a point shapefile with 692 bedding measurements.

| Field | Description |
|---|---|
| `LONGITUDE`, `LATITUDE` | Easting and northing (m) — projected coordinates, not degrees |
| `DIP` | Dip angle (degrees) |
| `DIR` | Dip direction (degrees, 0–360) |

Coordinate system: SIRGAS 2000 / UTM zone 21S.

## Outputs

| File (in `outputs/`) | Description |
|---|---|
| `malha_250m.*`, `malha_750m.*` | Regular grids (polygon shapefiles) |
| `Acamamentos_1por_celula.*` | One point per 250 m × 250 m cell (380 points) |
| `Acamamentos_1por_celula_750m.*` | One point per 750 m × 750 m cell (194 points) |
| `Acamamentos_distmin_250m.*` | Minimum-distance thinning, 250 m (271 points) |
| `cell_size_sensitivity.csv` | Mean and SD of all descriptors for every configuration |
| `autocorrelation_diagnostics.png` | Nearest-neighbour histogram, semivariograms and Moran correlogram |
| `cell_size_sensitivity.png` | Sensitivity of the results to cell size |

## Reproducibility

All random steps use a fixed seed (42). With the data provided, the notebook reproduces the exported shapefiles and the summary table exactly.
Note that the first 250 m export uses Python's `random` module and the other selections use NumPy generators; both are kept so that the published files are reproduced exactly.

## Main results (summary)

| Cell size | Points retained | Clark–Evans *R* |
|---|---|---|
| Full dataset | 692 | 0.41 |
| 250 m | 380 | 0.62 |
| 500 m | 254 | 0.76 |
| 750 m | 194 | 0.85 |
| 1000 m | 150 | 0.93 |

Clustering decreases with cell size (*R* = 1 indicates a random pattern), whereas the spatial autocorrelation of dip direction does not disappear with declustering,
and the circular mean direction shifts with the sampling scale. See the Supplementary Material for the full analysis and limitations.

## Citation

If you use this code or data, please cite the article above and this repository (see `CITATION.cff`).
A DOI for the archived release will be added here: `[Zenodo DOI]`.

## License

Code: MIT License (see `LICENSE`).

## Contact

Rick Souza de Oliveira (corresponding author) — `[e-mail]`
