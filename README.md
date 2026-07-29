# European_FaaS_DEA
### SBM‑DEA Eco‑Efficiency Benchmarking for European Electricity Systems

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Data Source](https://img.shields.io/badge/Data-ENTSO--E-blue.svg)](https://transparency.entsoe.eu/)

---

## 📖 Overview

This repository contains the empirical implementation of Paper 2 of the doctoral research: a Slacks‑Based Measure Data Envelopment Analysis (SBM‑DEA) of electricity system eco‑efficiency across 28 EU member states (country‑year observations). It internalizes battery degradation costs, network losses, and carbon emissions to benchmark national regulatory and infrastructure regimes.

---

## 🎯 Objectives

- Compute SBM‑DEA efficiency scores (ρ) for each country‑year DMU.
- Regress scores on Institutional Barrier Density (IBD) and market volatility.
- Identify best‑practice frontiers and slack patterns.

---

## 🛠  Repository Structure
```text
European_FaaS_DEA/
├── data/ # Cleaned country‑year panel (from ENTSO‑E)
├── notebooks/
│ └── sbm_analysis.ipynb # Main DEA + regression analysis
├── src/
│ ├── sbm_engine.py # SBM solver with undesirable outputs
│ ├── panel_regression.py # Tobit / fixed‑effects regression
│ └── ibd_scoring.py # Institutional Barrier Density index construction
├── results/
│ └── efficiency_scores.csv
├── requirements.txt
└── README.md
```
---

## 🚀 Getting Started

```bash
pip install -r requirements.txt
jupyter notebook notebooks/sbm_analysis.ipynb
```
## 📄 License
[MIT](https://opensource.org/licenses/MIT)
