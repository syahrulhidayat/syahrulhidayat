<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Muhamad Syahrul Hidayat" src="./assets/header-light.svg" width="100%">
</picture>

<p align="left">
  <a href="https://orcid.org/0009-0005-4112-1807"><img src="https://img.shields.io/badge/ORCID-0009-0005-4112-1807-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://pypi.org/project/mshqc/"><img src="https://img.shields.io/badge/PyPI-mshqc%20v2.0.0-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI"></a>
  <a href="https://doi.org/10.5281/zenodo.24534344"><img src="https://img.shields.io/badge/Zenodo-10.5281/zenodo.24534344-1682D4?style=flat-square&logo=zenodo&logoColor=white" alt="Zenodo DOI"></a>
</p>

Physics undergraduate at **Universitas Gadjah Mada** (former Teaching Assistant in Mathematical Physics, Numerical Methods, and Calculus) building thin-core `C++20` numerical engines, quantized AI inference runtimes, and containerized scientific software. Open to remote **Scientific Software Engineering**, **C++/HPC Systems**, and **AI/STEM Evaluation** collaborations.

### System Architecture

```mermaid
flowchart LR
    subgraph QC["Quantum Chemistry & HPC"]
        direction LR
        B["mshqc-basis<br/>Gaussian & RI/JK Data"] --> E["mshqc (v2.0.0)<br/>C++20 Thin-Core + CUDA FP64"] --> W["mshqc-workbench<br/>FastAPI + Postgres + Redis + React"]
    end
    subgraph AI["AI Systems"]
        direction LR
        T["tinyinfer-cpp<br/>Zero-Dep C++20 Q8_0 · AVX2 · mmap · CUDA"]
    end
```

### Selected Work

| Repository | What It Solves | Verified Proof |
| :--- | :--- | :--- |
| **[mshqc](https://github.com/syahrulhidayat/mshqc)**<br/>`C++20` `Python` `CUDA` | Eliminates `O(V^4)` memory bottlenecks in orbital-optimized `MP2`/`MP3` via a 9-file C++20 thin-core (`nanobind`, `Eigen3`, `TBLIS`, `libcint`, zero-HDF5) with CPU and CUDA FP64 dispatch. | **72.3x** lower MO RAM (H2O/`cc-pVQZ`) · **78/78** CI checks · **4.29x** L4 GPU speedup (`C10H8`, max diff `2.3e-13 Ha`) · [PyPI](https://pypi.org/project/mshqc/) · [Zenodo](https://doi.org/10.5281/zenodo.24534344) |
| **[tinyinfer-cpp](https://github.com/syahrulhidayat/tinyinfer-cpp)**<br/>`C++20` `AVX2` `CUDA` | Zero-dependency Transformer inference runtime using block-32 `Q8_0` quantization, AVX2/FMA + OpenMP kernels, contiguous GQA KV-Cache, and zero-copy POSIX `mmap` weight loading. | **505.17 tok/s** E2E CPU decode (**2.46x** vs NumPy FP32) · **3.12x** smaller weights (23.4 MB) · **0.9998** cosine parity · 196.8 MB Peak RSS |
| **[mshqc-workbench](https://github.com/syahrulhidayat/mshqc-workbench)**<br/>`FastAPI` `React` `Docker` | Full-stack async execution platform decoupling web APIs from heavy C++ compute workers using `PostgreSQL 16` (`psycopg_pool`), `Redis 7`, and `Docker Compose`. | Real-time SSE convergence streaming · Atomic SHA-256 deduplication (`ON CONFLICT`) · One-command containerized boot |
| **[mshqc-basis](https://github.com/syahrulhidayat/mshqc-basis)**<br/>`Scientific Data` | Standalone repository of Gaussian orbital and density-fitting auxiliary basis sets decoupled from compiled binary wheels. | Consumed directly by CI pipelines and CUDA FP64 scaling benchmarks |

### Engineering Focus

| Domain | Core Stack |
| :--- | :--- |
| **Systems & Numerical** | C++20, OpenMP, AVX2/FMA, CUDA, Eigen3, TBLIS, OpenBLAS/MKL, libcint, nanobind, CMake, Ninja |
| **Python & Backend** | Python 3.11+, NumPy, SciPy, PyTorch (FP64), pytest, FastAPI, PostgreSQL, Redis, SSE, React/TypeScript |
| **Verification & Release** | Reference auditing (`Psi4`), GitHub Actions (`cibuildwheel`), Docker Compose, PyPI, Zenodo DOI, Fedora Linux, LaTeX |

<details>
<summary><strong>Citation — mshqc v2.0.0 (Zenodo Archive)</strong></summary>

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
