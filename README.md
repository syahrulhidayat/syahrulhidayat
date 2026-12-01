<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Muhamad Syahrul Hidayat" src="./assets/header-light.svg" width="100%">
</picture>

<p align="left">
  <a href="https://orcid.org/0009-0005-4112-1807"><img src="https://img.shields.io/badge/ORCID-0009-0005-4112-1807-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://pypi.org/project/mshqc/"><img src="https://img.shields.io/badge/PyPI-mshqc%20v2.0.0-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI mshqc"></a>
  <a href="https://doi.org/10.5281/zenodo.24534344"><img src="https://img.shields.io/badge/Zenodo-10.5281/zenodo.24534344-1682D4?style=flat-square&logo=zenodo&logoColor=white" alt="Zenodo DOI"></a>
  <a href="https://github.com/syahrulhidayat?tab=repositories"><img src="https://img.shields.io/badge/Stack-C%2B%2B20%20%7C%20Python%20%7C%20CUDA-24292F?style=flat-square" alt="Core Stack"></a>
</p>

Physics undergraduate at **Universitas Gadjah Mada** building thin-core `C++20` numerical engines, quantized AI inference runtimes, and containerized scientific execution platforms. Every repository below prioritizes explicit memory layout, sub-microHartree or cosine-verified numerical parity, and reproducible CI benchmarks.

### Architecture & Repository Ecosystem

```mermaid
flowchart LR
    subgraph QC["Quantum Chemistry & HPC Stack"]
        direction TB
        BASIS["mshqc-basis<br/>Gaussian & Aux RI/JK Data"]
        ENGINE["mshqc (v2.0.0 / hybrid-v2)<br/>9-File C++20 Thin-Core + nanobind<br/>Exact / Cholesky / DF · CPU & CUDA FP64"]
        WB["mshqc-workbench<br/>FastAPI + PostgreSQL + Redis + React<br/>SSE Streaming & SHA-256 Cache"]
        BASIS --> ENGINE
        ENGINE --> WB
    end

    subgraph AI["AI Systems & Inference Stack"]
        direction TB
        TINY["tinyinfer-cpp<br/>Zero-Dep C++20 Q8_0 Runtime<br/>AVX2/FMA · GQA KV-Cache · POSIX mmap · CUDA"]
    end
```

### Featured Engineering Systems

| Repository | Core Architecture | Verified Metrics (Reproducible) | Distribution |
| :--- | :--- | :--- | :--- |
| **[mshqc](https://github.com/syahrulhidayat/mshqc)**<br/>`C++20` `Python` `CUDA` | Pure thin-core 9-file C++20 kernel (`Eigen3`, `TBLIS`, `libcint`, `OpenMP`, `nanobind`, zero-HDF5) for `HF`, `MP2/3`, `OMP2/3`, `kappa-OOMP2`, $\mathcal{O}(N^4)$ `LT-SOS-OMP2`, and analytical DF gradients | **72.3x** MO RAM reduction (H2O/`cc-pVQZ`, 284.9 MB RSS) · **78/78** universal CI tests · **4.29x** CUDA FP64 RHF speedup on NVIDIA L4 (`C10H8`/`cc-pVTZ`, `\|dE\| <= 2.3e-13 Ha`) | [PyPI](https://pypi.org/project/mshqc/) · [Zenodo](https://doi.org/10.5281/zenodo.24534344) |
| **[tinyinfer-cpp](https://github.com/syahrulhidayat/tinyinfer-cpp)**<br/>`C++20` `AVX2` `CUDA` | Zero-dependency quantized Transformer runtime with block-32 `Q8_0`, AVX2/FMA + OpenMP, contiguous GQA KV-Cache, zero-copy POSIX `mmap` (`.tinf`), optional CUDA warp kernels, and stdlib dashboard | **505.17 tok/s** E2E CPU decode (**2.46x** vs NumPy FP32) · **3.12x** weight compression (73.0 MB to 23.4 MB) · **0.9998** cosine similarity · 196.8 MB Peak RSS | CMake · `nanobind` |
| **[mshqc-workbench](https://github.com/syahrulhidayat/mshqc-workbench)**<br/>`FastAPI` `React` `Docker` | Modular monolith + isolated async compute worker (`FastAPI`, `PostgreSQL 16` via `psycopg_pool`, `Redis 7` queue/pub-sub, `React + TypeScript`) | Real-time SSE convergence streaming · Atomic SHA-256 content-addressed deduplication (`ON CONFLICT`) · One-command `Docker Compose` with healthchecks | Docker Compose |
| **[mshqc-basis](https://github.com/syahrulhidayat/mshqc-basis)**<br/>`Scientific Data` | Curated Gaussian orbital and density-fitting auxiliary basis set collection decoupled from core library binaries | Consumed directly by CI pipelines and Colab/CUDA FP64 scaling benchmarks | Git Data Repo |

### Technical Scope

| Layer | Technologies & Practices |
| :--- | :--- |
| **Numerical & HPC Kernels** | C++20, OpenMP, AVX2/FMA intrinsics, CUDA, Eigen3, TBLIS, OpenBLAS/MKL/LAPACKE, libcint, nanobind, CMake, Ninja |
| **Scientific Python & ML** | Python 3.11+, NumPy, SciPy, PyTorch (FP64 GPU dispatch), pytest, finite-difference & reference parity auditing (`Psi4`) |
| **Backend & Infrastructure** | FastAPI, PostgreSQL (`psycopg_pool`), Redis (Queues & Pub/Sub), Server-Sent Events (SSE), React/TypeScript, Docker Compose |
| **Packaging & Research Ops** | GitHub Actions (`cibuildwheel`, multi-OS matrix), PyPI wheels, Zenodo DOI archival, JOSS/LaTeX workflows, Fedora Linux |

<details>
<summary><strong>Citation Metadata (mshqc v2.0.0 — Zenodo Archive)</strong></summary>

```bibtex
@software{Hidayat2026mshqc,
  author    = {Hidayat, Muhamad Syahrul},
  title     = {mshqc: A Pure Thin-Core C++20/Python Quantum Chemistry Engine for O(V^4)-Memory-Free Orbital-Optimized M{\o}ller--Plesset Perturbation Theory},
  year      = {2026},
  version   = {2.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24534344},
  url       = {https://doi.org/10.5281/zenodo.24534344}
}
```

</details>
