# Prometheus Quantum: Verified Hardware Overview

 *Portfolio Hub: 20 Quantum Repositories (22 Study Repositories Overall) · [Quantum Product Page](https://prometheusdynamics.ca/quantum/) · [Browse Evidence Directory](https://prometheusdynamics.ca/evidence/)*

**52% to 60% fewer billed hardware resources per confirmed molecular-energy result in our IBM and IQM chemistry benchmarks.** Our broader execution portfolio spans **seven processors from four hardware vendors - IBM (`ibm_fez`, `ibm_kingston`, `ibm_marrakesh`), IQM (`IQM Emerald`, `IQM Garnet`), Rigetti (`Rigetti Cepheus-1-108Q`), and QuEra (`QuEra Aquila`)** - evaluated on **44 execution dates from June through December 2026** across **1,750 completed benchmark jobs and tasks** (**1,762 unique cloud provider records**, **18,730 compiled circuits and schedules**, and **31.71 million measurement shots**, with zero duplicate IDs across 20 quantum repositories). Key studies were repeated across separated execution windows, with calibration changes identified where recorded.

- **Commercial chemistry headline (52% to 60% fewer billed QPU resources per confirmed molecular-energy result):** Across 172 hardware jobs and 3.76M shots on IBM Fez and IQM Emerald ([`prometheus-quantum-chemistry`](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-chemistry)), Prometheus's combined compilation, multi-circuit packing, and adaptive measurement workflow reduced billed IBM seconds by 51.8% to 52.8% and IQM credits by 58.9% to 60.0% versus the strongest tested SABRE O3 or TKET baseline per dual-run confirmed `<= 25 mHa` energy (49/49 early stops confirmed) - enabling more molecular evaluations within a fixed hardware budget and providing a basis for evaluating resource efficiency and energy accuracy on customer-selected chemistry and materials workloads. Separate correlated 8-qubit Linear H4 tests ([`prometheus-circuit-complexity-atlas`](https://github.com/PrometheusDynamicsCanada/prometheus-circuit-complexity-atlas)) reduced active-space energy error on IQM Emerald by 33.8% to 36.9%.
- **IQM 7-family sweep, equal-access packing & Amazon Braket validation:** On 20-qubit IQM Garnet (`84` jobs, `6Q-11Q`), Prometheus achieved the highest overall output agreement (`0.7609`) and led 5 of 7 family averages ([`prometheus-iqm-validation-campaign`](https://github.com/PrometheusDynamicsCanada/prometheus-iqm-validation-campaign)); on 54-qubit IQM Emerald, 4-way packing reduced Prometheus's 6-qubit credits by 75% versus separate runs while leading packed agreement (`0.8863`, `8/8` passes) at tied-lowest `3.00` credits. Separate studies cover 15-qubit repeated QFT passes on IBM Marrakesh (`5/5` vs. `0/5` baselines) and multi-window Amazon Braket execution on 108-qubit Rigetti Cepheus-1 and 256-atom QuEra Aquila ([`prometheus-braket-validation`](https://github.com/PrometheusDynamicsCanada/prometheus-braket-validation); note the 52%-60% chemistry savings were measured on IBM and IQM, motivating a Braket chemistry evaluation next).
- **Plain-English terms & availability:** **Compiler** maps an ideal circuit onto physical chip qubits; **Packing** runs multiple smaller circuits simultaneously on separated chip regions; **Measurement shots** are repeated circuit runs used to estimate output probabilities. **Available today:** supported pilot evaluations (including provider-selected joint chemistry pilots) and live Pilot Console demonstrations; partner funding builds the self-installable Python SDK, 24/7 queue failover, and always-on hosted web access.

![Prometheus reduced billed QPU resources by 52% to 59% vs. the best baseline](assets/fig0_simple_chemistry_cost.png)
*Summary figure: Billed IBM seconds and IQM credits per dual-run confirmed <= 25.0 mHa molecular-energy calculation across 24 unseen configurations (60 holdout jobs; live SPSA saved 52.8% on IBM and 60.0% on IQM).*

**[Read the detailed results](#detailed-results) · [Verify the data](#verify-the-data) · [Evaluate Prometheus on your workloads](https://prometheusdynamics.ca/connect/) · [Book a demonstration](mailto:william@prometheusdynamics.ca?subject=Prometheus%20Evaluation)**

---

<a id="detailed-results"></a>
## 1. Six Practical Questions & Primary Case Studies

| Question | Principal Measured Result | Case-Study Repository |
| :--- | :--- | :--- |
| **Can I spend less per chemistry result?** | **`52%-60%` fewer** billed IBM seconds & IQM credits vs. best baseline per confirmed `<= 25 mHa` energy (`172` jobs) | [`prometheus-quantum-chemistry`](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-chemistry) |
| **Can I get more work per processor unit?** | **`3.00x`** qualifying results/IQM credit, **`2.85x`/IBM s**, and **`-54.55%` IBM s/accepted** (4 families) | [`prometheus-quality-gated-packing`](https://github.com/PrometheusDynamicsCanada/prometheus-quality-gated-packing) · [`prometheus-iqm-execution`](https://github.com/PrometheusDynamicsCanada/prometheus-iqm-execution) |
| **Can demanding circuits pass quality checks?** | **`10/10` fresh + `5/5` (`+32h`)** `15Q` IBM QFT passes & **`5/5`** `12Q` IQM passes (`0` baseline passes) | [`prometheus-practical-execution-limits`](https://github.com/PrometheusDynamicsCanada/prometheus-practical-execution-limits) |
| **How does quality change as circuits widen?** | **`#1` `F_B = 0.7609`** (`23/42` cells, `5/7` families, `6/6` QAOA widths) in `84`-job `6Q-11Q` IQM Garnet sweep + **`30/36` (`83.3%`)** 3-way multi-cloud wins (`-33.8%` to `-36.9%` `8Q H4` error) | [`prometheus-iqm-validation-campaign`](https://github.com/PrometheusDynamicsCanada/prometheus-iqm-validation-campaign) · [`prometheus-circuit-complexity-atlas`](https://github.com/PrometheusDynamicsCanada/prometheus-circuit-complexity-atlas) |
| **How does automated queue & stopping behave?** | **`30/36` vs. `27/36`** accepted at `18 s` (IBM), **`22/36` vs. `12/36`** (IQM), **`0/31`** false early stops | [`prometheus-quantum-execution`](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-execution) |
| **Does it extend to Rigetti & neutral atoms?** | **`+150.1%` (`2.50x`)** mean `F_H` (`9.98x` at `16Q`), **`80.5x`/`12.4x`** lower `<Z^K>` err & `+6.61%` post-recal on `108Q` Rigetti + **`+18.11%`** `12`-atom optimum yield on `256`-atom QuEra Aquila | [`prometheus-rigetti-workload-calibration`](https://github.com/PrometheusDynamicsCanada/prometheus-rigetti-workload-calibration) · [`prometheus-braket-validation`](https://github.com/PrometheusDynamicsCanada/prometheus-braket-validation) |

## 2. Executive Compiler Summary (`N = 107` Completed 3-Way IBM Heron Jobs, `321` Circuits, `4,964,352` Shots)

*Hardware IDs:* `dbajlrhgv2cc73e6vuj0` .. `daf9p65nj4cs73ag3f20` across `ibm_fez`, `ibm_kingston`, and `ibm_marrakesh` (`4Q-23Q`, *(mean)* values shown; *(median)* values and `69`-job Dense `K_N` breakdown are in the expandable section below).

| Compiler (`N = 107` Completed 3-Way Jobs) | Output-Distribution Agreement `F_B` `(↑)` | Squared Hellinger `F_H` `(↑)` | `HOP` `(↑)` | `TVD` `(↓)` | `XEB` `(↑)` | Entropy `(↓)` | `2Q` `CZ` / Depth `(↓)` | Mean `F_B` Delta |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Qiskit SABRE O3** | `0.3494` | `0.2624` | `52.13%` | `0.6565` | `233.5` | `11.79` | `338.8` / `321.2` | Best Baseline (`27/107` wins) |
| **Quantinuum TKET** | `0.2971` | `0.2277` | `50.23%` | `0.7184` | `109.4` | `11.92` | `532.5` / `464.1` | `-14.97%` vs. SABRE |
| **Prometheus** | **`0.3780`** | **`0.2742`** | **`53.70%`** | **`0.6286`** | **`290.3`** | **`11.67`** | **`290.9` / `256.6`** | **`+8.17%` vs. S (`+26.31%` on `K_N`)** |

*Metric Key:* Output-distribution agreement is Classical Bhattacharyya Overlap `F_B = sum_x sqrt(P_ideal(x) * P_meas(x))` (which Studio UI screenshots label `"State Fidelity"`, distinct from `4^n` quantum state tomography); Squared Hellinger Fidelity is `F_H = F_B^2`. `(↑)` higher is better, `(↓)` lower is better; **bold** marks row winners.

---

<a id="verify-the-data"></a>
## Inspect the Evidence & Reproduce Supported Checks Offline

- **Command:** `python scripts/verify_portfolio_accounting.py`
- **Dependencies & measured runtime:** Python 3 standard library only (`0` cloud credentials, **`~0.08 s`** measured runtime; verifies `1,762/1,762` unique IDs, `0` cross-repo duplicates, `107`-job raw corpus arithmetic, and SHA-256 digests).
- **Start a pilot or investor briefing:** [william@prometheusdynamics.ca](mailto:william@prometheusdynamics.ca) | [prometheusdynamics.ca](https://prometheusdynamics.ca)


*Release note (`v2026.12.20`):* Added Repository #20 ([`prometheus-rigetti-workload-calibration`](https://github.com/PrometheusDynamicsCanada/prometheus-rigetti-workload-calibration), 2 live AWS Braket `ProgramSet` tasks on 108-qubit Rigetti `Cepheus-1-108Q`, 82 `#pragma braket verbatim` executables, 41,984 physical shots, 18.4432 USD settled promotional credits: zero-drift mirror-interleaved matched-`CZ` [`46.0`, `53.0`, `60.0` `CZ`] validation achieving `+150.1%` / `2.50x` mean `F_H` over Stock Qiskit SABRE O3 [`3.69x` over Stock Quantinuum TKET; `9.98x` `F_H` and `11.00x` `XEB` at `16Q`], `12/12` paired zero-extra-task calibration wins [`28/28` combined across IQM Garnet, IQM Emerald, and Rigetti Cepheus-1], and `80.5x` [`12Q`] / `12.4x` [`16Q`] lower diagonal `<Z^K>` expectation error vs. SABRE O3). Earlier additions: Added Repository #17 ([`prometheus-ibm-multi-island-conveyor`](https://github.com/PrometheusDynamicsCanada/prometheus-ibm-multi-island-conveyor), 153 completed 156Q IBM Heron jobs, 300 PUBs, 3,779,712 physical shots, 21.470895 settled Resource Units across `ibm_fez`, `ibm_marrakesh`, and `ibm_kingston` spanning `8Q-22Q`: `27/27` three-way cell wins vs. both SABRE O3 & TKET plus `17/18` adaptive-wave wins vs. SABRE O3 at `-0.6%` to `-4.0%` lower RU, `16/21` policy wins vs. Single-Island Control [`11/16` on `>= 2`-island executions + `5/5` quality-gated `1`-island retentions], `+74.5%` deep `214-660` 2Q-gate `F_B`, `6.54x` `22Q` `F_B`, and `-51.8%` 2Q gates vs. calibrated branched-tree on `12Q` closed rings), alongside Repository #16 ([`prometheus-ibm-adaptive-execution`](https://github.com/PrometheusDynamicsCanada/prometheus-ibm-adaptive-execution), 455 Heron jobs, 3.06M shots), plus Repository #18 ([`prometheus-ibm-coherence-validation`](https://github.com/PrometheusDynamicsCanada/prometheus-ibm-coherence-validation), 51 Heron jobs, 123 PUBs, 153,600 shots, 2.134079 RU: intra-job interleaved `T1` vs. `T2` phase-retention sweeps showing `+25.3%` mean / `+39.0%` median 8Q survival at `2,448 ns` and mirror-interleaved 5-arm matched-`CZ` benchmarks achieving `+71.5%` `F_H` vs. SABRE O3, `2.70x` `F_H` vs. TKET, and `+9.0%` mean / `+15.4%` median `F_H` over matched-`CZ` unprotected and uniform decoupling controls), and Repository #19 ([`prometheus-iqm-workload-calibration`](https://github.com/PrometheusDynamicsCanada/prometheus-iqm-workload-calibration), 20 live IQM Garnet & Emerald jobs, 80 PUBs, 41,984 shots, 19.25 settled credits: matched-`CZ` workload-regime execution & zero-extra-job post-measurement calibration achieving `+24.8%` mean `F_H` over SABRE O3, `+95.6%` / `1.96x` mean `F_H` over TKET, `16/16` paired calibration wins, and `8.35x` lower `<Z^12>` expectation error on `54Q` Emerald), updating reconciled portfolio totals to `1,762` unique cloud records (`1,750` completed benchmark jobs/tasks + `12` auxiliary records; `18,730` PUBs/schedules; `31.71M` shots; `0` duplicates).

---

## Deep-Dive Tables, Scientific Figures & All 20 Quantum Repositories

<details>
<summary><strong>1. Complete Directory of All 20 Quantum Repositories (1,762 Unique Cloud Records · 31.71M Shots) - Click to expand</strong></summary>

Global portfolio totals are maintained in [`PORTFOLIO_ACCOUNTING_LEDGER.json`](PORTFOLIO_ACCOUNTING_LEDGER.json) (`1,762` unique provider records = `1,750` completed benchmark jobs/tasks + `12` auxiliary records across `1,140` IBM Quantum, `572` IQM Resonance, and `50` AWS Braket tasks [`38` superconducting `Rigetti/IQM` + `12` `256`-atom `QuEra Aquila` analog `AHS` tasks]; `18,730` PUBs/schedules; `31,712,056` physical shots; `0` duplicates):

| # | Repository | Incremental Scope (`Jobs`, `PUBs`, `Shots`) | Focus, Dependencies & Measured Verifier Runtime |
| :---: | :--- | :---: | :--- |
| **1** | **[`prometheus-quantum-overview`](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-overview)** | Hub (`0` incremental) | Portfolio hub, [`ARCHITECTURE.md`](ARCHITECTURE.md), & 1,762-ID deduplication (`stdlib` · **`0.08 s`**) |
| **2** | **[`prometheus-quantum-chemistry`](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-chemistry)** | `172` jobs · `4,812` PUBs · `3,756,032` shots | `-52%` to `-60%` QPU cost vs. best baseline per confirmed `<= 25 mHa` calc (`numpy, scipy` · **`0.80 s`**) |
| **3** | **[`prometheus-practical-execution-limits`](https://github.com/PrometheusDynamicsCanada/prometheus-practical-execution-limits)** | `24` jobs · `1,648` PUBs · `1,687,552` shots | `10/10` fresh + `5/5` (`+32h`) `15Q` QFT passes + boundaries (`numpy` · **`80.6 s`**) |
| **4** | **[`prometheus-quantum-execution`](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-execution)** | `157` rec (`149` bench) · `2,509` PUBs · `2,093,568` shots | Queue management & sequential stopping (`0/31` false stops) (`numpy, scipy` · **`0.75 s`**) |
| **5** | **[`prometheus-ibm-parallel-execution`](https://github.com/PrometheusDynamicsCanada/prometheus-ibm-parallel-execution)** | `19` jobs · `586` PUBs · `655,360` shots | `2.85x` workloads/billed IBM second (`8-way` simultaneous) (`numpy` · **`0.33 s`**) |
| **6** | **[`prometheus-iqm-execution`](https://github.com/PrometheusDynamicsCanada/prometheus-iqm-execution)** | `59` jobs · `1,479` PUBs · `1,135,616` shots | `3.00x`/IQM credit `4-way` parallel & `+3.73%` dense compilation (`numpy, scipy` · **`3.25 s`**) |
| **7** | **[`prometheus-ibm-compiler-benchmarks`](https://github.com/PrometheusDynamicsCanada/prometheus-ibm-compiler-benchmarks)** | `10` jobs · `441` circs · `755,712` shots | Same-window 3-way IBM tournaments (`65/99` vs. S, `89/99` vs. T) (`stdlib/numpy` · **`0.04 s`**) |
| **8** | **[`prometheus-ibm-scaling-benchmarks`](https://github.com/PrometheusDynamicsCanada/prometheus-ibm-scaling-benchmarks)** | `17` jobs · `1,023` circs · `1,047,552` shots | `4Q-17Q` 3-QPU repeat (`453`-seed SABRE control) + `8Q-101Q` mirrors (`numpy` · **`0.26 s`**) |
| **9** | **[`prometheus-braket-validation`](https://github.com/PrometheusDynamicsCanada/prometheus-braket-validation)** | `22` tasks · `462` runs · `463,800` shots | `108Q` Rigetti 3-window + `256`-atom QuEra Aquila (`11-13` atoms) (`numpy, scipy` · **`1.34 s`**) |
| **10** | **[`prometheus-processor-selection`](https://github.com/PrometheusDynamicsCanada/prometheus-processor-selection)** | Shared (`33` job ZIPs in #12 + `4` in #7) | `2.75x` observed spread across sibling `156Q` IBM Heron chips (`stdlib` · **`0.04 s`**) |
| **11** | **[`prometheus-noise-aware-routing`](https://github.com/PrometheusDynamicsCanada/prometheus-noise-aware-routing)** | `14` jobs · `774` PUBs · `4,125,440` shots | Exploratory `30/40` routing wins vs. `10/40` SWAP losses (`stdlib/numpy` · **`0.04 s`**) |
| **12** | **[`prometheus-quantum-and-gpu-benchmarks`](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-and-gpu-benchmarks)** | `119` QPU jobs · `357` circs · `5,084,160` shots | `107` IBM + `12` Braket QPU jobs + separate `150`-run H100 study (`stdlib` · **`0.04 s`**) |
| **13** | **[`prometheus-quality-gated-packing`](https://github.com/PrometheusDynamicsCanada/prometheus-quality-gated-packing)** | `29` rec (`28` bench) · `121` PUBs · `186,368` shots | `-54.55%` IBM s/acc (4 families) & `ABCCBA` `4-way` vs. `8-way` (`numpy` · **`0.15 s`**) |
| **14** | **[`prometheus-circuit-complexity-atlas`](https://github.com/PrometheusDynamicsCanada/prometheus-circuit-complexity-atlas)** | `225` rec (`224` bench) · `708` PUBs · `1,782,272` shots | `3Q-17Q` Star-Hub, `H2/LiH/H4` Chemistry, `10Q` Matchgate & `5`-QPU Matrix (`numpy, qiskit` · **`1.29 s`**) |
| **15** | **[`prometheus-iqm-validation-campaign`](https://github.com/PrometheusDynamicsCanada/prometheus-iqm-validation-campaign)** | `214` rec (`212` bench) · `992` PUBs · `1,865,728` shots | `84`-job `6Q-11Q` `7`-family Garnet sweep + equal `4-way` packing & `H2/LiH` (`numpy` · **`0.68 s`**) |
| **16** | **[`prometheus-ibm-adaptive-execution`](https://github.com/PrometheusDynamicsCanada/prometheus-ibm-adaptive-execution)** | `455` jobs · `2,233` PUBs · `3,055,616` shots | `4Q-120Q` closed-loop Heron execution (`+16%/+22%` `8Q-24Q` `F_B`, `-57.8%` SPSA QPU time, `11` reroutes) (`numpy` · **`1.97 s`**) |
| **17** | **[`prometheus-ibm-multi-island-conveyor`](https://github.com/PrometheusDynamicsCanada/prometheus-ibm-multi-island-conveyor)** | `153` jobs · `300` PUBs · `3,779,712` shots | `8Q-22Q` multi-island conveyor (`27/27` vs. S&T + `17/18` waves vs. S, `+74.5%` deep `F_B`, `6.54x` `22Q` `F_B`, `-51.8%` ring vs. tree 2Q) (`numpy` · **`10.6 s`**) |
| **18** | **[`prometheus-ibm-coherence-validation`](https://github.com/PrometheusDynamicsCanada/prometheus-ibm-coherence-validation)** | `51` jobs · `123` PUBs · `153,600` shots | Intra-job `T1/T2` sweeps (`+25.3%/+39.0%` 8Q @ `2,448 ns`) & matched-`CZ` phase-stabilized execution (`+71.5%` `F_H` vs. S, `2.70x` vs. T, `+15.4%` med vs. Unprot.) (`numpy` · **`0.24 s`**) |
| **19** | **[`prometheus-iqm-workload-calibration`](https://github.com/PrometheusDynamicsCanada/prometheus-iqm-workload-calibration)** | `20` jobs · `80` PUBs · `41,984` shots | Matched-`CZ` (`46/53 CZ`) Garnet & Emerald regime execution + zero-extra-job calibration (`+24.8%` `F_H` vs. S, `1.96x` vs. T, `16/16` cal wins, `8.35x` `<Z^12>` err reduction) (`numpy` · **`0.09 s`**) |
| **20** | **[`prometheus-rigetti-workload-calibration`](https://github.com/PrometheusDynamicsCanada/prometheus-rigetti-workload-calibration)** | `2` tasks · `82` execs · `41,984` shots | Matched-`CZ` (`46/53/60 CZ`) `108Q` Rigetti `Cepheus-1` mirror-interleaved regime & zero-extra-task calibration (`+150.1%` / `2.50x` `F_H` vs. S, `9.98x` @ `16Q`, `12/12` cal wins, `80.5x`/`12.4x` `<Z^K>` err reduction) (`numpy` · **`0.23 s`**) |

*(Adjacent non-quantum repositories: [`argus-server-protection`](https://github.com/PrometheusDynamicsCanada/argus-server-protection) [`stdlib` · `0.06 s`] and [`Hyperion-fusion-telemetry`](https://github.com/PrometheusDynamicsCanada/Hyperion-fusion-telemetry) [`numpy, pandas` · `0.45 s`].)*

</details>

<details>
<summary><strong>2. Full Scientific Figures, Dense All-to-All K_N Mean/Median Table (N = 69) & Technical Mechanism Notes - Click to expand</strong></summary>

![Detailed Multi-Panel Scaling Atlas](assets/fig1_nonlocal_scaling_star_and_dense_kn.png)

![Charged Hardware Resources per Accepted Molecular-Energy Result](assets/fig0_opening_chemistry_charged_cost.png)

### Dense All-to-All `K_N` Subset (`N = 69` Completed 3-Way IBM Heron Jobs, `7Q-23Q`, `207` Circuits, `3,317,760` Shots)

| Compiler (`N = 69` `K_N` Jobs) | `F_B` *(mean / med)* `(↑)` | `F_H` *(mean / med)* `(↑)` | `HOP` *(mean / med)* `(↑)` | `TVD` *(mean / med)* `(↓)` | `XEB` *(mean / med)* `(↑)` | Entropy *(mean / med)* `(↓)` | `2Q` `CZ` / Depth *(mean)* `(↓)` | Pairwise Wins |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Qiskit SABRE O3** | `0.1731` / `0.0963` | `0.0745` / `0.0093` | `61.08%` / `59.19%` | `0.8035` / `0.8571` | `228.7` / `80.3` | `12.72` / `13.53` | `410.4` / `361.4` | `12 / 69` vs. Prom |
| **Quantinuum TKET** | `0.1091` / `0.0321` | `0.0466` / `0.0010` | `58.54%` / `58.72%` | `0.8761` / `0.9440` | `40.1` / `22.9` | `12.94` / `13.79` | `667.9` / `505.3` | `1 / 69` vs. Prom |
| **Prometheus** | **`0.2186` / `0.1444`** | **`0.0950` / `0.0208`** | **`63.55%` / `61.98%`** | **`0.7573` / `0.8089`** | **`316.1` / `185.7`** | **`12.54` / `13.37`** | **`352.0` / `279.8`** | **`+26.31%` mean (`+50.0%` med)** |

*(Full `N = 107` pooled medians: `F_B` `0.2076` Prom vs. `0.1645` SABRE / `0.0732` TKET; `F_H` `0.0431` vs. `0.0271` / `0.0054`; `HOP` `60.81%` vs. `57.32%` / `56.79%`; `TVD` `0.7501` vs. `0.8088` / `0.8851`; `XEB` `55.70` vs. `35.04` / `10.20`; Entropy `12.94` vs. `13.17` / `13.53`; `CZ` `317.0` vs. `351.0` / `559.0`; Depth `266.0` vs. `342.0` / `478.0`. Supporting docs: [`DETAILED_TECHNICAL_REPORT.md`](DETAILED_TECHNICAL_REPORT.md) · [`PUBLIC_DISCLOSURE.md`](PUBLIC_DISCLOSURE.md) · [`ARCHITECTURE.md`](ARCHITECTURE.md) · [`SCREENSHOT_GALLERY.md`](SCREENSHOT_GALLERY.md).)*

</details>
