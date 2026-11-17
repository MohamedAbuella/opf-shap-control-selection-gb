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

A load-level switch (56,325.9, 61,958.4 and 67,591.0 MW — corresponding to 1.0×, 1.1×, and 1.2× scaling) and an experiment switch sit above the tabs.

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
## License

Released under the MIT License.
