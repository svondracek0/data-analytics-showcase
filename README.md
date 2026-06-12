# Data Analytics Showcase

Interactive Jupyter notebook introducing basic statistical methods with Plotly.

The notebook text is in Czech, while variable names, chart titles, and code labels are in English. It is designed for people who want statistical intuition without much formal mathematics.

## Contents

- Open access dataset: Gapminder data bundled with Plotly.
- Why small samples can lead to misleading conclusions.
- Hypotheses and hypothesis testing through a practical A/B testing example.
- P-values explained through a simple drug trial example.
- Visual explanations using interactive Plotly charts.

Main notebook:

```text
statistical_methods_plotly_cz.ipynb
```

## Reproducible Setup

This repository uses `uv` for Python dependency management. The lockfile `uv.lock` is committed so the environment can be recreated consistently.

Requirements:

- Python 3.12
- `uv`

Install dependencies:

```powershell
uv sync
```

Start Jupyter:

```powershell
uv run jupyter notebook
```

Then open:

```text
statistical_methods_plotly_cz.ipynb
```

## Alternative Setup Without uv

If you do not use `uv`, create a Python 3.12 environment and install the required packages manually:

```powershell
python -m pip install jupyter numpy pandas plotly
```

Then start Jupyter:

```powershell
jupyter notebook
```

## Dataset

The notebook uses the Gapminder dataset available through Plotly Express:

```python
import plotly.express as px

gapminder = px.data.gapminder()
```

Original data source: https://www.gapminder.org/data/

Because the dataset is bundled with Plotly, the notebook does not need to download data files at runtime.

## Repository Structure

```text
.
|-- statistical_methods_plotly_cz.ipynb  # Main educational notebook
|-- pyproject.toml                       # Python project metadata and dependencies
|-- uv.lock                              # Locked dependency versions for uv
|-- .python-version                      # Python version hint
|-- .gitignore                           # Local files excluded from git
`-- README.md                            # Project documentation
```

## Notes

- Notebook outputs are intentionally not required for reproducibility; rerun all cells after opening the notebook.
- Plotly charts are interactive inside Jupyter.
- Random simulations use fixed seeds where appropriate, so the examples should be stable across runs.
