# Dilemma Zone Protection Using Loop Detectors and Reinforcement Learning

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)
[![Poster PDF](https://img.shields.io/badge/Poster-PDF-blue.svg)](docs/poster.pdf)
[![Slides PDF](https://img.shields.io/badge/Slides-PDF-blue.svg)](docs/presentation-jan2025.pdf)

> **Research Record (Code Unavailable):** This repository archives the VISSIM microscopic traffic simulation model, final poster, and presentation from my 9th-grade Independent Science Research (ISR) project at University School of Milwaukee (2024–2025). The original Python/PyTorch DQN and VISSIM COM interface scripts were lost during a relocation and are intentionally not reconstructed here.

## Research Question & Motivation

When a traffic signal transitions from green to yellow, approaching drivers can enter a **dilemma zone (DZ)**—the road segment where it is difficult to either stop safely before the stop bar or clear the intersection before red. Dilemma-zone conflicts are a major contributor to rear-end collisions and red-light running at high-speed signalized intersections (NHTSA, 2023).

Existing dynamic DZ protection systems typically rely on radar or video tracking sensors, whose hardware and installation costs limit deployment. By contrast, inductive loop detectors are already buried at millions of intersections, though they only provide point-in-time occupancy and count signals rather than continuous vehicle trajectories. This project investigates whether a **Deep Q-Network (DQN)** signal controller trained on simulated loop-detector inputs can reduce simulated dilemma-zone exposure at a calibrated suburban intersection without radar detection.

## Key Simulation Findings

All metrics below were evaluated in a calibrated PTV VISSIM microscopic simulation of the westbound approach at **Brown Deer Rd. & N. Range Line Rd.** (River Hills, WI).

![VISSIM model of Brown Deer Rd. and Range Line Rd.](figures/vissim-intersection-model.jpg)
*Figure 1. Calibrated PTV VISSIM 2025 intersection model of Brown Deer Rd. & N. Range Line Rd. overlaid on satellite imagery (`simulation/model1.inpx`).*

| Evaluation Dimension | Scope | Reported Simulation Result |
|---|---|---|
| **Testbed Calibration** | Simulated vs. 2018 field traffic counts & speeds | GEH statistic satisfied at 85% threshold; mean speed difference < 2.5 mph |
| **Learning Convergence** | DQN vs. tabular Q-learning baseline (200 episodes / 12,000 cycles) | Stabilized in **18 episodes** vs. **67 episodes** for tabular Q-learning |
| **Arrival Distribution** | 1,000 simulated signal cycles | **+83.5%** green arrivals; **−54.2%** yellow arrivals; **−71.6%** red arrivals |
| **Dilemma Zone Geometry** | 1,000 simulated signal cycles | **−46.7%** DZ length; **35.1%** closer to stop bar |
| **Safety Proxies** | 1,000 simulated signal cycles | **−52%** red-light violations; **−78%** abrupt stops |
| **Protection Tradeoff** | 1,000 simulated signal cycles | **5.3%** false alarm rate; **2.7%** missed detection rate |
| **Radar Baseline Comparison** | 40 simulated hours (20 × 2-hr runs, averaged) | Lower cumulative DZ-trapped vehicles and lower cumulative intersection delay than a simulated radar-based benchmark (Rahman et al., 2023) |

**Recognition:**
- **Third Place, Engineering & Physics**, Badger State Science and Engineering Fair (BSSEF), March 8, 2025.
- **Naval Science Award (Engineering)**, Office of Naval Research (ONR), USM Science and Engineering Fair, February 6, 2025.

## Approach & Methodology

```mermaid
flowchart LR
    A["Field Data & Survey<br/>Brown Deer Rd. @ Range Line Rd.<br/>(5-day 2018 counts/speeds + yellow-phase video)"] --> B["VISSIM 2025 Calibration<br/>(GEH 85%, speed diff &lt; 2.5 mph)"]
    B --> C["Offline-Online DQN Training<br/>200 episodes (12,000 cycles)<br/>Target net + replay buffer"]
    C --> D["Real-Time COM Control Loop<br/>State: loop triggers, speed, position<br/>Actions: extend green / extend red"]
    D --> E["Simulation Evaluation<br/>1,000 cycles + 40-hr benchmark<br/>vs. Rahman et al. (2023)"]
```

1. **Field Characterization:** Collected intersection geometry, signal timings, loop-detector positions, yellow-phase vehicle speed observations, and 15-minute traffic volume/speed records (five days in 2018, pre-construction) on the westbound approach.
2. **Microscopic Simulation Calibration:** Built the intersection in PTV VISSIM 2025 (`simulation/model1.inpx`) and tuned driving behavior parameters until simulated volumes and speeds matched field distributions.
3. **RL Controller Design:** Formulated a dual-action DQN (PyTorch; learning rate `0.001`, discount factor `0.95`, epsilon-greedy exploration) capable of extending green or all-red intervals based on loop-detector state features. Early training runs failed to converge after 100 episodes due to Q-value instability and over-extended green phases; adding target network updates, an experience replay buffer, and a time penalty on prolonged extensions stabilized training.
4. **Benchmarking:** Evaluated safety and delay metrics across 1,000 simulated cycles and compared 40 hours of simulated operation against a radar-based strategy modeled after Rahman et al. (2023).

## Repository Structure & 3-Minute Reading Guide

If you have 3 minutes, start with **`docs/poster.pdf`** for the full visual summary of results and charts, then inspect **`figures/vissim-intersection-model.jpg`** and **`docs/presentation-jan2025.pdf`** (slides 6–10 for calibration and evaluation plots, slide 12 for references).

```text
.
├── README.md
├── LICENSE
├── docs/
│   ├── poster.pdf                  # Final science fair poster (all result plots)
│   └── presentation-jan2025.pdf    # January 2025 project defense slides
├── figures/
│   └── vissim-intersection-model.jpg
└── simulation/
    ├── README.md                   # VISSIM version, network inventory & limitations
    ├── model1.inpx                 # PTV VISSIM 2025 intersection network XML
    └── model1.layx                 # VISSIM display layout
```

## Context & Contribution

This project was conducted independently by **Iris Liu** as part of the Independent Science Research (ISR) course at University School of Milwaukee (2024–2025, 9th grade).

- **Course & Science Fair Advising:** Mr. Wade Bosworth taught the USM Independent Science Research course, met weekly in class, reviewed my lab notebook, monitored progress, and advised on science fair preparation; he did not direct the research itself.
- **Statistical Guidance:** Dr. Greg Marks (USM high school science teacher) guided me step by step through the statistical analysis and verified the results.
- **Open-Source References:** The original RL and VISSIM COM implementation drew on public reference repositories cited in `docs/presentation-jan2025.pdf` (`bagrouptoronto/vissim-advanced`, `keon/deep-q-learning`, `JasonSloan/RL-Algrithoms-Reimplementation`, and `Pegah-Ardehkhani/Reinforcement-Learning-Algorithms-from-Scratch`).

## Limitations & Open Questions

1. **Missing Source Code & Raw Logs:** The Python/PyTorch DQN code, COM interface scripts, and raw 1,000-cycle evaluation logs were lost during a move. Because `simulation/model1.inpx` only contains the baseline `FIXEDTIME` signal controller (120 s cycle, 3 phases), the RL training and evaluation results in `docs/poster.pdf` cannot be independently re-executed from this archive alone.
2. **Simulation-Only Validation:** All safety and delay improvements were measured in VISSIM under calibrated synthetic traffic demand. No field testing was conducted on physical traffic controllers, where sensor dropout, weather, and mixed driver compliance introduce additional variance.
3. **Single-Approach Scope:** Calibration and evaluation focused on one suburban approach (westbound Brown Deer Rd. & Range Line Rd.). Generalizing to coordinated multi-intersection corridors or high-pedestrian urban intersections remains untested.
4. **Over-Protection Bias:** The 5.3% false alarm rate vs. 2.7% missed detection rate indicates that the reward weighting favored caution (extending green unnecessarily in some cycles). Quantifying the exact Pareto frontier between dilemma-zone risk and cross-street delay is an open next step.

## Key References

- Gazis, D., Herman, R., & Maradudin, A. (1960). The problem of the amber signal light in traffic flow. *Operations Research*, 8(1), 112–132.
- Sharma, A., Bullock, D., & Peeta, S. (2011). Estimating dilemma zone hazard function at high speed isolated intersection. *Transportation Research Part C*, 19(3), 400–412.
- Chang, G., Franz, M. L., & Liu, Y. (2013). Design and evaluation of an intelligent dilemma-zone protection system for a high-speed rural intersection. *Transportation Research Record*, 2356, 1–8.
- Rahman, M., Kang, M. W., & Biswas, P. (2023). Dynamic dilemma zone protection system for high-speed signalized intersections: A comprehensive safety-operational assessment. *Transportation Engineering*, 12, 100174.
- NHTSA (2023). *Traffic Safety Facts 2023*. U.S. Department of Transportation.

## License

Documentation, figures, and simulation model files are released under [CC-BY-4.0](LICENSE).
