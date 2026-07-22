---
name: plotly-stat-visualization
description: Generate interactive Plotly visualizations in Python tailored for statistical concepts (distributions, confidence intervals, sampling variability, A/B testing simulations).
---

# Plotly Statistical Visualization Skill

Use this skill when building or updating interactive charts in Python with Plotly Express (`plotly.express`) or Plotly Graph Objects (`plotly.graph_objects`).

## General Plotly Guidelines

1. **Interactivity**: Make figures informative on hover by using clean `hovertemplate` formatting.
2. **English Labels**: Titles, axis labels, legend items, and annotations in code MUST be in English.
3. **Color Consistency**: Use consistent color coding across related charts:
   - Control group: `#1f77b4` (Muted Blue)
   - Treatment group: `#ff7f0e` (Orange) or `#2ca02c` (Green)
   - Null Hypothesis ($H_0$): `#7f7f7f` (Gray)
   - Significance threshold / Critical region: `#d62728` (Red)

---

## Code Patterns for Common Statistical Charts

### 1. A/B Test Conversion Rates with Confidence Intervals

```python
import plotly.graph_objects as go
import pandas as pd

# Data for A/B Test groups
df = pd.DataFrame({
    'Group': ['Control (A)', 'Variant (B)'],
    'Conversion_Rate': [0.105, 0.128],
    'CI_Lower': [0.092, 0.114],
    'CI_Upper': [0.118, 0.142]
})

df['Error_Minus'] = df['Conversion_Rate'] - df['CI_Lower']
df['Error_Plus'] = df['CI_Upper'] - df['Conversion_Rate']

fig = go.Figure()

fig.add_trace(go.Bar(
    x=df['Group'],
    y=df['Conversion_Rate'],
    error_y=dict(
        type='data',
        symmetric=False,
        array=df['Error_Plus'],
        arrayminus=df['Error_Minus'],
        color='#333333',
        thickness=2,
        width=6
    ),
    marker_color=['#1f77b4', '#ff7f0e'],
    hovertemplate="Group: %{x}<br>Conversion Rate: %{y:.1%}<extra></extra>"
))

fig.update_layout(
    title="A/B Test Conversion Rates (95% Confidence Intervals)",
    xaxis_title="Experimental Group",
    yaxis_title="Conversion Rate",
    yaxis=dict(tickformat=".1%"),
    template="plotly_white",
    height=450
)

# fig.show()
```

---

### 2. Sampling Distribution Simulation (Central Limit Theorem)

```python
import numpy as np
import plotly.figure_factory as ff
import plotly.graph_objects as go

np.random.seed(42)

# Simulate sample means from a skewed population
population = np.random.exponential(scale=2.0, size=10000)
sample_sizes = [5, 30, 100]
sample_means_dict = {}

for n in sample_sizes:
    means = [np.mean(np.random.choice(population, size=n)) for _ in range(1000)]
    sample_means_dict[f'Sample Size n={n}'] = means

fig = go.Figure()

colors = ['#636EFA', '#EF553B', '#00CC96']
for idx, (label, means) in enumerate(sample_means_dict.items()):
    fig.add_trace(go.Histogram(
        x=means,
        name=label,
        opacity=0.6,
        marker_color=colors[idx],
        nbinsx=40
    ))

fig.update_layout(
    title="Sampling Distribution of the Mean (Central Limit Theorem)",
    xaxis_title="Sample Mean Value",
    yaxis_title="Frequency",
    barmode='overlay',
    template="plotly_white",
    height=450
)

# fig.show()
```

---

### 3. P-Value Rejection Region Visualization

```python
import numpy as np
import plotly.graph_objects as go
from scipy import stats

x = np.linspace(-4, 4, 500)
y = stats.norm.pdf(x, 0, 1)

z_critical = 1.96

fig = go.Figure()

# Standard normal curve
fig.add_trace(go.Scatter(
    x=x, y=y,
    mode='lines',
    name='Null Distribution H0',
    line=dict(color='#1f77b4', width=2)
))

# Critical rejection region (right tail)
x_tail = x[x >= z_critical]
y_tail = y[x >= z_critical]

fig.add_trace(go.Scatter(
    x=np.concatenate([[z_critical], x_tail, [x_tail[-1]]]),
    y=np.concatenate([[0], y_tail, [0]]),
    fill='tozeroy',
    fillcolor='rgba(214, 39, 40, 0.4)',
    line=dict(color='#d62728'),
    name='Rejection Region (α = 0.05)'
))

fig.update_layout(
    title="Null Hypothesis Distribution & Critical Region",
    xaxis_title="Z-Score",
    yaxis_title="Probability Density",
    template="plotly_white",
    height=450
)

# fig.show()
```
