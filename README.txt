# Figure generation for Shanas et al. (2026)

This repository contains the code required to reproduce all figures presented in **Shanas et al. (2026)**.

## Repository contents

```
.
├── FiguresShanas2026.ipynb     # Main Jupyter notebook generating all figures
├── additional/                 # Additional data files required for plotting
├── plots/                      # Output directory for generated figures
└── README.md
```

All file paths used in the notebook are relative to the repository root.

## Data

The repository does **not** include the sequencing data.

To run the notebook, choose one of the following options:

### Option 1 (recommended)

Download **Supplementary Data 1** accompanying the publication and extract it into the repository root directory.

This will create the directory

```
NGS_data/
```

which is expected by the notebook.

### Option 2

Download the processed data files from **ArrayExpress** (accession **E-MTAB-16553**) and place the downloaded files into a directory named

```
NGS_data/
```

located in the repository root.

The resulting directory structure should look like

```
.
├── FiguresShanas2026.ipynb
├── additional/
├── NGS_data/
├── plots/
└── README.md
```

Zipped files in the folder "additional" will have to be unzipped before use.

## Running the analysis

Open the notebook

```
FiguresShanas2026.ipynb
```

and execute cells.

The notebook generates the figures used in the manuscript and saves them to

```
plots/
```

## Requirements

The notebook was developed using Python and Jupyter Notebook.

Required Python packages include:

- pandas
- numpy
- scipy
- matplotlib
- seaborn
- sklearn
- statsmodels
- Biopython
- fcsparser
- xgboost
- statsmodels.stats
- Biopython
- Levenshtein



