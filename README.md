# SpackHeal 🛠️⚡
**Autonomous Hybrid-AI Build & Dependency Recovery Agent for HPC Environments**

[![Python 3.10+](https://shields.io)](https://python.org)
[![Spack](https://shields.io)](https://spack.io)
[![Singularity/Apptainer](https://shields.io)](https://apptainer.org)
[![Flux Framework](https://shields.io)](https://flux-framework.org)
[![Hybrid AI](https://shields.io)]()

---

## 📖 Overview
Building complex scientific and AI software stacks on High-Performance Computing (HPC) clusters using **Spack** and **CMake** frequently fails due to compiler mismatches, missing linker flags, or incompatible CUDA/ROCm/MPI variants. Debugging these failures requires sifting through megabytes of noisy compiler output (`spack-build-out.txt` and `CMakeError.log`).

**SpackHeal** is an event-driven, privacy-aware CI/CD agent that automatically triages build failures, synthesizes fixes, and validates patches inside isolated containers before notifying engineers.

### Why Hybrid AI? (Architecture)
Enterprise and national supercomputing centers operate under strict data governance and air-gapped constraints. SpackHeal splits the workload across two tiers:
1. **Tier 1 — On-Premise Log Triage (`gpt-oss-20b` via vLLM / llama.cpp):** Runs locally on cluster GPU hardware to ingest raw, multi-megabyte build logs, redact internal cluster hostnames/paths, and extract the exact root-cause compiler/linker error.
2. **Tier 2 — Cloud Reasoning & Patch Synthesis (Gemini API):** Receives only the sanitized error trace and the target Spack `package.py` recipe to generate corrected concretization specs (`spack spec`), compiler flags, or `package.py` patches.
3. **Tier 3 — Sandboxed Validation (Singularity / Apptainer):** Spins up an ephemeral container, applies the synthesized fix, runs a verification build, and outputs a verified patch or Git Merge Request.

---

## 🏗️ System Architecture

```text
  [Spack / CMake Build Failure]
               │
               ▼
  ┌─────────────────────────┐
  │   Log Watcher / CI Hook │  (Captures spack-build-out.txt & CMakeError.log)
  └────────────┬────────────┘
               │
               ▼
  ┌─────────────────────────┐
  │ Local LLM: gpt-oss-20b  │  (Air-gapped log chunking, PII/path redaction,
  │  (vLLM / OpenAI API)    │   & root-cause stack trace extraction)
  └────────────┬────────────┘
               │ (Sanitized Error Context + package.py)
               ▼
  ┌─────────────────────────┐
  │   Cloud: Gemini API     │  (Dependency graph reasoning, Spack variant
  │   (google-genai SDK)    │   resolution, & unified diff patch generation)
  └────────────┬────────────┘
               │ (Proposed Fix: CLI Spec or Git Patch)
               ▼
  ┌─────────────────────────┐
  │ Singularity / Apptainer │  (Isolated sandbox build verification)
  └────────────┬────────────┘
               │
        ┌──────┴──────┐
        ▼             ▼
    [Verified]     [Retry Loop (Max 3)]
        │
        ▼
  [Automated Git MR / CLI Report]
```

---

## ✨ Key Features
* **Privacy-First Log Sanitization:** Sensitive filesystem paths, IP addresses, and internal cluster topologies never leave the local node.
* **Heterogeneous Toolchain Support:** Tailored for GCC, Clang/LLVM, NVIDIA CUDA (`nvcc`), AMD ROCm (`hipcc`), and MPI (`OpenMPI`/`MPICH`) conflicts.
* **Self-Healing Retry Loop:** If a generated Spack spec or patch fails during sandboxed verification, the new stderr trace is fed back into the agent (up to N iterations).
* **CI/CD & Scheduler Ready:** Integrates seamlessly with GitLab CI webhooks, **Flux Framework** job event watchers, or standalone CLI execution.

---

## ⚙️ Prerequisites

### 1. Hardware Requirements
* **Local GPU:** 16 GB – 24 GB VRAM (e.g., RTX 3090/4090, A10) for 4-bit quantized `gpt-oss-20b` (AWQ/GGUF), or 40 GB+ VRAM (A100/H100/MI250/MI300) for BF16 inference.
* **Storage & CPU:** 50+ GB free disk space (for Spack build stages, model weights, and `.sif` containers) and multi-core CPU for parallel compilation.

### 2. Software & HPC Stack
* **OS:** Linux (RHEL / Rocky Linux / Ubuntu 22.04+)
* **HPC Tools:** `spack` (v0.21+), `singularity` or `apptainer`, `flux-core` (optional, for cluster job submission), `cmake` (3.24+), `git`
* **Python:** Python 3.10+
* **Local Inference Engine:** `vLLM` or `llama.cpp` serving an OpenAI-compatible endpoint
* **API Access:** Gemini API Key (`GEMINI_API_KEY`)

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com<your-username>/SpackHeal.git
cd SpackHeal
pip install -r requirements.txt
```

### 2. Start the Local LLM Server (`gpt-oss-20b`)
Launch your local inference server exposing an OpenAI-compatible API on port `8000`:
```bash
vllm serve <path-to-gpt-oss-20b> \
  --host 127.0.0.1 \
  --port 8000 \
  --max-model-len 16384
```

### 3. Configure Environment Variables
```bash
export LOCAL_LLM_BASE_URL="http://127.0.0"
export LOCAL_LLM_MODEL="gpt-oss-20b"
export GEMINI_API_KEY="your_gemini_api_key_here"
export SPACK_ROOT="/path/to/spack"
export SINGULARITY_SANDBOX_IMAGE="/path/to/hpc-base.sif"
```

### 4. Run SpackHeal on a Failed Build
Point SpackHeal to a failed Spack build stage directory or run it as a wrapper around `spack install`:
```bash
python3 spackheal.py --spec "hdf5+mpi ^openmpi+cuda" --verify-in-container
```

---

## 📊 Benchmark Suite & Evaluation
To evaluate SpackHeal's effectiveness, the `/benchmarks` directory includes **15 reproducible HPC build failure scenarios** covering:
* Compiler version incompatibilities (e.g., GCC 13 missing `<cstdint>` headers in legacy C++ packages)
* GPU architecture flag mismatches (`sm_90` vs `gfx942` in CMake/Spack variants)
* MPI + CUDA/ROCm linker and `RPATH` resolution errors
* Python/NumPy C-API ABI conflicts

| Failure Category | Test Cases | Root-Cause Extraction (Local) | First-Pass Fix Verified (Singularity) | Avg. Resolution Time |
| :--- | :---: | :---: | :---: | :---: |
| Compiler / Header Errors | 5 | *TBD %* | *TBD %* | *TBD s* |
| CUDA / ROCm Flag Mismatches | 5 | *TBD %* | *TBD %* | *TBD s* |
| MPI / Linker Conflicts | 5 | *TBD %* | *TBD %* | *TBD s* |
| **Total / Average** | **15** | ***TBD %*** | ***TBD %*** | ***TBD s*** |

*(Note: Update the table above with your actual experimental metrics once you run the benchmark suite.)*

---

## 📂 Repository Structure
```text
SpackHeal/
├── src/
│   ├── log_parser.py        # Local LLM client for log chunking & path redaction
│   ├── patch_synthesizer.py # Gemini API client for Spack spec & package.py diffs
│   ├── sandbox_runner.py    # Singularity/Apptainer isolated build verifier
│   └── orchestrator.py      # Main self-healing state machine
├── benchmarks/              # Reproducible broken Spack/CMake recipes for testing
├── containers/              # Singularity definition files (.def) for HPC toolchains
├── requirements.txt
└── README.md
```

---

## 🔮 Future Roadmap
* [ ] Direct integration with **Flux Framework (`flux job info` / event logs)** to trigger build recovery automatically when batch compilation jobs fail.
* [ ] Support for **Spack Buildcaches** to push verified binaries directly to air-gapped cluster mirrors.
* [ ] Integration with **CHAP / rocprof / Nsight** logs to suggest compiler optimization flags (`-O3`, `-march=native`, target GPU offload flags) alongside bug fixes.
