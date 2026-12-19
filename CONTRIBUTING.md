# Contributing to NeuroFlood

Thank you for your interest in contributing to **NeuroFlood**! This document outlines our development workflow, repository layout, and coding standards.

## 1. Mission & Philosophy
NeuroFlood is an open-source research project exploring **physics-constrained Graph Neural Networks (GNNs)** for **2D Shallow-Water flood simulation** on unstructured terrain meshes. We value reproducible ML experiments, clear physical formulations (global and local mass conservation), clean Python code, and lightweight commit histories.

## 2. Branching Strategy & Workflow

Direct pushes to `main` are blocked. All code changes go through Pull Requests (PRs):

1. **Fork or clone the repository:**
   ```bash
   git clone https://github.com/gordonofek/NeuroFlood.git
   cd NeuroFlood
   ```
2. **Create a feature or fix branch:**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/issue-description
   ```
3. **Keep commits clean:** Commit only code, configs, and lightweight documentation—never commit raw datasets, DEM rasters, model checkpoints, or Weights & Biases logs.
4. **Stay synced:** Rebase or merge the latest `main` before opening a PR.

## 3. Repository Structure

```text
NeuroFlood/
├── data/          # Dataset loaders & DEM-to-graph preprocessing scripts (no raw data committed)
├── models/        # PyTorch Geometric (PyG) GNN architectures
├── physics/       # 2D Shallow-Water Equations & mass-conservation loss modules
├── experiments/   # Training/evaluation configs & ablation scripts (logged to W&B)
└── tests/         # Unit tests for graph construction, conservation checks, and rollouts
```

## 4. Coding & Experiment Standards
* **Python 3.10+ / PyTorch / PyTorch Geometric:** Follow **PEP 8** and include type hints (`typing`).
* **Formatting & Linting:** Format with `black` (or `ruff format`) and lint with `ruff` / `flake8`.
* **Experiment Tracking:** Log training curves, hyperparameters, and flood-depth plots to **Weights & Biases (W&B)** rather than committing output figures or checkpoints to Git.
* **Reproducibility:** Set random seeds and store experiment hyperparameters in config files (YAML/JSON).

## 5. Submitting a Pull Request
1. Ensure tests and linters pass cleanly.
2. Include a short PR description covering:
   * What the PR changes and why.
   * Relevant W&B run links or metrics (MAE, CSI, mass-conservation error) if changing models or losses.
3. Request review from a maintainer (`@gordonofek` or partner) and resolve review comments before merging.
