# Decision Support System for Plastic Recycling Techniques (Ireland)

A portfolio-ready analytics project that applies **AHP + TOPSIS** to select the most suitable plastic recycling technology for the Irish manufacturing context. It demonstrates end‑to‑end business analytics: problem framing, criteria design, weight derivation, consistency checks, ranking, and actionable recommendations.

> **Key outcome**: Under the given assumptions and weights, **Mechanical Recycling** ranks highest overall; Chemical Recycling, Solvolysis, and Gasification follow.

---

## Objectives
- Build a transparent, reproducible **multi-criteria decision-making (MCDM)** workflow.
- Evaluate alternatives (Mechanical, Chemical, Gasification, Solvolysis) on **technological, economic, environmental, regulatory, and market** criteria.
- Provide a **semi‑automated DSS blueprint** that can evolve with new data.

---

## Methods & Stack
- **Techniques**: Analytical Hierarchy Process (AHP) for weights + consistency; TOPSIS for ranking.
- **Tools**: Excel (data setup), Python (reproducible pipeline – optional), Jupyter (exploration), matplotlib (visuals).
- **Focus**: Business Analytics, Decision Science, Sustainability/ESG.

---

## 🔢 Decision Criteria (example)
- **Technological**: Recycling rate, compatibility, scalability, innovation/adaptability
- **Economic**: CapEx, OpEx, ROI, market dynamics, subsidies/grants
- **Environmental**: Carbon footprint, residuals, energy efficiency, water use, circularity potential
- **Regulatory**: Standards compliance, health & safety, non‑compliance risk
- **Stakeholder/Market**: Public perception, market demand, partnerships, supply chain fit

> The exact weights come from AHP pairwise comparisons; CR < 0.1 indicates acceptable consistency.

---

## 🚀 Quickstart (optional Python workflow)
```bash
# 1) Create environment
python -m venv .venv
source .venv/bin/activate  # (Windows: .venv\Scripts\activate)

# 2) Install deps
pip install numpy pandas matplotlib jupyter

# 3) Start notebook
jupyter notebook notebooks/01_ahp_topsis_walkthrough.ipynb
```

### Minimal example: run TOPSIS once weights exist
```python
# pseudo-code outline
from src.mcdm.ahp import derive_weights, consistency_ratio
from src.mcdm.topsis import rank_alternatives

weights = derive_weights(pairwise_matrix)         # -> dict of criterion:weight
cr = consistency_ratio(pairwise_matrix)           # assert cr < 0.1
ranking = rank_alternatives(df_scores, weights)   # -> dataframe with Ci and rank
```

---

## Results (summary)
- **Winner**: Mechanical Recycling (highest closeness coefficient, balanced cost/compliance/compatibility).
- **Trade-offs**:
  - Chemical Recycling: stronger ROI potential but higher OpEx/energy.
  - Solvolysis: excellent environmental performance; complexity/cost can limit adoption.
  - Gasification: scalable and energy-producing; high CapEx/footprint penalize rank.
- Provide context‑specific sensitivity tests: vary weights ±10–20% and show rank stability.

---
## Author  
**Ashutosh Pathak**  
Business Analytics Student | Data Enthusiast  
ashup1033@gmail.com


