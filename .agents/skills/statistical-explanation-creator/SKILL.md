---
name: statistical-explanation-creator
description: Create or refine intuitive educational explanations of statistical concepts (p-values, A/B testing, confidence intervals, sample size bias) formatted in Czech text with English code snippets for interactive notebooks.
---

# Statistical Explanation Creator

Use this skill when drafting new sections or refining existing material in educational notebooks or documentation covering statistical concepts.

## 4-Step Narrative Framework

Every statistical concept explanation should follow this 4-step structure:

1. **Reálný příklad / Praktická otázka (Real-world Hook)**
   - Start with a relatable scenario before introducing formal terminology.
   - Example: A/B testing on an e-commerce website, evaluating a new drug vs. placebo, or judging coin flips.

2. **Intuitivní analogie (Intuitive Analogy)**
   - Use non-mathematical metaphors to build intuition.
   - Example for p-values / hypothesis testing: A courtroom trial where a defendant is assumed innocent ($H_0$) until proven guilty beyond reasonable doubt ($p < 0.05$).

3. **Interaktivní simulace / Kód (Interactive Simulation in English)**
   - Provide clean Python code using `numpy`, `pandas`, and `plotly`.
   - Ensure a fixed seed (`np.random.seed(42)`) is set for reproducible simulation runs.

4. **Klíčové shrnutí (Key Takeaway in Czech)**
   - Summarize what the learner should remember in 2-3 bullet points.

---

## Czech - English Statistical Glossary

Always use standard Czech terminology in markdown explanations while using English terms in code, variables, and charts:

| Statistical Concept | Czech Term (Markdown Narrative) | English Term (Code & Charts) |
|---|---|---|
| Null Hypothesis ($H_0$) | Nulová hypotéza | `null_hypothesis` / `H0` |
| Alternative Hypothesis ($H_1$) | Alternativní hypotéza | `alt_hypothesis` / `H1` |
| P-value | P-hodnota | `p_value` |
| Significance Level ($\alpha$) | Hladina významnosti | `alpha` / `significance_level` |
| Sample / Population | Výběr (vzorek) / Populace | `sample` / `population` |
| Sample Size | Velikost výběru (rozsah vzorku) | `sample_size` / `n` |
| Confidence Interval | Interval spolehlivosti | `confidence_interval` / `ci` |
| Standard Deviation | Směrodatná odchylka | `std_dev` / `std` |
| Variance | Rozptyl | `variance` |
| Normal Distribution | Normální rozdělení | `normal_distribution` |
| A/B Testing | A/B testování | `ab_testing` |
| Conversion Rate | Konverzní poměr | `conversion_rate` |
| Type I / Type II Error | Chyba I. typu / Chyba II. typu | `type_1_error` / `type_2_error` |

---

## Example Explanation Template

```markdown
### Co je to p-hodnota (P-value)?

Představte si, že zkoušíme nový lék...

#### Analogia s soudním řízením
V právním systému předpokládáme...

#### Simulace v Pythonu
```python
import numpy as np
import plotly.express as px

# Set random seed for reproducibility
np.random.seed(42)

# Generate sample data
control = np.random.normal(loc=10, scale=2, size=100)
treatment = np.random.normal(loc=11, scale=2, size=100)
```

#### Klíčové poznatky:
- P-hodnota udává pravděpodobnost...
- Nízká p-hodnota ($p < 0,05$) naznačuje...
```
