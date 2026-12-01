### Muhamad Syahrul Hidayat

Physics undergraduate at Universitas Gadjah Mada focusing on computational physics, electronic structure algorithms, and scientific systems engineering (`C++20`, `Python`).

I build thin numerical C++20 cores paired with modular Python drivers and reproducible benchmarking infrastructure—spanning orbital-optimized quantum chemistry solvers, quantized CPU/CUDA inference kernels, and containerized execution workbenches.

#### Selected Repositories

- **[mshqc](https://github.com/syahrulhidayat/mshqc)** (`v2.0.0`, `C++20` / `Python`) — Thin-core electronic structure library (9-file C++20 kernel core, zero-HDF5, `nanobind`, `Eigen3`, `TBLIS`, `libcint`, `OpenMP`) implementing `RHF`/`UHF`/`ROHF`, `MP2`/`MP3`, `OMP2`/`OMP3`, `kappa-OOMP2`, $\mathcal{O}(N^4)$ `LT-SOS-OMP2`, and analytical DF nuclear gradients across Exact, Cholesky, and Density-Fitting ERI modes. Cuts MO tensor RAM by 72.3x on H2O/`cc-pVQZ`, passes 78/78 universal validation checks, and ships multi-platform PyPI wheels. Zenodo: [10.5281/zenodo.24534344](https://doi.org/10.5281/zenodo.24534344).

- **[tinyinfer-cpp](https://github.com/syahrulhidayat/tinyinfer-cpp)** (`C++20` / `SIMD` / `CUDA`) — Zero-dependency quantized AI inference runtime featuring block-32 `Q8_0` quantization, AVX2/FMA + OpenMP kernels, pre-allocated contiguous GQA KV-Cache, zero-copy POSIX `mmap` weight loading (`.tinf`), optional CUDA warp kernels, `nanobind` bindings, and a stdlib telemetry dashboard. Reaches 505.17 tok/s E2E decode (2.46x over NumPy FP32) with 3.12x smaller weights and 0.9998 cosine similarity on CPU.

- **[mshqc-workbench](https://github.com/syahrulhidayat/mshqc-workbench)** (`FastAPI` / `PostgreSQL` / `Redis` / `React`) — Asynchronous compute and visualization workbench for dispatching `mshqc` jobs with isolated workers, real-time SSE convergence streaming, and atomic SHA-256 content-addressed result caching via Docker Compose.

#### Core Stack

- **Systems & Numerical:** C++20, OpenMP, AVX2/FMA, CUDA, Eigen3, TBLIS, BLAS/LAPACK, libcint, nanobind, CMake, Ninja
- **Python & Backend:** Python 3.11+, NumPy, SciPy, PyTorch, pytest, FastAPI, PostgreSQL (`psycopg_pool`), Redis, React/TypeScript
- **Tooling & Publishing:** Docker Compose, GitHub Actions (`cibuildwheel`), PyPI, Zenodo, Fedora Linux, LaTeX

#### Links & Identifiers

- **ORCID:** [0009-0005-4112-1807](https://orcid.org/0009-0005-4112-1807)
- **PyPI:** [pypi.org/project/mshqc](https://pypi.org/project/mshqc/)
- **Zenodo (`mshqc` v2.0.0):** [10.5281/zenodo.24534344](https://doi.org/10.5281/zenodo.24534344)
