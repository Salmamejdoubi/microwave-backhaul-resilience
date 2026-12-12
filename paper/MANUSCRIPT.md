# Capacity Optimisation and Resilience Assessment of Microwave Backhaul Networks for 5G and Beyond
## A link budget, adaptive modulation and multiband configuration approach
**Salma Mejdoubi**  
Private fun working manuscript · September 2024 

### Abstract
Microwave backhaul planning based exclusively on nominal throughput can leave critical services vulnerable to propagation degradation and infrastructure failures. this exploratory study develops a reproducible synthetic decision-support framework integrating link budgets, adaptive modulation, carrier aggregation, multiband resilience, antenna pointing and routing. Eight initial experiments are followed by a harmonised controlled validation of 33 configurations, 576 demand cases and three resource ceilings. At an illustrative ceiling of 20 resource units, peak-only selection passes every held-out stress in 24 cases, compared with 78 for resilience-aware selection. Nevertheless, only 78 of 376 robust design-feasible cases pass the stricter held-out set. Across three synthetic network topologies, residual-capacity-aware unsplittable routing improves mean delivered critical traffic from 80.6% to 86.5% in the mesh, from 79.7% to 82.8% in the ring, and does not improve the tree. Results support the value of explicit stress constraints and physical path diversity under stated assumptions, not vendor-specific performance or annual availability. The contribution is a transparent integrated benchmark; scientific novelty remains to be established.

**Keywords:** microwave backhaul; robust configuration selection; adaptive modulation; XPIC; multiband; network resilience.

## 1. Introduction
Mobile backhaul planning must address peak traffic demand and minimum critical traffic under degraded conditions. Wider channels, higher-order modulation and multiple carriers can raise nominal capacity, while rain attenuation, antenna misalignment and common-mode failures can reduce the capacity actually available. This study asks how a planning algorithm can incorporate critical throughput constraints alongside physical feasibility and resource requirements. The intended contribution is a transparent integrated exploratory workflow linking radio-level feasibility and network-level decisions, rather than a claim of novel radio technology or a vendor-specific performance ranking. Novelty relative to prior work remains to be established through a systematic literature review. Three exploratory research questions guide the work: (i) how do physical constraints change feasible configurations; (ii) does stress-aware selection improve performance on additional deterministic scenarios at matched resource ceilings; and (iii) how does residual-capacity-aware routing perform within different synthetic topologies?

## 2. Background and Literature Positioning

This study draws upon established theoretical foundations and engineering methodologies in microwave propagation, wireless backhaul planning and network resilience. The literature review adopts a focused narrative approach rather than a systematic review methodology.

Rain attenuation and terrestrial link availability models are established in ITU-R recommendations [1–3]. Previous research on chance-constrained optimisation addresses reliable bandwidth assignment and routing [4], while further studies investigate survivable wireless backhaul design [9].

Multiband capacity enhancement [5], topology planning [6], 5G fade-margin analysis [7] and automated link planning [8] represent established areas of investigation. Joint link-level and network-level reconfiguration for blockage recovery was also explored by Liu, Hu and Blough (2020) [10].

The present study seeks to build upon these foundations through a reproducible engineering framework integrating physical link constraints, critical and peak throughput requirements, individual carrier and group failures, antenna pointing effects and network routing.

Driven by scientific curiosity and practical engineering considerations, this research investigates the interactions between these dimensions within a unified computational environment. Its contribution lies in the integrated exploration and comparative assessment of these mechanisms under controlled synthetic scenarios. Further comparison with established optimisation algorithms is necessary to assess scientific novelty.

## 3. Methodology
### 3.1 Link and capacity model
The physical model uses free-space path loss, parabolic antenna gain and a static link budget. Frequencies are expressed in GHz and distances in km for equation (1); antenna diameter and wavelength are in metres for equation (2).

$$L_{FS}=92.45+20\log_{10}(f_{GHz})+20\log_{10}(d_{km}) \qquad (1)$$

$$G=10\log_{10}\left[\eta_a(\pi D/\lambda)^2\right] \qquad (2)$$

$$P_{Rx}=P_{Tx}+G_{Tx}+G_{Rx}-L_{FS}-L_{other} \qquad (3)$$

Here, $L_{other}$ includes fixed, branching, residual XPIC, rain, pointing and (in Module 09) illustrative gaseous losses. The static modulation feasibility test is

$$P_{Rx}-S_m-10\log_{10}(B/B_{ref})\geq 3\;\mathrm{dB} \qquad (4)$$

where $S_m$ is the synthetic sensitivity at reference bandwidth and the 3 dB term is an engineering reserve. The highest feasible modulation order $M$ determines the carrier capacity proxy, with $B$ in MHz:

$$C_i=0.75B\log_2(M),\quad C=\min(10000,\sum_i a_i C_i) \qquad (5)$$

Capacity is in Mbps; $a_i$ is the operational-state indicator. Aperture efficiency is 60%. All transmit powers and receiver sensitivities are illustrative. The harmonised model uses the following radio profiles (entries are modulation order / transmit power in dBm / reference sensitivity in dBm).

| Band | Reference bandwidth | Synthetic modes (M / Tx / sensitivity) |
|---|---:|---|
| 18 GHz | 56 MHz | 1024/17/−65; 256/18/−70; 64/20/−76; 16/22/−82; 4/23/−88 |
| 80 GHz | 250 MHz | 64/14/−65; 16/16/−72; 4/18/−79 |

Rain loss follows the specific attenuation relationship in [1] under a uniform path stress assumption:

$$A_R=kR^\alpha d \qquad (6)$$

Pointing loss at an affected endpoint uses a Gaussian main-beam approximation, with angular quantities in degrees:

$$\theta_{3dB}\approx70\lambda/D,\qquad L_p\approx12(\theta/\theta_{3dB})^2 \qquad (7)$$

Vertical correction is idealised and does not remove azimuth error. The approximation does not represent sidelobes or actual tracking dynamics. Neither the rain model nor the static modulation model estimates annual availability.

### 3.2 Configuration optimisation
For candidate configurations j, let C_j(s) be available capacity in scenario s, P peak demand, Q critical demand, and w_j an illustrative resource index. The peak-only baseline minimises w_j subject to C_j(normal) >= P. Resilience-aware selection adds C_j(s) >= Q for every specified stress scenario. The harmonised robust selection problem is written as

$$\min_{j\in J} w_j\quad\text{subject to}\quad C_j(0)\geq P,\; w_j\leq W \qquad (8)$$

$$C_j(s)\geq Q\quad\forall s\in S_{design} \qquad (9)$$

The peak-only baseline omits (9). Here $W$ is the resource ceiling. Exhaustive discrete enumeration identifies feasible alternatives in the finite catalogue. The resource index is not a monetary cost. Modules 02–06 vary their candidate sets, physical assumptions and stress criteria; results are therefore reported within each experiment, not pooled as a controlled comparative sequence.

### 3.3 Network optimisation
A synthetic graph contains five demand sites, two transit nodes, one gateway and eleven bidirectional microwave links. Edge capacities depend on the radio model. A conservative fixed shortest-distance routing baseline is compared with maximum flow from a super-source to the gateway, with per-source edges capped at demand. The upgrade experiment enumerates up to two upgrades among four selected links, ranking plans by minimum delivered critical traffic (excluding gateway failure), mean delivery, then upgrade count. Maximum flow assumes splittable traffic and perfect information.

## 4. Results
| Experiment | Key reproduced finding |
|---|---|
| Nominal budget | 168 configurations; 18 GHz / 5 km / 0.6 m: nominal margin 49.18 dB |
| Capacity-only selection | 3/32 peak-only versus 24/32 resilience-aware demand pairs |
| Link feasibility | 432/576 capacity-only versus 414/576 physically constrained robust cases |
| Rain and E-band outage | 51/576 peak-only versus 282/576 rain-aware cases |
| XPIC and carrier failure | 126/576 peak-only versus 186/576 robust; 58 selected cases survive pair loss |
| Multiband group outages | 18/576 peak-only versus 223/576 group-resilient cases |
| Pointing | 392/648 passive versus 486/648 ideal-correction E-band cases meet 1,500 Mbps |
| Network | Worst delivered critical throughput 840 to 1,250 Mbps after targeted upgrade |

### 4.1 Configuration and propagation trade-offs
At 5 km with 60 cm antennas, a synthetic 18 GHz 2+0 link (112 MHz) retains 1,680 Mbps at 25 mm/h horizontal uniform rain, while the example 80 GHz standalone link (1,000 MHz) reaches outage. A multiband link retains the conventional component. These configurations differ in resource use and bandwidth and are not equal-spectrum comparisons. Figure 1 shows this capacity trade-off.

[Figure 1. Modelled capacity versus uniform rainfall, Module 04. Radio profiles and bandwidths are synthetic. — see executed notebook](../notebooks/module_04/04_rain_attenuation_and_acm.ipynb)

### 4.2 Carrier, group and pointing failures
Module 05 shows that more carriers can improve retained throughput but add branching losses and share failure dependencies. In Module 06, the example multiband configuration retains 1,344 Mbps after E-band loss under 50 mm/h rain, but cannot retain traffic after loss of its conventional group under the same rain condition. Two conventional groups retain 756 Mbps after either group fails in the example; this is same-nominal-band frequency-group diversity, not a comparison of two conventional frequency bands. All architectures fail under common endpoint loss. Module 07's ideal vertical correction improves E-band critical-throughput feasibility from 392 to 486 cases, but leaves the tested dual-band count unchanged at 576/648 for the 1,500 Mbps threshold.

### 4.3 Network bottleneck intervention
In Module 08, fixed routing does not deliver all 1,500 Mbps in any scenario, while maximum flow succeeds in four of eight. Upgrading Y–G to a synthetic 4+0 112 MHz configuration yields full critical delivery in six of seven non-gateway-failure cases and 1,250 Mbps during transit X failure. The minimum excluding gateway failure improves by 48.8%. A sole gateway failure remains unsolved. This is a bounded case study, not proof of general network-wide gains.

### 4.4 Harmonised validation (Module 09)
To avoid conflating changes between earlier experiments, a shared synthetic radio model uses the Module 06 profiles, 7 dB aggregate branching loss for four carriers, 1 dB illustrative impairment for multicarrier groups, 60% aperture efficiency, 3 dB reserve, 75% net spectral efficiency and 10 Gbps ceiling. Rain is uniform with alternating H/V polarisation where applicable. Illustrative gaseous losses are 0.06 and 0.4 dB/km at 18 and 80 GHz respectively; these are sensitivity assumptions, not a P.676 calculation. The antenna resource term is proportional to group count and squared diameter. Resource units are arbitrary and do not estimate monetary costs. The 33 profiles and 576 demand cases are evaluated at ceilings of 10, 20 and 40 units. Both strategies require dry peak capacity; robust design additionally requires critical capacity at 25 mm/h and under each single-carrier loss at that rain rate. Held-out evaluation checks 40/60 mm/h, each whole-group loss at 40 mm/h, and a joint 3 dB sensitivity shift and 0.25 degree one-end pointing error at 40 mm/h. These scenarios are prespecified deterministic stress cases, not independent random observations or field data.

| Resource ceiling | Peak-only selected | Peak-only design pass | Peak-only held-out pass | Robust selected/design pass | Robust held-out pass |
|---|---:|---:|---:|---:|---:|
| 10 | 456 | 0 | 0 | 133 | 21 |
| 20 | 564 | 57 | 24 | 376 | 78 |
| 40 | 564 | 57 | 24 | 380 | 78 |

All columns have denominator 576 demand cases. At ceiling 20, 78/576 versus 24/576 pass the held-out tests; the robust selection rate is lower, so this is not a comparison conditional on selected cases. Increasing the ceiling from 20 to 40 makes four additional designs feasible but does not add held-out passes under the minimum-resource selection rule. A robust design is not necessarily robust to stronger group failures. The result is conditional on the chosen synthetic catalogue and resource weights.

[Figure 2. Demand cases passing every held-out stress, Module 09. — see executed notebook](../notebooks/module_09/09_harmonised_validation.ipynb)

### 4.5 Extended network comparison
Three synthetic eight-node topologies are tested with three demand levels (0.75, 1 and 1.5 times baseline), rain, E-band loss, each link failure and transit/gateway loss. The dynamic shortest-distance baseline admits full site demands sequentially in a fixed order, or rejects them when residual capacity is insufficient. The residual-capacity strategy first filters edges to those able to carry the entire site demand. Maximum flow provides a splittable upper bound; it may partially serve demand. All use identical scenario link capacities within each topology.

| Topology | Shortest distance | Residual capacity | Splittable upper bound |
|---|---:|---:|---:|
| Tree | 65.6% | 65.6% | 69.7% |
| Ring | 79.7% | 82.8% | 87.9% |
| Mesh | 80.6% | 86.5% | 88.5% |

Values are unweighted means of delivered demand fractions over each topology's non-gateway-failure scenario grid. All gateway failures deliver zero. The topologies have different edge counts, link configurations and failure scenario counts: this is not a controlled causal estimate of topology effects at equal investment. Fixed ordering also affects the unsplittable results. The mesh gains 5.9 percentage points over its own baseline, while the tree gains zero. Real routing protocols, queueing, convergence, spatial weather correlations and multi-gateway designs remain outside scope.

[Figure 3. Mean delivered critical traffic across non-gateway-failure scenarios, Module 09. — see executed notebook](../notebooks/module_09/09_harmonised_validation.ipynb)

## 5. Discussion and limitations
The study highlights the distinction between nominal capacity, scenario-based resilience, and annual availability. Radio redundancy does not guarantee independent network paths, and higher nominal capacity can coexist with poor critical service continuity. The resilience-aware algorithm is expected to outperform a peak-only rule on its own enforced criteria; the meaningful next investigation is the additional resources required and performance on independent stress cases. The present results are exploratory. Changes in branching/XPIC assumptions and polarisation treatment between the original eight modules prevent direct cross-module attribution; Module 09 supplies a consistent model for its own comparisons. Uniform rain, simplified sensitivity scaling, Gaussian pointing approximation and omitted gaseous attenuation in Modules 01–08, illustrative rather than validated gaseous loss in Module 09, terrain, interference and hardware constraints limit physical validity. Scenario grids are not sampled from real probability distributions. The network model is optimistic and uses a conservative baseline. Resource weights are arbitrary. No field data, proprietary tables or vendor qualifications are presented. These limitations and the harmonisation plan are detailed in AUDIT.md.

## 6. Conclusion
Explicit critical-throughput constraints offer a practical way to expose weaknesses in peak-only microwave dimensioning under stated synthetic stresses. A combined physical and network optimisation framework can support the exploration of configuration and bottleneck upgrades. The harmonised follow-up adds deterministic held-out stresses and three synthetic topologies. Before publication, radio and propagation assumptions require field or public-data calibration, comparison with established optimisation methods, realistic resource costs and broader independent network validation.

## References 
[1] ITU-R P.838-3 (2005), Specific attenuation model for rain for use in prediction methods. https://www.itu.int/rec/R-REC-P.838-3-200503-I/en

[2] ITU-R P.530-18 (2021), Propagation data and prediction methods required for the design of terrestrial line-of-sight systems. https://www.itu.int/rec/R-REC-P.530-18-202109-S/en

[3] ITU-R P.676-13 (2022), Attenuation by atmospheric gases and related effects. https://www.itu.int/rec/R-REC-P.676-13-202208-I

[4] Claßen, G., Koster, A. M. C. A., Coudert, D., and Nepomuceno, N. (2014). Chance-Constrained Optimization of Reliable Fixed Broadband Wireless Networks. INFORMS Journal on Computing. https://doi.org/10.1287/ijoc.2014.0605

[5] Ericsson (2016). Microwave backhaul gets a boost with multiband. Ericsson Technology Review. https://www.ericsson.com/en/reports-and-papers/ericsson-technology-review/articles/microwave-backhaul-gets-a-boost-with-multiband

[6] Multi-Objective Topology Planning for Microwave-Based Wireless Backhaul Networks (2016). IEEE Access. https://doi.org/10.1109/ACCESS.2016.2581187

[7] Availability and Fade Margin Calculations for 5G Microwave and Millimeter-Wave Anyhaul Links (2019). Applied Sciences, 9(23), 5240. https://doi.org/10.3390/app9235240

[8] Ferreira, E., Sebastião, P., Cercas, F., Sá Costa, C., and Correia, A. (2023). An Optimized Planning Tool for Microwave Terrestrial and Satellite Link Design. Future Internet, 15(2), 58. https://doi.org/10.3390/fi15020058

[9] Raayatpanah, M. A., Kabiri, M., Eshghi, F., Kelarestaghi, M., and Nepomuceno, N. (2023). Design of survivable wireless backhaul networks with reliability considerations. Computers & Operations Research. https://www.sciencedirect.com/science/article/pii/S0305054822003501

[10] Liu, Y., Hu, Q., and Blough, D. M. (2020). Joint link-level and network-level reconfiguration for urban mmWave wireless backhaul networks. Computer Communications, 164, 215–228. https://www.sciencedirect.com/science/article/abs/pii/S0140366420319587
