# Discrete Event Simulation of a Semiconductor Supply Chain

**IEE-545: Advanced Simulating Stochastic Systems — Final Project**  
Manuel Castillo · Gerald Shen · December 2025

---

## Overview

This project develops an **Event Relationship Graph (ERG)** of a multi-echelon semiconductor supply chain and uses it to derive an ERG-driven discrete-event simulation implemented in Python with the [SimPy](https://simpy.readthedocs.io/) library.

The ERG-driven model is validated against a manually built benchmark simulation of the same system. Both models capture raw-material sourcing, assembly operations, customer ordering, inventory management, and financial flows. Validity is assessed by comparing key performance indicators (KPIs) across confidence intervals under multiple scenarios.

---

## Key Contributions

- **ERG methodology**: Identified core supply-chain events (material arrivals, assembly completions, deliveries, financial settlements) and their relationships in a structured graph.
- **Configuration-driven simulation**: The ERG is translated into a Python dictionary configuration. The simulation engine reconstructs all entities and event logic dynamically from this config — no code changes needed to modify suppliers, lead times, or assembly structure.
- **Validation**: ERG model KPIs overlap with benchmark model KPIs at the 99% confidence level across all tested scenarios, confirming the approach is sound.

---

## System Description

| Component | Description |
|---|---|
| Raw-material sourcing | External suppliers + internal production, each with stochastic lead times |
| Assembly | Bill-of-materials (BOM)-based, triggers when all inputs are available |
| Customer demand | Periodic orders with uniform random quantities; backlog on stockout |
| Financial flows | Accounts-payable (AP) on procurement; accounts-receivable (AR) on delivery |

---

## Scenarios Tested

| Scenario | Description |
|---|---|
| Base | Default supply chain parameters |
| Scale-Up | Increased production capacity |
| Added Raw Material | Additional raw material source introduced |

---

## Results (Base Scenario — 99% CI)

| KPI | ERG Model | Benchmark Model | CI Overlap |
|---|---|---|---|
| Finished goods delivered | 36,164,527 | 35,778,052 | ✓ |
| Profit | $3.62B | $3.58B | ✓ |
| Avg. cash balance | $1.56B | $1.50B | ✓ |
| Avg. FG inventory | 982,980 | 1,070,700 | ✓ |

---

## Files

| File | Description |
|---|---|
| `simulation_code.ipynb` | Full Python simulation — ERG model + benchmark model + experiments |
| `final_report.pdf` | 22-page project report with methodology, ERG diagrams, and results |

---

## Tech Stack

- Python 3 · SimPy · NumPy · Matplotlib
- Discrete-event simulation · Confidence interval analysis · Monte Carlo replication

---

## How to Run

1. Open `simulation_code.ipynb` in Jupyter or [Google Colab](https://colab.research.google.com/).
2. Run all cells in order.
3. The notebook runs both models across all scenarios and outputs KPI tables and comparison plots.
