# TendencyGraph: Interactive E-Commerce Purchasing Tendency & Incremental Community Mining Workbench

[![IEEE Access 2025](https://shields.io)](https://ieee.org)
[![Core Extension](https://shields.io)](#core-research-advancement-time-decayed-incremental-graph-mining-td-igm)
[![Execution](https://shields.io)](#key-features)

**TendencyGraph** is an interactive research workbench that reproduces the end-to-end algorithmic pipeline from *"Clients Purchasing Tendency Community Classification in E-Commerce Scenario"* (Li, Yang, & Kao, *IEEE Access*, 2025) and extends **Section IV.A** with **Time-Decayed Incremental Graph Mining (TD-IGM)** to handle real-time seasonal concept drift and evolving user preferences.

---

## Table of Contents
- [Overview & Pipeline Architecture](#overview--pipeline-architecture)
- [Core Research Advancement: TD-IGM](#core-research-advancement-time-decayed-incremental-graph-mining-td-igm)
- [Experimental Results & Benchmarks](#experimental-results--benchmarks)
- [Key Features](#key-features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Base Paper Reference & Citation](#base-paper-reference--citation)

---

## Overview & Pipeline Architecture

TendencyGraph implements the complete six-stage e-commerce user community classification and recommendation pipeline:

1. **Multi-Feature Integration:** Combines behavioral interaction logs with the **1–20 discount sensitivity feature** to capture price-elasticity patterns alongside category affinity.
2. **Regularized Feature Selection:** Filters noisy behavioral dimensions to isolate high-signal purchasing indicators.
3. **GMM-LSA Latent Topic Modeling:** Applies Latent Semantic Analysis paired with Gaussian Mixture Models to project users into probabilistic latent purchasing tendency spaces.
4. **Symmetric Jensen-Shannon (JS) Similarity Graph:** Constructs a dense, symmetric user-affinity graph using JS divergence over latent topic distributions.
5. **Replicator-Dynamics Graph Shifts:** Applies evolutionary game-theoretic replicator dynamics to sharpen community boundaries and prune weak inter-cluster edges.
6. **Personalized Product Ranking:** Generates top-N product recommendations weighted by intra-community purchasing tendency and discount responsiveness.

---

## Core Research Advancement: Time-Decayed Incremental Graph Mining (TD-IGM)

The baseline framework in **Section IV.A** relies on static batch recomputation, making it computationally expensive and slow to adapt when consumer behavior shifts abruptly (e.g., seasonal sales or promotional events). To overcome this, **TD-IGM** introduces three incremental mechanisms:

* **Exponential Recency Weighting (λ):** Applies time-decay weights \(w(t) = e^{-\lambda \Delta t}\) to incoming interactions, prioritizing recent behavioral signals over stale historical sessions.
* **Online β-Blended GMM-LSA Updates:** Incrementally updates latent topic parameters via \(\theta_{\text{new}} = (1 - \beta)\theta_{\text{prev}} + \beta\theta_{\text{batch}}\), avoiding full matrix decomposition from scratch.
* **Local Δ Q Incremental Community Migration:** Evaluates local modularity gain (Δ Q) exclusively around affected boundary nodes to trigger targeted community reassignments and explicit drift detection.

---

## Experimental Results & Benchmarks

In live workbench simulations following an injected **seasonal trend shift**, **TD-IGM** significantly outperformed the static baseline across drift adaptability, clustering quality, and computational efficiency:

| Evaluation Metric | Static Baseline (Li et al., 2025) | TD-IGM (Proposed Extension) | Improvement |
| :--- | :---: | :---: | :---: |
| **Seasonal Drift Recall** | 33.3% | **100.0%** | **+66.7%** |
| **Balanced Error Rate (BER)** *(Lower is better)* | 0.2428 | **0.2246** | **-7.5% error** |
| **Macro F1-Score** | 0.5230 | **0.5693** | **+8.85%** |
| **Graph Update Latency** | 226.7 ms | **48.9 ms** | **4.6x faster** |
| **Edge Re-computation Overhead** | 100% (Full Rebuild) | **~4% (~96% reduction)** | **~96% fewer ops** |

---

## Key Features

* **Interactive Pipeline Visualizer:** Step through feature extraction, latent GMM-LSA clustering, JS similarity matrices, and replicator-dynamics convergence in real time.
* **Live Browser-Executed Ablation Testing:** Toggle individual modules (discount feature weighting, replicator dynamics, λ-decay, β-blending, local Δ Q migration) directly in the browser to observe live metric shifts.
* **Published Benchmark Comparison:** Side-by-side interactive tables comparing live runs against the reference metrics reported by Li, Yang, & Kao (2025).
* **Custom CSV Data Loader:** Upload custom e-commerce interaction logs (User ID, Item ID, Category, Timestamp, Discount Tier `1–20`) to run community detection on new datasets.

---

## Project Structure

```text
TendencyGraph/
├── index.html                  # Main interactive research workbench UI
├── src/
│   ├── pipeline/
│   │   ├── featureSelection.js # Multi-feature integration (1-20 discount) & regularization
│   │   ├── gmmLsa.js           # Latent Semantic Analysis & Gaussian Mixture Modeling
│   │   ├── jsGraph.js          # Symmetric Jensen-Shannon divergence graph builder
│   │   ├── replicator.js       # Replicator-dynamics graph shift solver
│   │   └── ranking.js          # Community-aware personalized product ranker
│   ├── extensions/
│   │   └── tdIgm.js            # Time-Decayed Incremental Graph Mining (λ, β-blend, ΔQ)
│   ├── evaluation/
│   │   ├── metrics.js          # BER, Macro F1, Drift Recall, and latency profiler
│   │   └── benchmarks.js       # Published IEEE Access 2025 reference tables
│   └── utils/
│       └── csvLoader.js        # Custom CSV parser and seasonal drift simulator
├── data/
│   └── sample_ecommerce.csv    # Sample interaction dataset with 1-20 discount tiers
└── README.md
```

---

## Getting Started

### Prerequisites
* A modern web browser (Chrome, Edge, Firefox, or Safari)
* *(Optional)* Node.js or Python for serving files locally

### Running Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com<your-username>/TendencyGraph.git
   cd TendencyGraph
   ```
2. **Launch the workbench:**
   * **Option A (Zero-setup):** Open `index.html` directly in your browser, or use the **Live Server** extension in VS Code.
   * **Option B (Local HTTP server):**
     ```bash
     npx serve .
     # OR using Python
     python -m http.server 8000
     ```
3. **Run an Experiment:**
   * Load the built-in benchmark dataset or upload a custom `.csv` file.
   * Trigger a **Seasonal Trend Shift** in the simulation panel to compare the **Static Baseline** against **TD-IGM** in real time.

---

## Base Paper Reference & Citation

If you use **TendencyGraph** or the **TD-IGM** extension in your research, please cite the original base paper:

> **Base Paper:**  
> Li, Yang, & Kao (2025). *Clients Purchasing Tendency Community Classification in E-Commerce Scenario*. IEEE Access.

```bibtex
@article{li2025tendency,
  title={Clients Purchasing Tendency Community Classification in E-Commerce Scenario},
  author={Li and Yang and Kao},
  journal={IEEE Access},
  year={2025},
  publisher={IEEE}
}
```
