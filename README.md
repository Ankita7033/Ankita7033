<div align="center">

# Hi, I'm Ankita Maji 👋

### AI/ML Engineer · Systems Researcher · Builder

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1000&color=58A6FF&center=true&vCenter=true&width=700&lines=Building+ML+systems+where+correctness+is+non-negotiable;From+Linux+kernel+interfaces+to+clinical+EHR+pipelines;Hardware-profiled+schedulers+%7C+Causal+ML+%7C+Continual+learning;Currently%3A+1+paper+published+%2B+1+accepted+%2B+3+under+review+%2B+patents" alt="Typing SVG" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ankitamaji2010)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@ankitamaji7033)
[![Dev.to](https://img.shields.io/badge/dev.to-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/ankita_maji_edf930db9b4b5)
[![Hashnode](https://img.shields.io/badge/Hashnode-2962FF?style=for-the-badge&logo=hashnode&logoColor=white)](https://hashnode.com/@ankitamaji)
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/user/ankitamaji_ml/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=firefox&logoColor=white)](https://portfolio-rho-drab-64.vercel.app/)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0003-0303-6375)
[![Email](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ankitamaji7033@gmail.com)

</div>

<br>

<div align="center">

|  🔬 5 Papers: 1 Published · 1 Accepted · 3 Under Review  |  📜 2 Patents: 1 Accepted for Drafting · 1 Under Review  |  ⚡ 75% Tail-Latency Cut (MOSAIC)  |  🛠️ 7 End-to-End ML Systems Shipped  |
|:---:|:---:|:---:|:---:|

</div>

---

## 📋 Quick Facts

| | |
|---|---|
| 🎯 **Focus** | Systems-aware ML infrastructure, causal & continual ML, edge AI, and clinical/high-stakes ML |
| 🎓 **Education** | B.Tech CSE (AI/ML), Lovely Professional University |
| 💼 **Status** | 🟢 Open to ML/AI Engineering & Systems internships, full-time roles |
| 🔬 **Research** | MOSAIC published (Scopus-indexed) · CADENCE accepted · 3 papers under review · 2 patents in progress |

---

## 🌱 Currently

- 🔬 **CADENCE** paper accepted. Continuing to build out the causal drift attribution system for production ML retraining
- 🧭 Research on **continual learning** (directional plasticity) and **multimodal learning** (modality collapse), both now under review
- 🧪 Exploring a research direction on **distributed AI agents for biological discovery at scale**
- ⚙️ Building an automated **Codeforces → GitHub sync pipeline** (GitHub Actions + scraping-based submission capture)
- 📚 Sharpening DSA fundamentals (Graphs, DP, Greedy, Trees, Binary Search) for technical interviews
- ✍️ Writing technical blogs (Medium, dev.to, Hashnode) on systems and ML architecture

---

## About

Most ML engineers go deep on systems *or* deep on models. I do both, and I ship.

In the last year I went from building applied ML pipelines to writing a hardware-profiled Linux userspace scheduler, a GNN-based clinical subtyping framework on MIMIC-IV, a causal drift attribution system, and a production real-time disaster alerting system. Every project here has real metrics, real hardware, or real users, not just notebooks.

> **Actively transitioning from applied ML → ML systems research**, with a focus on efficient inference at the edge, continual learning, and high-stakes AI domains.

---

## 🔬 Research

| Paper | Novel Contribution | Venue | Status |
|---|---|---|---|
| **MOSAIC** | First hardware-counter-profiled userspace scheduler evaluated on disaster-scenario edge workloads; online zero-shot workload classifier via nearest-centroid with EW updates | ICCNCom | ✅ Published · Scopus-indexed |
| **CADENCE** | Causal drift attribution (CDAG + GNN) with a cost-constrained (CMDP) retraining policy for continually deployed ML systems; preregistered evaluation on a synthetic benchmark, Split-MNIST and Elec2 | ICDT 2026 | ✅ Accepted |
| **Modality Collapse** | Disentangles training-time feature-scale effects on modality contribution in multimodal learning (synthetic data, CREMA-D, UTD-MHAD) | ICRCIN 2027 | 🔄 Under Review |
| **Directional Plasticity** | Weight-norm growth vs. update geometry in loss of plasticity, studied under matched step size (permuted/rotated MNIST) | Under review | 🔄 Under Review |
| **T2D Subtyping** | Progression-aware GNN subtyping of Type 2 Diabetes using DTW-attention alignment on longitudinal EHR; validated via Kaplan–Meier survival analysis | Springer Nature | 🔄 Under Review |

[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--0303--6375-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0003-0303-6375)

---

## 📜 Patents

| Patent | Core Contribution | Filing Stage |
|---|---|---|
| **CAAG**: Cause-Attributed Adaptation Gating for On-Device ML | Gates on-device model self-updates behind a label-free cause-attribution layer: before a deployed model adapts to a distribution shift, it fuses cross-channel coherence, temporal signature, and plausibility-prior evidence to work out whether the shift is a genuine change in the world or just a faulty sensor, then routes to guarded bounded adaptation, channel masking/recalibration, or a wait-and-track mode | ✅ Accepted for drafting |
| **PBPEC**: Wearable Bioimpedance System for Non-Invasive Circadian Phase Estimation | Infers a person's internal circadian phase continuously from multi-frequency skin bioimpedance, extracting four Cole-Cole electrical parameters and running them through a biologically-constrained Bayesian state-space estimator (period locked to 20–28h, priors from clock-gene ion-channel data); an optional closed-loop module delivers confidence-gated microcurrent stimulation to nudge phase alignment | 🔄 Provisional, under review |

<details>
<summary><b>📂 Patent details</b> (click to expand)</summary>

<br>

### 🔷 CAAG: Cause-Attributed Adaptation Gating in On-Device Machine Learning

*Stops an edge/wearable model from silently corrupting itself when a "distribution shift" is actually just a loose electrode.*

- Sits between drift detection and the model-update step: a **Change Trigger** flags a distributional shift, but the **Cause-Attributed Adaptation Gate (CAAG)** must first diagnose *why* before any update runs
- Fuses three label-free evidence channels (**Cross-Channel Coherence Signature**, **Temporal Signature**, **Plausibility Prior Manifold**) into a posterior cause estimate with a confidence score
- Cause-conditioned routing: sensor fault → suppress adaptation + mask/recalibrate the channel; genuine drift (high confidence) → **Guarded Bounded Adaptation** with a rollback-protected trust budget; ambiguous → defer and track relative change
- Emits machine-readable health telemetry (attributed cause, confidence, per-channel reliability) for fleet monitoring or clinical alerting
- Invention disclosure filed at LPU and **accepted for drafting**; four claim-independent inventive pillars identified for potential patent-family splitting

### 🔷 PBPEC: Wearable Multi-Frequency Bioimpedance Circadian Phase System

*Reads your body clock off your skin's electrical properties instead of drawing blood every hour.*

- Multi-frequency (1/10/50 kHz) bioimpedance sensing at 2–3 skin sites, fitting a Cole-Cole model to extract four time-varying parameters (Cm, Ri, Re, α) every ~20 minutes
- **BCPE** algorithm: a circadian-period-constrained (20–28h) Bayesian state-space estimator with biologically-derived amplitude priors and a heavy-tailed likelihood for artifact robustness
- **MPCV** validator uses the Re parameter as an internal "negative control" to reject environmentally-contaminated readings, a reversal of how conventional bioimpedance devices are designed
- Optional **PREM** module: closed-loop, confidence-gated biphasic microcurrent stimulation for circadian phase realignment, gated only when posterior uncertainty is low enough
- Currently at the feasibility/computational-simulation stage (no physical prototype yet); a four-phase in-vitro → in-vivo validation program is planned before a complete specification is filed

</details>

---

## 🚀 Featured Projects

### 🔷 MOSAIC: Linux Userspace Scheduler for Disaster-Response Edge Nodes

*First hardware-profiled userspace scheduler designed for disaster-response edge nodes, benchmarked on real hardware, not simulation.*

`Python` `C` `Linux cgroups v2` `Intel RAPL` `perf_event_open` `SQLite` `Docker` `Kubernetes`
&nbsp;![Paper Status](https://img.shields.io/badge/Paper-Published%20%C2%B7%20Scopus--indexed-brightgreen?style=flat-square)

- **75% reduction in P99 tail latency** (12,738ms → 3,178ms) via a hardware-counter-profiled **6×6 interference matrix** used as an admission control primitive, measured with `perf_event_open()` on real hardware
- **Zero task starvation** (vs. 6.3% baseline) and **86% energy efficiency gain** (631 → 1,171 tasks/Wh) via Intel RAPL feedback wired into cgroups v2 DVFS throttling
- Authored an **online ML workload classifier** (nearest-centroid + EW centroid updates) achieving **perfect classification accuracy** across 6 disaster-domain workload classes, with zero training data required
- Reproducible benchmark harness: 5 schedulers × 7 metrics × 5 arrival patterns, 63 unit tests, SSE-driven live telemetry dashboard, Docker/Kubernetes DaemonSet deployment
- First-author paper, **published and indexed in Scopus** · *Sep 2025 – Feb 2026*

**[📦 Repo](https://github.com/Ankita7033/MOSAIC)**

---

### 🔷 CADENCE: Causal Drift Attribution for Production ML Retraining

*Doesn't just detect that a model drifted. Works out why, then decides whether retraining is worth the cost.*

`Python` `PyTorch` `Causal Graphs (CDAG)` `GNN` `CMDP`
&nbsp;![Paper Status](https://img.shields.io/badge/Paper-Accepted%20%40%20ICDT%202026-brightgreen?style=flat-square)

- Causal drift attribution (CDAG + GNN) paired with a cost-constrained retraining policy (CMDP) for continually deployed ML systems
- Evaluated under a preregistered protocol on a synthetic benchmark, Split-MNIST and Elec2
- Designed the main architecture; second author

**[📦 Repo](https://github.com/CANDENCE-v6/CADENCE)**

---

### 🔷 Modality Collapse: Forward or Gradient?

*Separates what a modality contributes in the forward pass from what it contributes through gradients, when feature scales differ.*

`Python` `PyTorch` `CREMA-D` `UTD-MHAD`
&nbsp;![Paper Status](https://img.shields.io/badge/Paper-Under%20Review-blue?style=flat-square)

- Studies training-time feature-scale effects on modality contribution in multimodal learning, on synthetic data, CREMA-D and UTD-MHAD
- First-author paper

**[📦 Repo](ADD-REPO-LINK)**

---

### 🔷 Directional Plasticity in Continual Learning

*Asks whether loss of plasticity comes from weight-norm growth or from the geometry of the updates, with step size held fixed.*

`Python` `PyTorch` `Permuted MNIST` `Rotated MNIST`
&nbsp;![Paper Status](https://img.shields.io/badge/Paper-Under%20Review-blue?style=flat-square)

- Matched-step-size study separating weight-norm growth from update geometry in loss of plasticity

**[📦 Repo](ADD-REPO-LINK)**

---

### 🔷 Graph-Based Trajectory Modeling for Type 2 Diabetes Subtyping

*Moves T2D subtyping beyond static clustering: models how patients evolve over time, then validates that the subtypes actually predict different survival outcomes.*

`Python` `PyTorch` `Scikit-learn` `Pandas` `NumPy` `UMAP` `Lifelines` `MIMIC-IV`
&nbsp;![Paper](https://img.shields.io/badge/Paper-Under%20Review-blue?style=flat-square)

- Progression-aware subtyping framework on longitudinal MIMIC-IV EHR data, modeling patient trajectories across multiple temporal scales
- **DTW-attention alignment + GNN-based phenotype fusion** outperforms static K-Means with a **silhouette score of 0.41**
- Clinically validated subtypes via **Kaplan–Meier survival analysis**, revealing differential complication risk and treatment response patterns
- *Aug 2025 – Jan 2026*

**[📦 Repo](https://github.com/Ankita7033/T2D_USING_K-MEANS)**

---

### 🔷 DisasterGuard: AI-Powered Real-Time Disaster Alert System

*Monitors 10 Indian cities for disaster risk in real time, from weather ingestion to shelter assignment in under 500ms.*

`Node.js` `React 18` `Supabase` `PostgreSQL` `HuggingFace` `Leaflet.js` `SSE` `Vercel` `Render` `Tailwind CSS`

<!-- PASTE THE REST OF YOUR EXISTING DisasterGuard SECTION (and everything below it) HERE, UNCHANGED -->

---

## Technical Stack

| Area | Tools |
|---|---|
| **Languages** | Python, C, C++, SQL, JavaScript |
| **ML / Research** | PyTorch, Scikit-learn, GNNs, causal inference, continual learning, survival analysis |
| **Systems** | Linux cgroups v2, perf_event_open, Intel RAPL, Docker, Kubernetes |
| **Backend / Data** | FastAPI, Node.js, PostgreSQL, Supabase, SQLite |
| **Frontend** | React, Tailwind CSS, Leaflet.js |

## Problem Solving and DSA

I practice DSA continuously alongside research and project work, across three platforms. Focus areas: Graphs, DP, Greedy, Trees and Binary Search.

| Platform | Use | Profile |
|---|---|---|
| **Codeforces** | Contest practice and rated problem solving | [![Codeforces](https://img.shields.io/badge/Codeforces-AnkitaMaji-1F8ACB?style=flat-square&logo=codeforces&logoColor=white)](https://codeforces.com/profile/AnkitaMaji) |
| **GeeksforGeeks** | Topic-wise DSA practice and interview prep | [![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-YOUR_GFG_USERNAME-2F8D46?style=flat-square&logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/user/YOUR_GFG_USERNAME/) |
| **Codolio** | Unified activity tracker across all platforms | [![Codolio](https://img.shields.io/badge/Codolio-YOUR_CODOLIO_USERNAME-6C47FF?style=flat-square)](https://codolio.com/profile/YOUR_CODOLIO_USERNAME) |

Codeforces submissions sync to this GitHub account automatically through a pipeline I built (GitHub Actions + submission capture), so DSA work also shows up in the contribution graph and streak below.

<!-- Optional: once you have the numbers, add a line such as:
**Solved so far:** XXX on Codeforces · XXX on GFG · XXX total on Codolio -->

[Codeforces → GitHub sync repo](ADD-SYNC-REPO-LINK)

## GitHub Activity

<div align="center">

<img height="170" src="https://streak-stats.demolab.com/?user=Ankita7033&theme=github-dark-blue&hide_border=true" alt="GitHub streak" />
<img height="170" src="https://github-readme-stats.vercel.app/api?username=Ankita7033&show_icons=true&theme=github_dark&hide_border=true&count_private=true" alt="GitHub stats" />

<br>

<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ankita7033&layout=compact&theme=github_dark&hide_border=true" alt="Top languages" />

</div>

## Open Source

Contributing to MLflow, pandas and ONNX, with bug fixes backed by regression tests.

## Up Next

| Project | Area |
|---|---|
| Agentic AI system | Applied AI / agents |
| Berth | DSA |
| VRAM scheduler | GPU memory scheduling for multi-model inference |
| Error-budget analytics engine | DSA / reliability engineering |
| Crash-consistency-tested LSM storage engine | Storage systems |

**Research direction:** how distributed AI agents can enable comprehensive discovery of biological insight at scale.

## Writing

Technical write-ups on ML systems and architecture on [Medium](https://medium.com/@ankitamaji7033), [dev.to](https://dev.to/ankita_maji_edf930db9b4b5) and [Hashnode](https://hashnode.com/@ankitamaji).
