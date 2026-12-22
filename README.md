<h1 align="center">Awesome Scientific RSI</h1>

<p align="center"><strong>Scientific RSI: A Survey of Recursive Self-Improvement in AI-Driven Scientific Research</strong></p>

<p align="center">Zican Qiao<sup>1</sup>, Jiafa Ruan<sup>1,2,3</sup>, Fanglei Xue<sup>4</sup>, Ruijie Quan<sup>1,2,3</sup>, Yi Yang<sup>1,2,3✉</sup></p>

<p align="center">
<sup>1</sup> College of Artificial Intelligence, Zhejiang University, Hangzhou 310058, China<br>
<sup>2</sup> Institute of Fundamental and Transdisciplinary Research, Zhejiang University, Hangzhou 310058, China<br>
<sup>3</sup> State Key Laboratory of Brain-Machine Intelligence, Zhejiang University, Hangzhou 310058, China<br>
<sup>4</sup> University of Washington, Seattle, WA 98195, USA<br>
✉ Corresponding author
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OpenReview-Coming%20Soon-475569" alt="OpenReview coming soon">
  <img src="https://img.shields.io/badge/Preprints.org-DOI%20Pending-475569" alt="Preprints.org DOI pending">
  <img src="https://img.shields.io/badge/Studies-90-1d4ed8" alt="90 studies">
  <img src="https://img.shields.io/badge/Benchmarks-22-047857" alt="22 benchmarks">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-6d28d9" alt="MIT license"></a>
</p>

<p align="center">
  <a href="#news">News</a> · <a href="#overview">Overview</a> · <a href="#taxonomy-and-statistics">Statistics</a> ·
  <a href="#coded-literature-index-90-studies">Studies</a> · <a href="#drywet-coupling-spectrum">Coupling</a> ·
  <a href="#benchmarks-and-evaluation-suites">Benchmarks</a> · <a href="#citation-bibtex">Citation</a> ·
  <a href="#contributing--license">Contribute</a>
</p>

## News

- **2026.12** · Initial repository release with the survey figures, coded literature index, and benchmark comparison.
- **Upcoming** · Preprint and OpenReview links will be added when available.

## Overview

What does a scientific agent learn from a failed experiment, a rejected proof, or a simulation that disagrees with measurements? **Scientific recursive self-improvement (Scientific RSI)** occurs when agents use scientific feedback to acquire or revise research capabilities they retain and use in later investigations.

![Scientific RSI overview showing how feedback changes reusable capabilities and how those changes are evaluated](assets/fig2_conceptual_overview.png)

### Core Operational Framework

Consider a failed measurement. Changing the next sample updates the **research state** $S_t$. Revising a calibration skill and reusing it in a later run changes the agent’s **research capabilities** $A_t$. Changing the rule that selects or validates future skill revisions modifies the **improvement mechanism** $U_t$.

The survey applies four criteria to each proposed update.

1. **G1 · Scientific grounding.** The agent has a specified role in a concrete investigation or in developing a scientific method or instrument.
2. **G2 · Feedback-driven acquisition or revision.** The agent participates in using scientific feedback to form, revise, select, or accept a capability. Human oversight is compatible with this criterion.
3. **G3 · Identifiable capability change.** A component of $A_t$ or $U_t$ changes. A new candidate or an updated posterior alone is insufficient.
4. **G4 · Retention and subsequent use.** The agent uses the retained change in a later action or round. This can occur within the same investigation or during instrument qualification.

Evaluation separates **agent improvement** (gain, retention, transfer), **scientific value** (validity, novelty, utility), and **cost and reliability** (resources, safety, robustness). To test the coupling interface, the survey proposes $G_{link} = J_{11}^{(c)} - J_{11}^{(i)}$. Both conditions receive computational and physical feedback under matched budgets. The first enables the specified link and the second disables it while preserving independent updates.

<details>
<summary>Explore the capability milestones and literature landscape</summary>

![Four capability milestones from tool use to a prospective self-evolving AI laboratory](assets/fig1_milestones.png)

The milestones describe capabilities that can coexist. The final laboratory is a research prospect.

![Literature landscape of computational, physical and dry–wet coupled Scientific RSI](assets/fig3_landscape.png)

Bracketed numbers refer to the survey bibliography. The landscape shows selected examples. The searchable index below reproduces Table 2.

</details>

## Taxonomy and Statistics

[Download the 90 studies](data/scientific_rsi_90_studies.csv) · [Download the 22 benchmarks](data/scientific_rsi_benchmarks.csv)

The environment is determined by the feedback that drives a retained update. A physical assay can validate a computational result without changing the agent’s capabilities.

| Feedback environment | Studies | Share |
| --- | :---: | :---: |
| Computational | 63 | 70.0% |
| Physical | 23 | 25.6% |
| Dry–Wet Coupled | 4 | 4.4% |

| Update target | Studies | Share |
| --- | :---: | :---: |
| Models, algorithms, and criteria (MAC) | 37 | 41.1% |
| Memory | 27 | 30.0% |
| Skills | 19 | 21.1% |
| Harness | 17 | 18.9% |
| Tools | 15 | 16.7% |

Targets overlap. **20 studies (22.2%)** update at least two components. The survey records **29 published or accepted studies (32.2%)**, including one non-archival workshop acceptance, and **61 preprints (67.8%)**. These shares describe the coded sample.

## Coded Literature Index (90 Studies)

Select a study to open its paper. A ✓ marks a coded update target and a – marks an unassigned target. The CSV includes full titles and bibliography keys.

### 1. Computationally Grounded Scientific RSI (63 Studies)

| Study | Venue | Domain | Memory | Skills | Tools | Harness | MAC |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [Agentomics](https://doi.org/10.1093/bioinformatics/btag250) | Bioinform. 2026 | Biomedical ML | ✓ | – | – | ✓ | – |
| [AgentRxiv](https://arxiv.org/abs/2503.18102) | arXiv 2025 | Multidisciplinary | ✓ | – | – | – | – |
| [AIDE²](https://arxiv.org/abs/2609.26457) | arXiv 2026 | ML research | ✓ | – | – | ✓ | ✓ |
| [AlgoEvo](https://arxiv.org/abs/2609.15820) | arXiv 2026 | Algorithm discovery | ✓ | ✓ | – | – | – |
| [AutoScientists](https://arxiv.org/abs/2605.28655) | NeurIPS 2026 | Biomedical ML | – | – | – | ✓ | – |
| [BioMedAgent](https://doi.org/10.1038/s41551-026-01634-6) | Nat. BME 2026 | Biomedical data science | ✓ | – | – | – | – |
| [CGMega Algorithm Evolution](https://doi.org/10.64898/2026.08.16.745117) | bioRxiv 2026 | Multi-omics methods | ✓ | – | – | – | – |
| [Coupled Harness–Model Evolution](https://arxiv.org/abs/2610.17740) | arXiv 2026 | Equation discovery | – | – | ✓ | ✓ | ✓ |
| [CrossMatAgent](https://doi.org/10.1002/aidi.202500063) | Adv. Intell. Discov. 2026 | Materials science | – | – | – | – | ✓ |
| [DiscoveryAgent](https://arxiv.org/abs/2611.21950) | arXiv 2026 | Astronomy | ✓ | – | – | – | – |
| [Dream-COP](https://arxiv.org/abs/2610.36618) | arXiv 2026 | Combinatorial optimization | – | – | – | – | ✓ |
| [Dream-RSI](https://arxiv.org/abs/2609.14858) | arXiv 2026 | Numerical algorithms | – | – | – | – | ✓ |
| [DreamProver](https://arxiv.org/abs/2604.26311) | COLM 2026 | Formal mathematics | ✓ | – | – | – | – |
| [DrSR](https://arxiv.org/abs/2506.04282) | arXiv 2025 | Equation discovery | ✓ | – | – | – | – |
| [DuoDiscover](https://arxiv.org/abs/2610.17184) | arXiv 2026 | Scientific software | – | – | – | – | ✓ |
| [EarthLink](https://arxiv.org/abs/2507.17311) | arXiv 2025 | Climate science | ✓ | – | ✓ | – | – |
| [El Agente Forjador](https://arxiv.org/abs/2604.14609) | arXiv 2026 | Quantum simulation | – | – | ✓ | – | – |
| [El Agente Gráfico](https://arxiv.org/abs/2602.17902) | arXiv 2026 | Materials characterization | – | – | – | ✓ | – |
| [EnzymeRSI](https://arxiv.org/abs/2611.06321) | arXiv 2026 | Enzyme design | – | – | – | ✓ | ✓ |
| [EvoAbstract / Fermat](https://doi.org/10.52202/085713-1298) | NeurIPS 2025 | Formal mathematics | – | – | – | – | ✓ |
| [EvoScientist](https://arxiv.org/abs/2603.08127) | arXiv 2026 | ML research | ✓ | – | – | – | – |
| [GenoMAS](https://doi.org/10.18653/2026.findings-emnlp.1395) | EMNLP Find. 2026 | Genomics | ✓ | – | – | – | – |
| [Growing an Agent/Prover Interface](https://arxiv.org/abs/2609.39544) | arXiv 2026 | Formal mathematics | – | – | ✓ | – | – |
| [GSO](https://arxiv.org/abs/2609.39148) | arXiv 2026 | Biomed. / sci. viz. | – | ✓ | – | – | – |
| [HarnessSR](https://arxiv.org/abs/2610.16966) | arXiv 2026 | Equation discovery | – | – | – | ✓ | – |
| [Hierarchical Memory for Modeling](https://arxiv.org/abs/2607.07666) | arXiv 2026 | Computational pharmacology | ✓ | – | – | – | – |
| [HypoForge](https://arxiv.org/abs/2608.25770) | arXiv 2026 | Computational science | – | ✓ | – | – | – |
| [LEGO-Prover](https://arxiv.org/abs/2310.00656) | ICLR 2024 | Formal mathematics | ✓ | – | – | – | – |
| [MedAgentGym](https://arxiv.org/abs/2506.04405) | ICLR 2026 | Biomedical data science | – | – | – | – | ✓ |
| [Mimosa](https://arxiv.org/abs/2603.28986) | arXiv 2026 | Multidisciplinary | – | – | – | ✓ | – |
| [MolClaw](https://arxiv.org/abs/2604.21937) | arXiv 2026 | Computational chemistry | – | – | ✓ | – | – |
| [MoLRSI](https://arxiv.org/abs/2610.39714) | arXiv 2026 | Computational molecular science | ✓ | – | – | – | – |
| [Online Surrogate Repair](https://arxiv.org/abs/2609.07655) | arXiv 2026 | Computational discovery | – | – | – | – | ✓ |
| [OPERA](https://arxiv.org/abs/2608.05990) | arXiv 2026 | Optical experiments | – | – | ✓ | – | – |
| [Organon](https://arxiv.org/abs/2610.33046) | arXiv 2026 | Algorithms and systems | – | – | ✓ | ✓ | ✓ |
| [OriGene](https://doi.org/10.1101/2025.06.03.657658) | bioRxiv 2025 | Biomedicine | – | ✓ | – | – | – |
| [PDE-Controller](https://arxiv.org/abs/2502.00963) | ICML 2025 | PDE control | – | – | – | – | ✓ |
| [PegasusAI Studio](https://arxiv.org/abs/2611.13309) | arXiv 2026 | Astronomical imaging | – | – | ✓ | – | – |
| [Physics-Constrained Accelerator RL](https://doi.org/10.1088/2632-2153/ae2fa8) | MLST 2026 | Accelerator physics | – | – | – | – | ✓ |
| [Pipette (VLA training)](https://arxiv.org/abs/2606.12936) | arXiv 2026 | Laboratory simulation | – | – | – | – | ✓ |
| [PRAXIS](https://arxiv.org/abs/2605.23169) | arXiv 2026 | Bioinformatics | ✓ | ✓ | – | – | – |
| [ProofEvolve](https://arxiv.org/abs/2608.26334) | AAAI 2027 | Formal mathematics | ✓ | – | ✓ | – | – |
| [QMatSuite](https://arxiv.org/abs/2603.13191) | AI4Physics WS 2026 | Comp. materials | ✓ | – | – | – | – |
| [Radio Interferometry RL](https://doi.org/10.3847/1538-3881/ad88f6) | Astron. J. 2025 | Radio astronomy | – | – | – | – | ✓ |
| [Reap (Reaper-1)](https://arxiv.org/abs/2611.02678) | arXiv 2026 | Formal mathematics | – | – | – | – | ✓ |
| [REVERE](https://arxiv.org/abs/2603.20667) | COLM 2026 | ML research / replication | ✓ | – | – | ✓ | – |
| [RSI-Compass](https://arxiv.org/abs/2612.18769) | arXiv 2026 | ML research | – | ✓ | – | ✓ | – |
| [RSI-Opt](https://arxiv.org/abs/2610.32026) | arXiv 2026 | ML / scientific computing | – | – | – | – | ✓ |
| [SAGA](https://arxiv.org/abs/2512.21782) | Nat. Mach. Intell. 2026 | Materials design | – | – | – | – | ✓ |
| [SciAgentGym (SciForge / SciAgent)](https://arxiv.org/abs/2602.12984) | ICML 2026 | Computational science | – | – | – | – | ✓ |
| [SciDesignBench (RLSF)](https://arxiv.org/abs/2603.12724) | arXiv 2026 | Scientific inverse design | – | – | – | – | ✓ |
| [ScienceBuddy](https://arxiv.org/abs/2609.17523) | arXiv 2026 | Computational science | – | ✓ | – | ✓ | ✓ |
| [ScienceClaw](https://arxiv.org/abs/2610.08691) | arXiv 2026 | Computational science | – | ✓ | ✓ | – | – |
| [ScienceCUA](https://arxiv.org/abs/2611.03238) | arXiv 2026 | Scientific software | – | ✓ | – | – | – |
| [SciMARS](https://arxiv.org/abs/2611.12552) | arXiv 2026 | Computational science | – | – | – | ✓ | – |
| [SciToolAgent-Evo](https://arxiv.org/abs/2607.28692) | arXiv 2026 | Computational science | ✓ | – | ✓ | – | – |
| [Self-Learning XRD Agent](https://arxiv.org/abs/2610.07862) | arXiv 2026 | Materials characterization | – | ✓ | – | – | – |
| [Self-Modifying Lean Proof Agents](https://arxiv.org/abs/2607.17352) | arXiv 2026 | Formal mathematics | – | – | ✓ | ✓ | – |
| [SpikeRSI](https://arxiv.org/abs/2612.05516) | arXiv 2026 | Neuromorphic / SNN design | – | – | – | ✓ | ✓ |
| [STELLA](https://arxiv.org/abs/2507.02004) | arXiv 2025 | Biomedicine | – | ✓ | ✓ | – | – |
| [STP](https://arxiv.org/abs/2502.00212) | ICML 2025 | Formal mathematics | – | – | – | – | ✓ |
| [TTME](https://arxiv.org/abs/2610.32046) | arXiv 2026 | Math / algorithm discovery | ✓ | – | – | – | – |
| [TTT-Discover](https://arxiv.org/abs/2601.16175) | ICML 2026 | Math / algorithm discovery | – | – | – | – | ✓ |

### 2. Physically Grounded Scientific RSI (23 Studies)

| Study | Venue | Domain | Memory | Skills | Tools | Harness | MAC |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [A-Lab](https://doi.org/10.1038/s41586-023-06734-w) | Nature 2023 | Materials synthesis | ✓ | – | – | – | – |
| [A-Lab GPSS](https://arxiv.org/abs/2604.11957) | arXiv 2026 | Materials synthesis | – | – | – | – | ✓ |
| [AlphaFlow (physical case)](https://doi.org/10.1038/s41467-023-37139-y) | Nat. Commun. 2023 | Flow chemistry | – | – | – | – | ✓ |
| [ART of PIV](https://arxiv.org/abs/2610.41304) | arXiv 2026 | Experimental fluid mechanics | – | – | – | – | ✓ |
| [Beyond Scalar Objectives](https://doi.org/10.1021/acsnano.6c09449) | ACS Nano 2026 | Materials characterization | – | – | – | – | ✓ |
| [BioAgent](https://arxiv.org/abs/2610.41383) | arXiv 2026 | Lab automation | – | ✓ | – | – | – |
| [ChemBot](https://doi.org/10.1109/IROS61738.2026.11776438) | IROS 2026 | Chemical laboratory robotics | – | – | – | – | ✓ |
| [EndoRSI](https://arxiv.org/abs/2610.13376) | arXiv 2026 | Endoscopic robotics | – | – | – | – | ✓ |
| [Experimental Strategy Transfer](https://arxiv.org/abs/2610.21047) | arXiv 2026 | Quantum devices | – | ✓ | – | – | – |
| [Goal-Driven Optical Testbed](https://arxiv.org/abs/2611.04481) | arXiv 2026 | Experimental optics | – | – | – | – | ✓ |
| [GPT-4 Reticular Chemist](https://doi.org/10.1002/anie.202311983) | Angew. Chem. 2023 | Synthesis chemistry | ✓ | – | – | – | – |
| [HERA](https://arxiv.org/abs/2610.39074) | arXiv 2026 | Quantum devices | – | ✓ | – | – | – |
| [Human–AI Collaborative PLD/Raman](https://arxiv.org/abs/2511.11558) | arXiv 2025 | Materials synthesis | – | – | – | – | ✓ |
| [La Agente Óptima](https://arxiv.org/abs/2609.04564) | arXiv 2026 | Lab automation | – | – | – | ✓ | – |
| [LabApprentice](https://arxiv.org/abs/2611.40568) | arXiv 2026 | Lab automation / materials | ✓ | ✓ | ✓ | – | – |
| [LabEvolver](https://arxiv.org/abs/2607.27690) | arXiv 2026 | Lab automation | ✓ | – | – | – | – |
| [Learn on the Job](https://doi.org/10.1038/s41524-026-02005-0) | npj Comput. Mater. 2026 | Materials characterization | ✓ | ✓ | – | – | – |
| [Multi-instrument Autonomous Discovery (MAD)](https://arxiv.org/abs/2605.18033) | arXiv 2026 | Materials characterization | – | – | – | – | ✓ |
| [Multimodal Proteomics Lab Agents](https://doi.org/10.1038/s44320-025-00179-1) | Mol. Syst. Biol. 2026 | Proteomics | ✓ | – | – | – | – |
| [Polybot (adaptive decision interface)](https://doi.org/10.1038/s44286-025-00318-3) | Nat. Chem. Eng. 2025 | Electronic materials | – | – | – | – | ✓ |
| [Robotic Nanocrystal Platform](https://doi.org/10.1038/s44160-023-00250-5) | Nat. Synth. 2023 | Nanomaterials | – | – | – | – | ✓ |
| [SEA-Lab](https://doi.org/10.64898/2026.11.12.766090) | bioRxiv 2026 | Lab automation | – | ✓ | – | – | – |
| [WetRobo](https://arxiv.org/abs/2609.18435) | arXiv 2026 | Lab automation | – | ✓ | ✓ | – | – |

### 3. Dry–Wet Coupled Scientific RSI (4 Tier-4 Studies)

| Study | Venue | Domain | Memory | Skills | Tools | Harness | MAC |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [Aptamer Lab-in-the-Loop](https://arxiv.org/abs/2610.24806) | arXiv 2026 | Molecular design | – | – | – | ✓ | – |
| [FLIP](https://doi.org/10.1109/icra57385.2026.11696021) | ICRA 2026 | Lab robotics | – | – | – | – | ✓ |
| [Self-Building Labs](https://arxiv.org/abs/2610.23826) | arXiv 2026 | Lab automation | – | ✓ | – | – | – |
| [TwinBridge](https://arxiv.org/abs/2611.06442) | arXiv 2026 | Lab robotics | – | – | – | – | ✓ |

## Dry–Wet Coupling Spectrum

Table 5 distinguishes four levels of evidence. Tier 4 requires both environments to shape one retained capability (**joint updating**) or a change in one environment to alter a subsequent capability update in the other (**dependency propagation**). TwinBridge appears twice because its two stages illustrate different mechanisms.

### Tier 1: Dry–wet state exchange (S<sub>t</sub> only)

| Coupling mechanism | Representative study | Capability target & feedback relationship | Evidence status & scope |
| --- | --- | --- | --- |
| Closed-loop state exchange | [AMASE](https://doi.org/10.1126/sciadv.adu7426); [FINALES](https://doi.org/10.1016/j.matt.2023.07.016) | Physical measurements refine theory estimates or broker cross-facility tasks; A<sub>t</sub> fixed | Responsive dry–wet workflow; no retained capability update |

### Tier 2: Single-side or parallel RSI

| Coupling mechanism | Representative study | Capability target & feedback relationship | Evidence status & scope |
| --- | --- | --- | --- |
| Computational RSI + wet validation | [EnzymeRSI](https://arxiv.org/abs/2611.06321) | Comp. feedback evolves harness/algorithms; wet assays validate 10/32 luciferase hits | Retained updates computational; physical assay validates outputs |
| Physical RSI / independent branches | [A-Lab](https://doi.org/10.1038/s41586-023-06734-w); [AlphaFlow](https://doi.org/10.1038/s41467-023-37139-y) | Comp. screening + phys. route memory (A-Lab); separate twin vs. phys. predictors (AlphaFlow) | Retained single-side or parallel updates; no cross-env. coupling |

### Tier 3: Incomplete cross-environment trace

| Coupling mechanism | Representative study | Capability target & feedback relationship | Evidence status & scope |
| --- | --- | --- | --- |
| Partial cross-env. update trace | [X-Ray Calc 3](https://arxiv.org/abs/2609.28926); [BioAgent-World](https://arxiv.org/abs/2611.38930) | Real + synthetic curves revise fitting (X-Ray Calc 3); sim-trained policy tested physically | Operation demonstrated; agent-edit or twin-feedback link incomplete |
| Physical-to-twin revision (unpropagated) | [TWINE](https://arxiv.org/abs/2612.11456) | Predictive digital twin: physical-loop residuals revise twin evaluated on held-out runs | 7/7 open-regime gains, 6/7 closed-regime regressions; no dual-source or cross-env. propagation |

### Tier 4: Documented dry–wet coupled RSI

| Coupling mechanism | Representative study | Capability target & feedback relationship | Evidence status & scope |
| --- | --- | --- | --- |
| Joint Updating | [Self-Building Labs](https://arxiv.org/abs/2610.23826) | Loading skill: digital-twin geometry checks + physical contact/force trials | Executed on physical HPLC; per-source gains unisolated |
| Joint Updating | [Aptamer Lab-in-the-Loop](https://arxiv.org/abs/2610.24806) | Tool-use & screening rules: R2 wet screening + structural analysis revise rules | Reused in R3 design & synthesis order; yield unattributed |
| Dependency Propagation | [FLIP](https://doi.org/10.1109/icra57385.2026.11696021) | Simulator → weighing policy: physical powder errors calibrate RL training twin | Frozen policy tested on 5 powders; one-way pre-deployment |
| Joint Updating (stage 1) | [TwinBridge](https://arxiv.org/abs/2611.06442) | Visual event/progress predictor: sim. geometric targets + annotated real frames | Retained predictor supplies dense process rewards online |
| Dependency Propagation (stage 2) | [TwinBridge](https://arxiv.org/abs/2611.06442) | Policy & critics: sim.-initialized policy + retained predictor guide real RL + human fixes | 98% vs. 92% success (5 tasks, last 10 ep.); one-way predictor |

## Benchmarks and Evaluation Suites

A ✓ indicates a reported evaluation property in Table 6. A – means the compared protocol does not document it. Neither mark establishes a gain or its cause.

- **Task** covers scientific tasks or execution. **Ver.** compares versions, **Ret.** retests prior capabilities, and **Trans.** tests independent tasks, sources, or conditions.
- **Sci.** assesses scientific validity, originality, or utility. **Meta** tests the improvement mechanism.
- **P** indicates physical evaluation. **P/C** also includes evidence about a coupled update relationship.

### Task Performance and Execution

| Study | Task | Ver. | Ret. | Trans. | Sci. | Meta | P/C | Protocol |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| [DiscoveryBench](https://arxiv.org/abs/2407.01725) | ✓ | – | – | – | – | – | – | Reference discovery outcomes |
| [ScienceAgentBench](https://arxiv.org/abs/2410.05080) | ✓ | – | – | – | – | – | – | Executable analysis checks |
| [CORE-Bench](https://arxiv.org/abs/2409.11363) | ✓ | – | – | – | – | – | – | Reproduction against references |
| [LabOSBench](https://arxiv.org/abs/2606.16802) | ✓ | – | – | – | – | – | – | Simulated instrument operation |
| [FIRE-Bench](https://arxiv.org/abs/2602.02905) | ✓ | – | – | – | – | – | – | Experimental reasoning tasks |
| [MLE-bench](https://arxiv.org/abs/2410.07095) | ✓ | – | – | – | – | – | – | Executable ML competitions |

### Capability Evolution and Meta-Improvement

| Study | Task | Ver. | Ret. | Trans. | Sci. | Meta | P/C | Protocol |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| [ScienceClaw-Eval](https://arxiv.org/abs/2610.08691) | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | Frozen snapshots and replay |
| [RecurSciBench](https://arxiv.org/abs/2611.32508) | ✓ | ✓ | – | ✓ | – | – | – | Independent modeling tasks |
| [RSI-Compass](https://arxiv.org/abs/2612.18769) | ✓ | ✓ | – | ✓ | – | – | – | Base-to-Near harness/skill transfer (meta proposed) |
| [RSI4S-Bench](https://arxiv.org/abs/2612.10785) | ✓ | ✓ | – | ✓ | – | ✓ | – | Fixed vs. editable improver |
| [AIDE²](https://arxiv.org/abs/2609.26457) | ✓ | ✓ | – | – | – | ✓ | – | Matched outer-loop test |
| [SelfImprove-Bench](https://arxiv.org/abs/2611.02797) | – | ✓ | ✓ | ✓ | – | ✓ | – | Game replay, transfer, & improver control |

### Scientific Value and Research Outputs

| Study | Task | Ver. | Ret. | Trans. | Sci. | Meta | P/C | Protocol |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| [BLADE](https://arxiv.org/abs/2408.09667) | ✓ | – | – | – | ✓ | – | – | Expert and execution checks |
| [FantasticML](https://arxiv.org/abs/2612.03329) | ✓ | – | – | – | ✓ | – | – | Reconstructed human references |
| [AgentIdeaBench](https://arxiv.org/abs/2609.07611) | – | – | – | – | ✓ | – | – | Prior-art and idea assessment |
| [Ideation–Execution Gap](https://arxiv.org/abs/2506.20803) | ✓ | – | – | – | ✓ | – | – | Before/after execution review |
| [DFM-Bench](https://arxiv.org/abs/2610.23839) | ✓ | – | – | – | ✓ | – | – | Anonymized expert review |

### Physical and Coupled Evaluation

| Study | Task | Ver. | Ret. | Trans. | Sci. | Meta | P/C | Protocol |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| [LabEvolver](https://arxiv.org/abs/2607.27690) | ✓ | ✓ | – | – | – | – | P | Physical intervention counts |
| [Self-Building Labs](https://arxiv.org/abs/2610.23826) | ✓ | – | – | – | – | – | P/C | Physical use of revised skill |
| [FLIP](https://doi.org/10.1109/icra57385.2026.11696021) | ✓ | – | – | ✓ | – | – | P/C | Calibrated simulator; real tests |
| [TwinBridge](https://arxiv.org/abs/2611.06442) | ✓ | ✓ | – | – | – | – | P/C | Sim-init vs. scratch online RL (5 tasks) |
| [Robotic Chemistry Stress Test](https://arxiv.org/abs/2607.23045) | ✓ | – | – | – | – | – | P | Physical workflow stress test |

## Citation (BibTeX)

```bibtex
@article{qiao2026scientificrsi,
  title  = {{Scientific RSI: A Survey of Recursive Self-Improvement in AI-Driven Scientific Research}},
  author = {Qiao, Zican and Ruan, Jiafa and Xue, Fanglei and Quan, Ruijie and Yang, Yi},
  year   = {2026},
  note   = {Manuscript, preprint DOI pending}
}
```

## Contributing & License

For a correction, open an issue or pull request with the study name, bibliography key, affected field, and a passage from the original paper. For a new study, identify the feedback, the capability that changed, and its subsequent use.

To work from a fork, replace `<YOUR_GITHUB_ID>` with your account name.

```sh
git clone https://github.com/<YOUR_GITHUB_ID>/Awesome-Scientific-RSI.git
```

This repository is distributed under the [MIT License](LICENSE). The linked papers retain their respective copyrights.
