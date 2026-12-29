# APOMORPH-VDW-Metamaterial: Adaptive Van der Waals Metamaterial with Dynamic Stiffness Switching & Piezoelectric Impact Recovery

A physics-informed Monte-Carlo impact simulation evaluating **APOMORPH-VDW** — a bio-inspired cellular metamaterial architecture combining $\text{TaSe}_2/\text{MoS}_2$ structural superlubricity, reversible disulfide self-healing elastomers, and nanostructured $\text{AlN}$ piezoelectric energy harvesting for soft robotics and unmanned aerial vehicles.

## Overview
Conventional robot and drone airframes face a fundamental mechanical trade-off: rigid lattices preserve structural geometry under normal flight loads but transmit destructive peak deceleration (`G-force`) and accumulate brittle fractures upon high-speed impact, whereas passive soft foams cushion low-speed collisions but bottom out (`densification`) at high velocities without recovering kinetic energy.

This repository models a nonlinear cellular impact buffer ($25\text{ mm}$ thickness, $1.2\text{ kg}$ chassis) using a 2nd-order Runge-Kutta (`RK2`, $\Delta t = 0.05\text{ ms}$) integrator with explicit energy conservation auditing across impact velocities $2.00\text{ m/s}$ to $12.00\text{ m/s}$ (15 Monte-Carlo seeds), comparing:
1. **Rigid Lattice ($12.0\text{ MPa}$):** High structural rigidity under normal loads, severe peak deceleration, and progressive brittle fracture above critical strain ($\varepsilon_{\text{crit}} = 0.035$).
2. **Passive Soft Foam ($1.8\text{ MPa}$):** Low-speed cushioning followed by nonlinear densification (`bottoming-out`) and permanent foam crushing above $\varepsilon_{\text{crit}} = 0.28$, with zero energy recovery.
3. **`APOMORPH-VDW` (Adaptive $12.0 \to 1.8\text{ MPa}$):** Maintains rigid structural support at rest/low strain, transitions smoothly into a phonon-assisted superlubricious damping state above trigger strain ($\varepsilon > 0.08$), recovers micro-damage via dynamic disulfide bond reformation, and converts a conservative fraction ($\eta_{\text{piezo}} = 0.24$) of viscoelastic damping work into electrical energy via $\text{AlN}$ piezoelectric elements.

## Benchmark Results
![Impact Benchmark](apomorph_impact_benchmark.png)

*Values reported as mean across 15 Monte-Carlo seeds (`± 1 SD` shaded on all three deceleration curves); `E-Balance` verifies numerical conservation of total mechanical energy across rebound, thermal dissipation, and piezoelectric harvesting.*

| Impact Velocity | Rigid Peak G | Soft Foam Peak G | APOMORPH Peak G | Rigid Integrity | Soft Foam Integrity | APOMORPH Integrity | Piezo Recovery | E-Balance |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2.00 m/s** | 512.8 G | **203.5 G** | 466.7 G | 100.0% | 100.0% | **100.0%** | 0.7% | 99.6% |
| **3.25 m/s** | 846.5 G | **347.5 G** | 694.9 G | 99.4% | 100.0% | **100.0%** | 0.8% | 99.5% |
| **4.50 m/s** | 1187.3 G | **505.8 G** | 802.3 G | 98.4% | 100.0% | **100.0%** | 1.1% | 99.5% |
| **5.75 m/s** | 1537.2 G | **679.6 G** | 840.9 G | 97.3% | 100.0% | **100.0%** | 1.6% | 99.5% |
| **7.00 m/s** | 1897.3 G | **870.1 G** | 872.3 G | 96.2% | 100.0% | **100.0%** | 2.4% | 99.5% |
| **8.25 m/s** | 2268.0 G | 1078.5 G | **900.1 G** | 95.2% | 99.9% | **100.0%** | 3.3% | 99.5% |
| **9.50 m/s** | 2648.4 G | 1302.7 G | **926.3 G** | 94.4% | 99.2% | **99.9%** | 4.1% | 99.3% |
| **10.75 m/s** | 3038.4 G | 1545.5 G | **1074.3 G** | 93.3% | 98.3% | **99.7%** | 4.6% | 99.1% |
| **12.00 m/s** | 3439.2 G | 1809.4 G | **1292.3 G** | 92.3% | 97.4% | **99.4%** | 5.0% | 98.9% |

### Key Takeaways & Physical Limitations
- **High-Velocity Cushioning Crossover ($\ge 8.25\text{ m/s}$):** While passive soft foam yields lower deceleration at low speeds ($2.00\text{--}7.00\text{ m/s}$), `APOMORPH-VDW` outperforms both rigid and soft baselines at high-energy impacts ($8.25\text{--}12.00\text{ m/s}$), reducing peak deceleration by **62.4%** relative to the rigid lattice (`1292.3 G` vs `3439.2 G`) and **28.6%** relative to bottomed-out soft foam (`1809.4 G`).
- **Self-Healing Trade-Offs & Model Assumptions:** Post-impact structural integrity (`99.4%` at $12.00\text{ m/s}$ vs `92.3%` rigid and `97.4%` soft foam) reflects the modeled disulfide bond reformation factor (recovering $82\%$ of reversible micro-damage, i.e., residual damage penalty $0.18$) rather than zero physical micro-cracking.
- **Conservative Piezoelectric Budget:** Piezoelectric energy recovery (`0.7%–5.0%` of initial kinetic energy) is bounded by $\eta_{\text{piezo}} = 0.24$ applied strictly to viscoelastic damping work within the `RK2` energy conservation loop (`98.9%–99.6%` energy balance closure).

## Quickstart
```bash
pip install numpy matplotlib
python apomorph_impact_sim.py
```

## Origin
Concept synthesized via autonomous cross-domain ideation ([Frankenstein-Lab-247](https://github.com)) and validated via Monte-Carlo `RK2` impact simulation.
