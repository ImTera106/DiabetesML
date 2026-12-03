# Diabetes Health Indicators

Project files are organized in the requested layout. The existing workspace directory remains named `DiabetesHealth`; commands below run from this directory.

```text
DiabetesHealth/
├── config/
│   └── config.yaml
├── data/
│   └── raw/
├── src/
│   ├── preprocessing.py
│   ├── modeling.py
│   ├── evaluation.py
│   └── visualization.py
├── results/
│   ├── figures/
│   └── tables/
├── submission/
│   ├── Quick.ipynb
│   ├── diabetes_analysis.qmd
│   ├── diabetes_analysis.html  # pending report completion and rendering
│   └── presentation.pdf       # pending presentation creation
├── docs/
│   └── handoff.md
├── README.md
└── requirements.txt
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

The three existing CSV files remain in `data/raw/`. Raw data is excluded from version control. Run the notebook from the project root or `submission/` so its relative data paths resolve.

## Current status

`submission/Quick.ipynb` preserves the exploratory analysis and its saved outputs. Its existing cell order requires review before a full sequential run: an early cell references functions and training data defined later.

The four Python modules are scaffolds for future extraction of notebook logic. `config/config.yaml` records the notebook's existing data and split settings; the notebook does not yet load this configuration. No models were trained or evaluation choices changed during reorganization.

`submission/diabetes_analysis.qmd` preserves the existing report outline. Once completed, render its HTML output using a separately installed Quarto CLI:

```bash
quarto render submission/diabetes_analysis.qmd --to html
```

The HTML report and PDF presentation have not yet been produced. Save generated figures to `results/figures/`, metric tables to `results/tables/`, and final deliverables to `submission/`.
