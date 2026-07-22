# Agent Guidelines & Rules - Data Analytics Showcase

This repository contains educational materials for introducing basic statistical concepts to non-specialists using interactive Jupyter notebooks and Plotly.

## 1. Language & Bilingual Conventions

- **Markdown & Explanations (Czech)**: All text explanations, descriptions, markdown headings, and educational commentary inside Jupyter notebooks or docs MUST be written in clear, natural Czech.
- **Code & Labels (English)**: All Python code, variable names, function names, DataFrame column names, comments within code blocks, Plotly chart titles, legend labels, tooltips, and axis labels MUST be in English.

## 2. Pedagogical & Content Style

- **Intuition First**: Prioritize visual intuition and practical real-world scenarios (e.g., A/B testing, drug trial comparisons, sampling variability) before introducing mathematical definitions or equations.
- **Clear Analogies**: Use intuitive analogies to explain concepts like p-values, sample sizes, standard deviation, and statistical significance.
- **Non-Intimidating Tone**: Keep tone encouraging, accessible, and free of overly dense academic jargon.

## 3. Jupyter Notebook Standards

- **Cell Structure**: Maintain a clean, alternating structure: Markdown explanation cell (Czech) -> Code cell (English) -> Interactive output cell.
- **Reproducibility**: Always specify explicit fixed random seeds (`np.random.seed(42)` or `random_state=42`) for statistical simulations and sampling so outputs remain stable across executions.
- **Output Preservation**: Do not delete existing cell outputs when editing notebooks unless explicitly required.

## 4. Visualizations with Plotly

- **Interactivity**: Use Plotly Express (`plotly.express`) or Plotly Graph Objects (`plotly.graph_objects`) for interactive figures.
- **Visual Polish**: Use cohesive color palettes, high-contrast markers, clear gridlines, readable font sizes, and informative hover tooltips.
- **Bilingual Chart Labels**: Ensure chart titles, legend items, and axis titles are written in English.

## 5. Tooling & Environment

- Use `uv` for Python environment execution (e.g., `uv run jupyter`, `uv run python`).
- Dependencies are locked in `uv.lock` and defined in `pyproject.toml`. Avoid installing unneeded extra packages.
