<h1 align="center">Awesome Scientific RSI</h1>

<p align="center"><strong>Scientific RSI: A Survey of Recursive Self-Improvement in AI-Driven Scientific Research</strong></p>

<p align="center">Zican Qiao<sup>1</sup>, Jiafa Ruan<sup>1,2,3</sup>, Fanglei Xue<sup>4</sup>, Zhiliang Wu<sup>5</sup>, Ruijie Quan<sup>1,2,3</sup>, Yi Yang<sup>1,2,3✉</sup></p>

<p align="center">
<sup>1</sup> College of Artificial Intelligence, Zhejiang University, Hangzhou 310058, China<br>
<sup>2</sup> Institute of Fundamental and Transdisciplinary Research, Zhejiang University, Hangzhou 310058, China<br>
<sup>3</sup> State Key Laboratory of Brain-Machine Intelligence, Zhejiang University, Hangzhou 310058, China<br>
<sup>4</sup> University of Technology Sydney, Sydney, NSW 2007, Australia<br>
<sup>5</sup> College of Computer Science and Technology, Zhejiang University, Hangzhou 310058, China<br>
✉ Corresponding author · <a href="mailto:yangyics@zju.edu.cn">yangyics@zju.edu.cn</a>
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

- **2027 manuscript** · The figures and tables follow the revised survey. The literature search covers work available through December 2026.
- **2026.12** · We released the first study index, benchmark comparison, and survey figures.

Preprint and OpenReview links will appear here when available.

## Overview

A scientific agent can retry a failed experiment without changing how it handles the next one. **Scientific RSI** is a paradigm in which agents use scientific feedback to acquire or revise a research capability or its update operator, retain the change, and reuse it in later research.

The survey covers **221 references**. The [study index](#coded-literature-index-90-studies) records what changed in 90 studies. The [coupling spectrum](#drywet-coupling-spectrum) traces how computational and physical feedback interact. The [benchmark comparison](#benchmarks-and-evaluation-suites) shows which claims each evaluation can test.

![Scientific RSI Conceptual Overview and Survey Roadmap](assets/fig2_conceptual_overview.png)

<details>
<summary>Fig. 1 · Four capability milestones and Fig. 3 · Literature landscape</summary>

![Four Capability Milestones toward Scientific RSI](assets/fig1_milestones.png)

![Literature Landscape of Scientific RSI](assets/fig3_landscape.png)

*The numbers in Fig. 3 refer to the survey bibliography. AlphaFlow [64] appears twice because its physical and simulated branches update independently. Table 2 counts the study once, under physical feedback.*

</details>

## Taxonomy and Statistics

The survey distinguishes the current research state S<sub>t</sub> from reusable capabilities A<sub>t</sub> and the update operator U<sub>t</sub>. A search can change the current set of candidates without changing the agent. Revising the rule that selects future capability updates changes the operator itself.

**Update targets.** Each study has one primary feedback environment. A single update can affect several components, and **20 studies (22.2%)** report changes to two or more.

| Feedback environment | Studies | Share |
| --- | :---: | :---: |
| Computational | 63 | 70.0% |
| Physical | 23 | 25.6% |
| Dry–Wet Coupled | 4 | 4.4% |

| Update target | Studies | Share |
| --- | :---: | :---: |
| Core Decision Engines | 37 | 41.1% |
| Research Memory | 27 | 30.0% |
| Scientific Skills | 19 | 21.1% |
| Agent Orchestration | 17 | 18.9% |
| Scientific Tools | 15 | 16.7% |

**Update mechanisms.** The feedback environment determines what the agent can verify and how it represents the evidence. Table 3 groups updates by whether they change model or policy parameters. A method can combine both types at different stages.

| Feedback environment | Non-parametric updates | Parametric updates |
| --- | --- | --- |
| Computational | Asset Consolidation and Repair<br>Budgeted Capability Search | Supervised and Preference Tuning<br>Reinforcement and Test-Time Training |
| Physical | Conditioned Memory Consolidation<br>Laboratory Skill Acquisition | Model Calibration and Retraining<br>Physical Policy Learning |

**Evaluation.** Evidence that an agent reused a change establishes retention. Separate comparisons test whether the change improved performance, produced a verifiable scientific result, and justified its cost and risks.

## Coded Literature Index (90 Studies)

Table 2 includes a study when the evidence meets all four criteria.

- **G1 · Scientific grounding.** The agent contributes to a scientific investigation or develops a capability for a specific method or instrument.
- **G2 · Feedback-driven acquisition or revision.** Scientific feedback guides the agent as it develops, revises, selects, or accepts a capability.
- **G3 · Identifiable change.** The study identifies the capability or update operator that changed.
- **G4 · Retention and subsequent use.** The agent uses the change in a distinct decision, a new task round, or a later experimental operation.

Of the 90 coded studies, **30 (33.3%)** were published or accepted, including one non-archival workshop paper (QMatSuite). Of the **60 preprints (66.7%)**, 54 appeared in 2026.

A ✓ marks a documented update. A dash (–) means the study was not coded for that target. **Orch.** denotes Agent Orchestration. **Core Eng.** denotes Core Decision Engines, including models, research algorithms, and evaluation criteria.

[Download the study index](data/scientific_rsi_90_studies.csv) with full titles, BibTeX keys, publication status, and paper links.

### 1. Computationally Grounded Scientific RSI (63 Studies)

| Study | Venue | Domain | Memory | Skills | Tools | Orch. | Core Eng. |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Agentomics](https://doi.org/10.1093/bioinformatics/btag250) | Bioinform. 2026 | Biomedicine & life sciences | ✓ | – | – | ✓ | – |
| [AgentRxiv](https://arxiv.org/abs/2503.18102) | arXiv 2025 | Multidisciplinary | ✓ | – | – | – | – |
| [AIDE²](https://arxiv.org/abs/2609.26457) | arXiv 2026 | Algorithm & ML research | ✓ | – | – | ✓ | ✓ |
| [AlgoEvo](https://arxiv.org/abs/2609.15820) | arXiv 2026 | Algorithm & ML research | ✓ | ✓ | – | – | – |
| [AutoScientists](https://arxiv.org/abs/2605.28655) | NeurIPS 2026 | Biomedicine & life sciences | – | – | – | ✓ | – |
| [BioMedAgent](https://doi.org/10.1038/s41551-026-01634-6) | Nat. BME 2026 | Biomedicine & life sciences | ✓ | – | – | – | – |
| [CGMega Algorithm Evolution](https://doi.org/10.64898/2026.08.16.745117) | bioRxiv 2026 | Biomedicine & life sciences | ✓ | – | – | – | – |
| [Coupled Harness–Model Evolution](https://arxiv.org/abs/2610.17740) | arXiv 2026 | Equation discovery | – | – | ✓ | ✓ | ✓ |
| [CrossMatAgent](https://doi.org/10.1002/aidi.202500063) | Adv. Intell. Discov. 2026 | Materials science | – | – | – | – | ✓ |
| [DiscoveryAgent](https://arxiv.org/abs/2611.21950) | arXiv 2026 | Physics & astronomy | ✓ | – | – | – | – |
| [Dream-COP](https://arxiv.org/abs/2610.36618) | arXiv 2026 | Algorithm & ML research | – | – | – | – | ✓ |
| [Dream-RSI](https://arxiv.org/abs/2609.14858) | arXiv 2026 | Algorithm & ML research | – | – | – | – | ✓ |
| [DreamProver](https://arxiv.org/abs/2604.26311) | COLM 2026 | Formal mathematics | ✓ | – | – | – | – |
| [DrSR](https://arxiv.org/abs/2506.04282) | arXiv 2025 | Equation discovery | ✓ | – | – | – | – |
| [DuoDiscover](https://arxiv.org/abs/2610.17184) | arXiv 2026 | Scientific computing | – | – | – | – | ✓ |
| [EarthLink](https://arxiv.org/abs/2507.17311) | arXiv 2025 | Climate science | ✓ | – | ✓ | – | – |
| [El Agente Forjador](https://arxiv.org/abs/2604.14609) | arXiv 2026 | Optics & quantum | – | – | ✓ | – | – |
| [El Agente Gráfico](https://doi.org/10.1039/D6SC06851K) | Chem. Sci. 2026 | Materials science | – | – | – | ✓ | – |
| [EnzymeRSI](https://arxiv.org/abs/2611.06321) | arXiv 2026 | Biomedicine & life sciences | – | – | – | ✓ | ✓ |
| [EvoAbstract / Fermat](https://doi.org/10.52202/085713-1298) | NeurIPS 2025 | Formal mathematics | – | – | – | – | ✓ |
| [EvoScientist](https://arxiv.org/abs/2603.08127) | arXiv 2026 | Algorithm & ML research | ✓ | – | – | – | – |
| [GenoMAS](https://doi.org/10.18653/2026.findings-emnlp.1395) | EMNLP Find. 2026 | Biomedicine & life sciences | ✓ | – | – | – | – |
| [Growing an Agent/Prover Interface](https://arxiv.org/abs/2609.39544) | arXiv 2026 | Formal mathematics | – | – | ✓ | – | – |
| [GSO](https://arxiv.org/abs/2609.39148) | arXiv 2026 | Multidisciplinary | – | ✓ | – | – | – |
| [HarnessSR](https://arxiv.org/abs/2610.16966) | arXiv 2026 | Equation discovery | – | – | – | ✓ | – |
| [Hierarchical Memory for Modeling](https://arxiv.org/abs/2607.07666) | arXiv 2026 | Biomedicine & life sciences | ✓ | – | – | – | – |
| [HypoForge](https://arxiv.org/abs/2608.25770) | arXiv 2026 | Scientific computing | – | ✓ | – | – | – |
| [LEGO-Prover](https://arxiv.org/abs/2310.00656) | ICLR 2024 | Formal mathematics | ✓ | – | – | – | – |
| [MedAgentGym](https://arxiv.org/abs/2506.04405) | ICLR 2026 | Biomedicine & life sciences | – | – | – | – | ✓ |
| [Mimosa](https://arxiv.org/abs/2603.28986) | arXiv 2026 | Multidisciplinary | – | – | – | ✓ | – |
| [MolClaw](https://arxiv.org/abs/2604.21937) | arXiv 2026 | Chemistry & molecular design | – | – | ✓ | – | – |
| [MoLRSI](https://arxiv.org/abs/2610.39714) | arXiv 2026 | Chemistry & molecular design | ✓ | – | – | – | – |
| [Online Surrogate Repair](https://arxiv.org/abs/2609.07655) | arXiv 2026 | Scientific computing | – | – | – | – | ✓ |
| [OPERA](https://arxiv.org/abs/2608.05990) | arXiv 2026 | Optics & quantum | – | – | ✓ | – | – |
| [Organon](https://arxiv.org/abs/2610.33046) | arXiv 2026 | Algorithm & ML research | – | – | ✓ | ✓ | ✓ |
| [OriGene](https://doi.org/10.1101/2025.06.03.657658) | bioRxiv 2025 | Biomedicine & life sciences | – | ✓ | – | – | – |
| [PDE-Controller](https://arxiv.org/abs/2502.00963) | ICML 2025 | Scientific computing | – | – | – | – | ✓ |
| [PegasusAI Studio](https://arxiv.org/abs/2611.13309) | arXiv 2026 | Physics & astronomy | – | – | ✓ | – | – |
| [Physics-Constrained Accelerator RL](https://doi.org/10.1088/2632-2153/ae2fa8) | MLST 2026 | Physics & astronomy | – | – | – | – | ✓ |
| [Pipette (VLA training)](https://arxiv.org/abs/2606.12936) | arXiv 2026 | Lab automation & robotics | – | – | – | – | ✓ |
| [PRAXIS](https://arxiv.org/abs/2605.23169) | arXiv 2026 | Biomedicine & life sciences | ✓ | ✓ | – | – | – |
| [ProofEvolve](https://arxiv.org/abs/2608.26334) | AAAI 2027 | Formal mathematics | ✓ | – | ✓ | – | – |
| [QMatSuite](https://arxiv.org/abs/2603.13191) | AI4Physics WS 2026 | Materials science | ✓ | – | – | – | – |
| [Radio Interferometry RL](https://doi.org/10.3847/1538-3881/ad88f6) | Astron. J. 2025 | Physics & astronomy | – | – | – | – | ✓ |
| [Reap (Reaper-1)](https://arxiv.org/abs/2611.02678) | arXiv 2026 | Formal mathematics | – | – | – | – | ✓ |
| [REVERE](https://arxiv.org/abs/2603.20667) | COLM 2026 | Algorithm & ML research | ✓ | – | – | ✓ | – |
| [RSI-Compass](https://arxiv.org/abs/2612.18769) | arXiv 2026 | Algorithm & ML research | – | ✓ | – | ✓ | – |
| [RSI-Opt](https://arxiv.org/abs/2610.32026) | arXiv 2026 | Algorithm & ML research | – | – | – | – | ✓ |
| [SAGA](https://arxiv.org/abs/2512.21782) | Nat. Mach. Intell. 2026 | Materials science | – | – | – | – | ✓ |
| [SciAgentGym (SciForge / SciAgent)](https://arxiv.org/abs/2602.12984) | ICML 2026 | Scientific computing | – | – | – | – | ✓ |
| [SciDesignBench (RLSF)](https://arxiv.org/abs/2603.12724) | arXiv 2026 | Scientific computing | – | – | – | – | ✓ |
| [ScienceBuddy](https://arxiv.org/abs/2609.17523) | arXiv 2026 | Scientific computing | – | ✓ | – | ✓ | ✓ |
| [ScienceClaw](https://arxiv.org/abs/2610.08691) | arXiv 2026 | Multidisciplinary | – | ✓ | ✓ | – | – |
| [ScienceCUA](https://arxiv.org/abs/2611.03238) | arXiv 2026 | Scientific computing | – | ✓ | – | – | – |
| [SciMARS](https://arxiv.org/abs/2611.12552) | arXiv 2026 | Scientific computing | – | – | – | ✓ | – |
| [SciToolAgent-Evo](https://arxiv.org/abs/2607.28692) | arXiv 2026 | Scientific computing | ✓ | – | ✓ | – | – |
| [Self-Learning XRD Agent](https://arxiv.org/abs/2610.07862) | arXiv 2026 | Materials science | – | ✓ | – | – | – |
| [Self-Modifying Lean Proof Agents](https://arxiv.org/abs/2607.17352) | arXiv 2026 | Formal mathematics | – | – | ✓ | ✓ | – |
| [SpikeRSI](https://arxiv.org/abs/2612.05516) | arXiv 2026 | Algorithm & ML research | – | – | – | ✓ | ✓ |
| [STELLA](https://arxiv.org/abs/2507.02004) | arXiv 2025 | Biomedicine & life sciences | – | ✓ | ✓ | – | – |
| [STP](https://arxiv.org/abs/2502.00212) | ICML 2025 | Formal mathematics | – | – | – | – | ✓ |
| [TTME](https://arxiv.org/abs/2610.32046) | arXiv 2026 | Algorithm & ML research | ✓ | – | – | – | – |
| [TTT-Discover](https://arxiv.org/abs/2601.16175) | ICML 2026 | Algorithm & ML research | – | – | – | – | ✓ |

### 2. Physically Grounded Scientific RSI (23 Studies)

| Study | Venue | Domain | Memory | Skills | Tools | Orch. | Core Eng. |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [A-Lab](https://doi.org/10.1038/s41586-023-06734-w) | Nature 2023 | Materials science | ✓ | – | – | – | – |
| [A-Lab GPSS](https://arxiv.org/abs/2604.11957) | arXiv 2026 | Materials science | – | – | – | – | ✓ |
| [AlphaFlow (physical case)](https://doi.org/10.1038/s41467-023-37139-y) | Nat. Commun. 2023 | Chemistry & molecular design | – | – | – | – | ✓ |
| [ART of PIV](https://arxiv.org/abs/2610.41304) | arXiv 2026 | Physics & astronomy | – | – | – | – | ✓ |
| [Beyond Scalar Objectives](https://doi.org/10.1021/acsnano.6c09449) | ACS Nano 2026 | Materials science | – | – | – | – | ✓ |
| [BioAgent](https://arxiv.org/abs/2610.41383) | arXiv 2026 | Lab automation & robotics | – | ✓ | – | – | – |
| [ChemBot](https://doi.org/10.1109/IROS61738.2026.11776438) | IROS 2026 | Lab automation & robotics | – | – | – | – | ✓ |
| [EndoRSI](https://arxiv.org/abs/2610.13376) | arXiv 2026 | Endoscopic robotics | – | – | – | – | ✓ |
| [Experimental Strategy Transfer](https://arxiv.org/abs/2610.21047) | arXiv 2026 | Optics & quantum | – | ✓ | – | – | – |
| [Goal-Driven Optical Testbed](https://arxiv.org/abs/2611.04481) | arXiv 2026 | Optics & quantum | – | – | – | – | ✓ |
| [GPT-4 Reticular Chemist](https://doi.org/10.1002/anie.202311983) | Angew. Chem. 2023 | Chemistry & molecular design | ✓ | – | – | – | – |
| [HERA](https://arxiv.org/abs/2610.39074) | arXiv 2026 | Optics & quantum | – | ✓ | – | – | – |
| [Human–AI Collaborative PLD/Raman](https://arxiv.org/abs/2511.11558) | arXiv 2025 | Materials science | – | – | – | – | ✓ |
| [La Agente Óptima](https://arxiv.org/abs/2609.04564) | arXiv 2026 | Lab automation & robotics | – | – | – | ✓ | – |
| [LabApprentice](https://arxiv.org/abs/2611.40568) | arXiv 2026 | Lab automation & robotics | ✓ | ✓ | ✓ | – | – |
| [LabEvolver](https://arxiv.org/abs/2607.27690) | arXiv 2026 | Lab automation & robotics | ✓ | – | – | – | – |
| [Learn on the Job](https://doi.org/10.1038/s41524-026-02005-0) | npj Comput. Mater. 2026 | Materials science | ✓ | ✓ | – | – | – |
| [Multi-instrument Autonomous Discovery (MAD)](https://arxiv.org/abs/2605.18033) | arXiv 2026 | Materials science | – | – | – | – | ✓ |
| [Multimodal Proteomics Lab Agents](https://doi.org/10.1038/s44320-025-00179-1) | Mol. Syst. Biol. 2026 | Biomedicine & life sciences | ✓ | – | – | – | – |
| [Polybot (adaptive decision interface)](https://doi.org/10.1038/s44286-025-00318-3) | Nat. Chem. Eng. 2025 | Materials science | – | – | – | – | ✓ |
| [Robotic Nanocrystal Platform](https://doi.org/10.1038/s44160-023-00250-5) | Nat. Synth. 2023 | Materials science | – | – | – | – | ✓ |
| [SEA-Lab](https://doi.org/10.64898/2026.11.12.766090) | bioRxiv 2026 | Lab automation & robotics | – | ✓ | – | – | – |
| [WetRobo](https://arxiv.org/abs/2609.18435) | arXiv 2026 | Lab automation & robotics | – | ✓ | ✓ | – | – |

### 3. Dry–Wet Coupled Scientific RSI (4 Tier-4 Studies)

| Study | Venue | Domain | Memory | Skills | Tools | Orch. | Core Eng. |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Aptamer Lab-in-the-Loop](https://arxiv.org/abs/2610.24806) | arXiv 2026 | Chemistry & molecular design | – | – | – | ✓ | – |
| [FLIP](https://doi.org/10.1109/icra57385.2026.11696021) | ICRA 2026 | Lab automation & robotics | – | – | – | – | ✓ |
| [Self-Building Labs](https://arxiv.org/abs/2610.23826) | arXiv 2026 | Lab automation & robotics | – | ✓ | – | – | – |
| [TwinBridge](https://arxiv.org/abs/2611.06442) | arXiv 2026 | Lab automation & robotics | – | – | – | – | ✓ |

## Dry–Wet Coupling Spectrum

Table 5 distinguishes evidence exchange within a task from a retained update that depends on both environments. Four studies meet the Tier 4 criteria through two coupling modes.

- **Joint Updating** uses computational and physical evidence together to select, revise, or accept the same component.
- **Dependency Propagation** occurs when an update in one environment depends on a component revised in the other.

TwinBridge illustrates both modes in successive stages. The two rows count as one study. Isolating the benefit of coupling requires a comparison with the relevant source or interface removed.

### Tier 1: Dry–wet state exchange (S<sub>t</sub> only)

| Tier and mode | Study | Target and feedback sources | Evidence and scope |
| --- | --- | --- | --- |
| State exchange | [AMASE](https://doi.org/10.1126/sciadv.adu7426), [FINALES](https://doi.org/10.1016/j.matt.2023.07.016) | AMASE refines estimates from measurements. FINALES routes requests and results across facilities. | The investigation advances through changes to S<sub>t</sub>. The record shows no retained change to A<sub>t</sub>. |

### Tier 2: Single-side or parallel RSI

| Tier and mode | Study | Target and feedback sources | Evidence and scope |
| --- | --- | --- | --- |
| Computational RSI with wet validation | [EnzymeRSI](https://arxiv.org/abs/2611.06321) | Computational evaluations guide revisions to orchestration and algorithms. | Wet assays confirmed hits in 10 of 32 luciferase variants. The results validated outputs without guiding the update. |
| Physical or parallel updates | [A-Lab](https://doi.org/10.1038/s41586-023-06734-w), [AlphaFlow](https://doi.org/10.1038/s41467-023-37139-y) | A-Lab retains synthesis experience after computational screening. AlphaFlow trains separate predictors on physical and simulated outcomes. | Physical feedback guides route selection in A-Lab. AlphaFlow updates its branches independently. |

### Tier 3: Incomplete cross-environment trace

| Tier and mode | Study | Target and feedback sources | Evidence and scope |
| --- | --- | --- | --- |
| Incomplete update records | [X-Ray Calc 3](https://arxiv.org/abs/2609.28926), [BioAgent-World](https://arxiv.org/abs/2611.38930) | X-Ray Calc 3 fits real and synthetic curves. BioAgent-World tests policies trained on synthetic demonstrations in physical trials. | X-Ray Calc 3 does not link agent proposals to adopted edits. BioAgent-World does not trace twin revisions to policy training. |
| Physical feedback to twin | [TWINE](https://arxiv.org/abs/2612.11456) | Physical residuals guide revisions to a predictive digital twin. | Held-out accuracy rose for 7/7 revisions in the open regime and fell for 6/7 in the closed regime. No joint update or propagation into downstream computational learning is documented. |

### Tier 4: Documented dry–wet coupled RSI

| Tier and mode | Study | Target and feedback sources | Evidence and scope |
| --- | --- | --- | --- |
| Joint Updating | [Self-Building Labs](https://arxiv.org/abs/2610.23826) | Twin geometry checks and physical measurements of contact and force guide revisions to a loading skill. | The skill ran on physical HPLC hardware. The contribution of each source remains to be measured. |
| Joint Updating | [Aptamer Lab-in-the-Loop](https://arxiv.org/abs/2610.24806) | Round 2 wet assays and computational structural analysis guide changes to the tool-use and screening workflow. | The agent reused the workflow for Round 3 design and synthesis orders. A controlled ablation is needed to attribute changes in yield. |
| Dependency Propagation | [FLIP](https://doi.org/10.1109/icra57385.2026.11696021) | A simulator calibrated against physical powder measurements generates trajectories for training the weighing policy. | Transfer runs in one direction before deployment. The policy remains frozen across five powders. |
| Joint Updating (stage 1) | [TwinBridge](https://arxiv.org/abs/2611.06442) | Simulated geometric targets and annotated real frames train a visual predictor of events and progress. | The frozen predictor supplies dense rewards for online policy learning. |
| Dependency Propagation (stage 2) | [TwinBridge](https://arxiv.org/abs/2611.06442) | After initialization in simulation, the policy and critics learn from physical trials, rewards from the frozen visual predictor, and human corrections. | Success reached 98% with simulation initialization and 92% without it (five tasks, last ten episodes). Policy updates leave the predictor fixed. |

## Benchmarks and Evaluation Suites

Table 6 compares **22 benchmarks and evaluation studies** by the claims their protocols test. A ✓ indicates a reported evaluation property, and a dash (–) means the protocol does not document it. A check alone establishes neither a gain nor its cause.

- **Task** records scientific task execution. **Version** compares capability versions.
- **Retention** retests prior capabilities. **Transfer** tests independent tasks, sources, or conditions.
- **Sci. value** covers validity, originality, or utility. **Meta** tests the update rule or the agent that revises capabilities.
- **P** marks physical evaluation. **C** marks evidence about a coupled update.

[Download the benchmark comparison](data/scientific_rsi_benchmarks.csv) with full titles and protocol descriptions.

### Task Performance and Execution

| Study | Task | Version | Retention | Transfer | Sci. value | Meta | P/C | Protocol |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [DiscoveryBench](https://arxiv.org/abs/2407.01725) | ✓ | – | – | – | – | – | – | Reference discovery outcomes |
| [ScienceAgentBench](https://arxiv.org/abs/2410.05080) | ✓ | – | – | – | – | – | – | Executable analysis checks |
| [CORE-Bench](https://arxiv.org/abs/2409.11363) | ✓ | – | – | – | – | – | – | Reproduction against references |
| [LabOSBench](https://arxiv.org/abs/2606.16802) | ✓ | – | – | – | – | – | – | Simulated instrument operation |
| [FIRE-Bench](https://arxiv.org/abs/2602.02905) | ✓ | – | – | – | – | – | – | Experimental reasoning tasks |
| [MLE-bench](https://arxiv.org/abs/2410.07095) | ✓ | – | – | – | – | – | – | Executable ML competitions |

### Capability Evolution and Meta-Improvement

| Study | Task | Version | Retention | Transfer | Sci. value | Meta | P/C | Protocol |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [ScienceClaw-Eval](https://arxiv.org/abs/2610.08691) | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | Frozen snapshots and replay |
| [RecurSciBench](https://arxiv.org/abs/2611.32508) | ✓ | ✓ | – | ✓ | – | – | – | Independent modeling tasks |
| [RSI-Compass](https://arxiv.org/abs/2612.18769) | ✓ | ✓ | – | ✓ | – | – | – | Base-to-Near orchestration/skill transfer (meta proposed) |
| [RSI4S-Bench](https://arxiv.org/abs/2612.10785) | ✓ | ✓ | – | ✓ | – | ✓ | – | Fixed vs. editable improver |
| [AIDE²](https://arxiv.org/abs/2609.26457) | ✓ | ✓ | – | – | – | ✓ | – | Matched outer-loop test |
| [SelfImprove-Bench](https://arxiv.org/abs/2611.02797) | – | ✓ | ✓ | ✓ | – | ✓ | – | Game replay, transfer, and improver control |

### Scientific Value and Research Outputs

| Study | Task | Version | Retention | Transfer | Sci. value | Meta | P/C | Protocol |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [BLADE](https://arxiv.org/abs/2408.09667) | ✓ | – | – | – | ✓ | – | – | Expert and execution checks |
| [FantasticML](https://arxiv.org/abs/2612.03329) | ✓ | – | – | – | ✓ | – | – | Reconstructed human references |
| [AgentIdeaBench](https://arxiv.org/abs/2609.07611) | – | – | – | – | ✓ | – | – | Prior-art and idea assessment |
| [Ideation–Execution Gap](https://arxiv.org/abs/2506.20803) | ✓ | – | – | – | ✓ | – | – | Before/after execution review |
| [DFM-Bench](https://arxiv.org/abs/2610.23839) | ✓ | ✓ | – | – | ✓ | – | – | Expert review and versioned scores |

### Physical and Coupled Evaluation

| Study | Task | Version | Retention | Transfer | Sci. value | Meta | P/C | Protocol |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [LabEvolver](https://arxiv.org/abs/2607.27690) | ✓ | ✓ | – | – | – | – | P | Physical intervention counts |
| [Self-Building Labs](https://arxiv.org/abs/2610.23826) | ✓ | – | – | – | – | – | P/C | Physical use of revised skill |
| [FLIP](https://doi.org/10.1109/icra57385.2026.11696021) | ✓ | – | – | ✓ | – | – | P/C | Calibrated simulator; real tests |
| [TwinBridge](https://arxiv.org/abs/2611.06442) | ✓ | ✓ | – | – | – | – | P/C | Sim-init vs. scratch online RL (5 tasks) |
| [Robotic Chemistry Stress Test](https://arxiv.org/abs/2607.23045) | ✓ | – | – | – | – | – | P | Physical workflow stress test |

DFM-Bench pairs anonymized expert review with hypothesis scores across rounds. For RSI-Compass, the second-order test is a proposal, so the Meta column remains unmarked.

## Citation (BibTeX)

```bibtex
@article{qiao2027scientificrsi,
  title  = {{Scientific RSI: A Survey of Recursive Self-Improvement in AI-Driven Scientific Research}},
  author = {Qiao, Zican and Ruan, Jiafa and Xue, Fanglei and Wu, Zhiliang and Quan, Ruijie and Yang, Yi},
  year   = {2027},
  note   = {Manuscript, preprint DOI pending}
}
```

## Contributing & License

We welcome corrections and new studies through GitHub issues or pull requests.

- **New studies.** A submission needs a DOI or arXiv link, venue and year, feedback environment, update targets, and a short account of the evidence for G1–G4.
- **Corrections.** The study name, affected field, and relevant passage from the paper help us verify the change.

The [MIT License](LICENSE) covers this repository. The linked papers retain their respective copyrights.
