# OPF Control-Variable Selection (SHAP) — GB System

[![Live Dashboard Preview](https://img.shields.io/badge/📊_Explore_Interactive_Dashboard-Click_Here-blue?style=for-the-badge)](https://MohamedAbuella.github.io/opf-shap-control-selection-gb/)

An OPF has many control variables (generator powers and voltages, shunt VAR banks), and optimising all of them is costly. The preprint ranks the controls by a voltage sensitivity analysis and lets PSO search only the top-ranked ones. This repository adapts that approach to the Great Britain (GB) reduced transmission network and replaces the ranking step with **SHAP**: a surrogate model learns how the controls drive the violations and the generation cost, and Shapley values attribute each outcome to individual controls. The top-ranked controls are then given to a standard OPF solver (SLSQP) and compared with sensitivity-based and random selections under three experiments.

## What is in this repository

| File | Purpose |
|---|---|
| `index.html` | The dashboard (results embedded, opens in any browser) |
| `opf_study.py` | Full study: network, sampling, SHAP ranking, OPF solves, comparison runs, dashboard build |
| `dashboard_template.html` | Dashboard template that `opf_study.py` fills with results |
| `results.json` | Raw results from the last run |

## Dashboard

A load-level switch — 56.3 GW (`56,325.9 MW`), 62.0 GW (`61,958.4 MW`), and 67.6 GW (`67,591.0 MW`), corresponding to 1.0×, 1.1×, and 1.2× scaling — and an experiment switch sit above the tabs.

- **Overview:** an auto-written finding, the voltage profile before and after, and cost by control set.
- **SHAP importance:** mean |SHAP| share per control (combined, violation or cost target) and a SHAP summary plot.
- **OPF runs:** violation index per solver iteration, a results table and the pandapower reference cost.
- **SHAP vs sensitivity:** the rankings side by side, and cost and violations at equal k.
- **Method:** a short description of the approach.

Every figure can be downloaded as PNG or PDF and every table as a text file, using the arrow at its bottom-right corner.

## Quick start

View the dashboard: open `index.html` (needs internet to load Chart.js and jsPDF), or visit the [live dashboard](https://MohamedAbuella.github.io/opf-shap-control-selection-gb/).

Re-run the study:

```bash
git clone [https://github.com/MohamedAbuella/opf-shap-control-selection-gb.git](https://github.com/MohamedAbuella/opf-shap-control-selection-gb.git)
cd opf-shap-control-selection-gb
pip install pandapower numpy scipy scikit-learn shap
python opf_study.py
```

This writes `results.json` and `dashboard.html`. Rename `dashboard.html` to `index.html` to publish it. Random seeds are fixed, so results are reproducible; small numerical differences can appear between library versions.

## Methodology

- **Network:** GB reduced system (29-bus, 86-branch, 66-generator model via `pandapower.networks.GBreducednetwork`).
- **Control variables (93):** 64 generator real powers, 24 generator bus voltages, and 5 shunt VAR banks (`Qsh8`, `Qsh9`, `Qsh13`, `Qsh14`, `Qsh24`).
- **SHAP ranking:** Sobol samples of all controls are evaluated with an AC power flow (violation index and generation cost). A gradient-boosting surrogate is trained for each outcome and TreeSHAP gives per-control contributions. Importance is the mean |SHAP|; the combined score averages the violation and cost shares.
- **OPF solver:** SLSQP minimises generation cost subject to bus voltage (0.90–1.10 pu), line rating, generator Q and slack P limits, with only the selected controls free. The start point has generator voltages at 1.0 pu, which creates the initial violations.
- **Compared selections:** SHAP top-k, voltage sensitivity top-k (finite differences at the start point), cost-augmented sensitivity top-k, random-k and all 93 controls, at three load levels.

### Experiments

1. **Free selection:** every method picks its top-k (k = 8, 16, 24) from all 93 controls.
2. **Voltage and reactive controls only:** all 64 generator real powers are always free for every method, and the methods compete only on which k (4, 8, 12) voltage and reactive controls to add. This removes the advantage of ranking the generator powers.
3. **Cost-augmented sensitivity:** the sensitivity ranking adds an equally weighted cost term (|Δcost/Δu|), so both voltage and cost are accounted for. It runs as an extra method in experiments 1 and 2.

## Notes and limitations

- SHAP explains the surrogate, not the OPF directly; check the surrogate R² shown in the dashboard.
- SLSQP is capped at 40 iterations, so some larger sets stop before full convergence.
- Each configuration is solved once with fixed seeds, and each random set is a single draw.
- SHAP importance is global over the sampled range, while sensitivity is local to the start point.

## Relation to the preprint

Numbers and test system differ from the preprint. This version applies the framework to the 29-bus GB reduced transmission network instead of the IEEE 30-bus system, uses SHAP instead of sensitivity analysis for selection, SLSQP instead of PSO, and scaled load scenarios (1.0×, 1.1×, 1.2×).

## Citation

If you use or build upon the **SHAP-based framework, simulation code, or benchmark results** presented in this repository, please cite the primary methodology and results paper for this work:

> M. Abuella, *"Tree-Based Surrogate Modeling and SHAP-Based Control-Variable Selection for Optimal Power Flow on the Great Britain Transmission Network,"* GitHub Repository, [https://github.com/MohamedAbuella/opf-shap-control-selection-gb](https://github.com/MohamedAbuella/opf-shap-control-selection-gb), 2026.

This work builds upon and extends the foundational concept of optimal control-variable selection for power system optimization. If you reference the **original core methodology** for effective control selection in OPF, please cite the base preprint:

> M. Abuella and C. J. Hatziadoniu, "Selection of Most Effective Control Variables for Solving Optimal Power Flow Using Sensitivity Analysis in Particle Swarm Algorithm," [arXiv:1601.04150](https://arxiv.org/abs/1601.04150), 2016.


## License

Released under the MIT License.

---
### XAI & Graph Learning for Optimal Power Flow (Research Suite)
Explore the companion repositories in this research series:
- [1. Classical Sensitivity + PSO (IEEE 30-Bus)](https://github.com/MohamedAbuella/opf-control-variable-selection)
- [2. Tree-SHAP Control Selection (IEEE 30-Bus)](https://github.com/MohamedAbuella/opf-shap-control-selection)
- [3. Tree-SHAP Control Selection (GB System)](https://github.com/MohamedAbuella/opf-shap-control-selection-gb)
- [4. Tree-SHAP Control Selection (IEEE 118-Bus)](https://github.com/MohamedAbuella/opf-tree-shap-control-selection-118bus/blob/main/README.md)
- [5. GNN-SHAP Control Selection (IEEE 118-Bus)](https://github.com/MohamedAbuella/opf-gnn-shap-control-selection-118bus)
- [6. Adaptive GNN-SHAP Control Selection (IEEE 118-Bus)](https://github.com/MohamedAbuella/opf-gnn-shap-adaptive-control-selection-118bus)
- [7. Adaptive GNN-SHAP Control Selection (IEEE 300-Bus)](https://github.com/MohamedAbuella/opf-gnn-shap-adaptive-control-selection-300bus)
- [8. Market-Merit-Preserving Adaptive Control Selection (IEEE 300-Bus)](https://github.com/MohamedAbuella/opf-gnn-shap-market-merit-adaptive-control-300bus/blob/main/README.md)
---
