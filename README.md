# Capacity Optimisation and Resilience Assessment of Microwave Backhaul Networks for 5G and Beyond

*A link budget, adaptive modulation and multiband configuration approach*


*An independent, curiosity-driven research study in microwave engineering and resilient communication networks. Conducted in 2024, published in 2026 for visibility purposes*

## Research Motivation

This independent research project stems from my intellectual curiosity and professional interest in microwave transmission engineering, network resilience and mathematical optimisation.

Alongside my professional responsibilities in telecommunications, I have maintained an active interest in the scientific questions underlying practical engineering challenges. Drawing on my industry experience, I wanted to explore the relationships between transmission capacity, physical constraints and service continuity beyond conventional engineering practices.

The study provides an opportunity to deepen my theoretical understanding, investigate alternative engineering approaches and translate practical questions into structured computational experiments.

Ultimately, this research is driven by a personal desire to learn, explore and understand the engineering challenges that will shape future telecommunications networks.

## Research question
How can microwave backhaul planning jointly account for physical feasibility, critical and peak traffic demand, resource constraints and service continuity under degradation?

## Start here
- [Working manuscript](paper/MANUSCRIPT.md)
- [Harmonised validation](notebooks/module_09/09_harmonised_validation.ipynb)

## Experiments
| Module | Notebook |
|---|---|
| 01 | [Link budget fundamentals](notebooks/module_01/01_microwave_link_budget.ipynb) |
| 02 | [Configuration optimisation](notebooks/module_02/02_configuration_optimisation.ipynb) |
| 03 | [Link-budget constraints](notebooks/module_03/03_link_budget_constrained_optimisation.ipynb) |
| 04 | [Rain attenuation and ACM](notebooks/module_04/04_rain_attenuation_and_acm.ipynb) |
| 05 | [XPIC and carrier resilience](notebooks/module_05/05_xpic_branching_and_carrier_resilience.ipynb) |
| 06 | [Multiband resilience](notebooks/module_06/06_multiband_resilience.ipynb) |
| 07 | [Antenna pointing resilience](notebooks/module_07/07_antenna_pointing_resilience.ipynb) |
| 08 | [Network resilience optimisation](notebooks/module_08/08_network_resilience_optimisation.ipynb) |
| 09 | [Harmonised validation](notebooks/module_09/09_harmonised_validation.ipynb) |

Modules 01–08 are exploratory; Module 09 is the controlled comparison. Do not pool results across different assumptions.

## Computational Environment

The computational experiments are implemented in Python using Jupyter Notebook, NumPy, Pandas, Matplotlib and NetworkX. Each notebook presents the corresponding mathematical models, simulation scenarios and numerical results. Python dependencies are listed in `requirements.txt`.

## Main findings
At a resource ceiling of 20 illustrative units, Module 09 finds 78 of 576 demand cases pass every held-out stress for resilience-aware planning versus 24 for peak-only planning. Only 78 of 376 initially robust-feasible cases survive the stricter stress set. Mean critical traffic delivery in the mesh improves from 80.6% to 86.5% under residual-capacity-aware routing; the tree does not improve.

## Data, limitations and publication
All experimental inputs are synthetic; no proprietary source documents, internal configuration tables or operational network records are required or distributed. Radio profiles and resource costs are illustrative. The study does not establish vendor-specific performance, statistical annual availability, field validation or demonstrated scientific novelty. The repository is private pending author review and independent reproduction. No open-source licence has been selected.
