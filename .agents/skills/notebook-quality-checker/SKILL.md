---
name: notebook-quality-checker
description: Inspect, validate, and test Jupyter notebooks (.ipynb) for execution correctness, seed reproducibility, bilingual standards (Czech text, English code), and Plotly rendering.
---

# Notebook Quality Checker Skill

Use this skill when auditing or refactoring existing Jupyter notebooks or before finalizing new notebook content.

## Quality Checklist

- [ ] **Execution Integrity**: All Python code cells execute sequentially without errors or unhandled exceptions.
- [ ] **Reproducibility**: Statistical simulations set explicit random seeds (`np.random.seed(...)` or `random_state=...`).
- [ ] **Bilingual Rule**: Narrative markdown cells are in Czech; code variables, dataframe columns, and plot labels are in English.
- [ ] **Plotly Visuals**: Plotly figures render cleanly without overlapping text or unformatted hover templates.
- [ ] **Cell Output**: Output cells contain valid charts or data tables (not traceback logs or empty displays).

---

## Non-Interactive Verification Command

To verify that a notebook executes cleanly without errors:

```bash
uv run jupyter nbconvert --to notebook --execute --stdout statistical_methods_plotly_cz.ipynb > /dev/null
```

Or execute inline to update outputs:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace statistical_methods_plotly_cz.ipynb
```

---

## Automated Seed Check Script

Run this command in the terminal to inspect Python code cells for fixed seed definitions:

```bash
uv run python -c "
import json
with open('statistical_methods_plotly_cz.ipynb') as f:
    nb = json.load(f)
seeds_found = 0
for idx, cell in enumerate(nb['cells']):
    if cell['cell_type'] == 'code':
        source = ''.join(cell['source'])
        if 'seed' in source or 'random_state' in source:
            print(f'Cell {idx}: Seed found')
            seeds_found += 1
print(f'Total seed statements found: {seeds_found}')
"
```
