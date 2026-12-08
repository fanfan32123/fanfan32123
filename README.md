<div align="center">

# Fan Yang (`fanfan32123`)

**Industrial AI Researcher & ML Systems Engineer**

Probabilistic Latent Variable Models · Industrial Soft Sensing · Unsupervised Visual Defect Detection

[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.linux.org/)
[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org/)

</div>

---

## Research Focus

- **Industrial Soft Sensing & Dynamical Latent Variable Models** — Dual-timescale stochastic state-space modeling, compensated jump-moment propagation, and Hamiltonian-consistent optimal control for multi-condition industrial processes.
- **Unsupervised Industrial Visual Inspection** — Normal-only defect detection and pixel-level localization built on frozen vision foundation models (DINOv2), low-rank normality reconstruction, and robust per-class calibration for fully offline deployment.

---

## Featured Projects

### 1. [DTH-PLVM](https://github.com/fanfan32123/DTH-PLVM)
> **Dual-Timescale Hamiltonian-Consistent Probabilistic Latent Variable Model for Industrial Soft Sensing** *(IEEE TII Manuscript)*

[![Repo](https://img.shields.io/badge/Repository-DTH--PLVM-00629B?style=flat-square&logo=github)](https://github.com/fanfan32123/DTH-PLVM)
[![PyTorch](https://img.shields.io/badge/Framework-PyTorch-EE4C2C?style=flat-square)](#)
[![Domain](https://img.shields.io/badge/Domain-Industrial%20Soft%20Sensing-2EA44F?style=flat-square)](#)

- Extends the OC-NDPLVM backbone with **persistent slow-state SDE conditioning** (`use_slow`), **compensated zero-mean jump-moment modelling** (`use_jump`), and **Hamiltonian-consistent convex optimal control** ($\nu^* = -L^\top \nabla_z V_\omega$, `use_hamiltonian`) coupled through a closed-form quadratic moment-aware decoder and stabilized precision-weighted fusion.
- Achieves the **lowest macro RMSE across all four chemical-plant benchmarks** (`CO2ABS`, `CO2COMP`, `HLT`, `REFORMER`) under a unified five-seed chronological evaluation protocol, flipping `REFORMER` pooled $\text{R}^2$ from negative for all external baselines to **0.7196**.

---

### 2. [UniDINO-AD](https://github.com/fanfan32123/unsupervised-industrial-defect-detection-and-localization)
> **Unsupervised Industrial Defect Detection and Pixel-Level Localization** *(Zhejiang AI Competition 2026)*

[![Repo](https://img.shields.io/badge/Repository-UniDINO--AD-7B61FF?style=flat-square&logo=github)](https://github.com/fanfan32123/unsupervised-industrial-defect-detection-and-localization)
[![Backbone](https://img.shields.io/badge/Backbone-Frozen%20DINOv2%20ViT--S%2F14-3776AB?style=flat-square)](#)
[![Offline](https://img.shields.io/badge/Deployment-Offline%20Docker-2496ED?style=flat-square)](#)

- Normal-only (OK-sample) visual inspection pipeline spanning **30 industrial product categories**, combining **LRNP** (Perceiver low-rank normality reconstructor with pseudo-anomaly perturbation), **PAPR** (position-aware prototypes), **DCR** (high-frequency detail residual), **PPMF** (peak-preserving multi-scale fusion), and **SRPC / RCIC** (normal-only spatial & image calibration).
- Reaches **0.5602 P-AP (+0.1129)**, **0.6759 P-F1 (+0.1113)**, **0.9422 P-AUPRO (+0.0740)**, and **0.9299 I-AP (+0.0698)** across 30 categories, training in **1–3 min/category** on a single RTX 4090 inside a fail-safe offline Docker container.

---

## Summary at a Glance

| Project | Task | Core Methodology | Key Benchmark Result |
| :--- | :--- | :--- | :--- |
| **[DTH-PLVM](https://github.com/fanfan32123/DTH-PLVM)** | Multi-condition industrial soft sensing ($H = 1$) | Persistent Slow SDE + Compensated Jump Moments + Analytical Hamiltonian Control | Lowest Macro RMSE on all 4 plant units (`CO2ABS`, `CO2COMP`, `HLT`, `REFORMER`) |
| **[UniDINO-AD](https://github.com/fanfan32123/unsupervised-industrial-defect-detection-and-localization)** | Unsupervised defect detection & localization (30 classes) | Frozen DINOv2 ViT-S/14 + LRNP + PAPR + DCR + PPMF + SRPC/RCIC | `0.9422` P-AUPRO · `0.9299` I-AP · `0.5602` P-AP (`+0.1129` over baseline) |
