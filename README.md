# Merun Labs · Open Systems & Benchmarking Research

**Independent Systems Engineering, Deterministic ISO C17, Formal Verification (Z3 SMT), and Adversarial Benchmarking**  
Brasília, DF, Brazil · Lead Author: **R. Morbeck** ([ORCID `0009-0009-8291-4263`](https://orcid.org/0009-0009-8291-4263)) · [merunlabs.com.br](https://merunlabs.com.br)

> Every repository in the **Merun Labs Open Research (`ZND`)** series is **100% reproducible, zero-dependency MIT code** paired with **bilingual (`EN` + `PT-BR`, `CC BY 4.0`) LaTeX preprints**, **CERN/Zenodo DOIs**, **independent Bitcoin Mainnet prior-art proofs**, and **dual-silicon bare-metal validation** across:
> - **Platform W:** AMD Ryzen 9 3950X (Zen 2, Windows 11, MSVC 19.50)
> - **Platform L:** Intel Core Ultra 9 275HX (Arrow Lake, Ubuntu 26.04.1 LTS, GCC 15.2.0)

---

## Flagship Benchmarking Suite
- **[`merun-bench-c17`](https://github.com/merun-labs/merun-bench-c17) (`ZND-33 v1.1`)** — [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305911.svg)](https://doi.org/10.5281/zenodo.25305911)  
  Single-header ISO C17 adversarial benchmarking suite (`merun_bench.h`) + blind cross-platform CLI auditor (`merun_audit.py`): embedded FIPS 180-4 SHA-256 pre-registration, Core-2 pinning, adaptive sub-100 ns auto-batching, ABBA interleaving, `rIQR <= 5%` fail-closed gating, deterministic 95% bootstrap CIs (`B=4000`), exact Wilcoxon tests, Cliff's $\delta$, and dual `dumpbin`/`objdump` ISA Gates.

---

## Complete Open Research Catalog (19 Dual-Silicon `v1.1` Publications)

### 1. Adversarial Benchmarking, Statistics & Blind Auditing (`6` Papers)
| ID | Repository | Core Contribution | Zenodo DOI |
|---|---|---|---|
| **ZND-33** | [`merun-bench-c17`](https://github.com/merun-labs/merun-bench-c17) | Unified single-header C17 benchmarking suite + G1–G6 blind auditor | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305911.svg)](https://doi.org/10.5281/zenodo.25305911) |
| **ZND-01** | [`abba-bench-c17`](https://github.com/merun-labs/abba-bench-c17) | ABBA palindromic interleaving, `rIQR <= 5%` gates & Class A/B/C taxonomy | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25301558.svg)](https://doi.org/10.5281/zenodo.25301558) |
| **ZND-03** | [`os-noise-bench-c17`](https://github.com/merun-labs/os-noise-bench-c17) | Quantifying OS scheduler jitter, Core-0 interrupts & Core-2 pinning | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305915.svg)](https://doi.org/10.5281/zenodo.25305915) |
| **ZND-04** | [`ci-regression-gate-c17`](https://github.com/merun-labs/ci-regression-gate-c17) | Minimum Detectable Effect (MDE) & ROC curves for CI performance gates | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305919.svg)](https://doi.org/10.5281/zenodo.25305919) |
| **ZND-32** | [`prereg-sha256-bench`](https://github.com/merun-labs/prereg-sha256-bench) | Cryptographic SHA-256 pre-registration & virgin seeds locking $p$-hacking | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305924.svg)](https://doi.org/10.5281/zenodo.25305924) |
| **ZND-05** | [`blind-artifact-audit`](https://github.com/merun-labs/blind-artifact-audit) | Narrative-free 6-gate fail-closed auditor (`12/12` exact verdicts in `129 µs`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305926.svg)](https://doi.org/10.5281/zenodo.25305926) |

### 2. Compilers, Microarchitecture & Static Assembly Gates (`5` Papers)
| ID | Repository | Core Contribution | Zenodo DOI |
|---|---|---|---|
| **ZND-02** | [`l1i-footprint-bench`](https://github.com/merun-labs/l1i-footprint-bench) | Controlled L1 instruction-cache footprint cliff sweep (4→512 functions) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25301559.svg)](https://doi.org/10.5281/zenodo.25301559) |
| **ZND-06** | [`isa-gate-c17`](https://github.com/merun-labs/isa-gate-c17) | Six-class static assembly gate (`0 FP/FMA/DIV/CHK/ABI/EVEX`, MSVC+GCC) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25301562.svg)](https://doi.org/10.5281/zenodo.25301562) |
| **ZND-07** | [`fp-fma-drift-c17`](https://github.com/merun-labs/fp-fma-drift-c17) | IEEE-754 FMA cancellation (`-2^-54` vs `0`), Kahan destruction & exact `Q32.32` | *Wave 3 (`v1.1.0`)* |
| **ZND-08** | [`multi-tu-cpuid-c17`](https://github.com/merun-labs/multi-tu-cpuid-c17) | Multi-TU isolation preventing silent VEX contamination (`28`/`56 VEX` caught) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305933.svg)](https://doi.org/10.5281/zenodo.25305933) |
| **ZND-09** | [`branchless-crossover-c17`](https://github.com/merun-labs/branchless-crossover-c17) | Empirical Class-C entropy curves (`9.79×` peak / `15.3×` sorted inversion) | *Wave 3 (`v1.1.0`)* |

### 3. Deterministic Memory, Selection & Formal Verification (`5` Papers)
| ID | Repository | Core Contribution | Zenodo DOI |
|---|---|---|---|
| **ZND-10** | [`static-arena-c17`](https://github.com/merun-labs/static-arena-c17) | Wraparound-safe zero-malloc linear arenas & sub-4 KiB `__chkstk` discipline | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305935.svg)](https://doi.org/10.5281/zenodo.25305935) |
| **ZND-12** | [`fixed-q16-z3-c17`](https://github.com/merun-labs/fixed-q16-z3-c17) | Saturating `Q16.16` with `Z3 5.5.0` proofs (`1 SAT + 5 UNSAT`, `0 FP`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305938.svg)](https://doi.org/10.5281/zenodo.25305938) |
| **ZND-13** | [`deterministic-topk-c17`](https://github.com/merun-labs/deterministic-topk-c17) | Cross-libc `qsort` tie divergence & L1D Min-Heap Top-k (`48.5×–205.9×`) | *Wave 3 (`v1.1.0`)* |
| **ZND-17** | [`crc32c-failclosed-c17`](https://github.com/merun-labs/crc32c-failclosed-c17) | Fail-closed framing (`Z3 1 SAT + 2 UNSAT`) + Multi-TU `CRC32C` (`14.85 GB/s`) | *Wave 3 (`v1.1.0`)* |
| **ZND-19** | [`merkle-btc-prior-art`](https://github.com/merun-labs/merkle-btc-prior-art) | RFC 6962 domain-separated SHA-256 Merkle prior-art anchoring on Bitcoin | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305944.svg)](https://doi.org/10.5281/zenodo.25305944) |

### 4. Security, Privacy & LGPD Compliance Engineering (`3` Papers)
| ID | Repository | Core Contribution | Zenodo DOI |
|---|---|---|---|
| **ZND-11** | [`br-mod97-nodiv-z3`](https://github.com/merun-labs/br-mod97-nodiv-z3) | Division-free, branchless CNJ mod 97 & CPF/CNPJ mod 11 with Z3 proofs | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25301563.svg)](https://doi.org/10.5281/zenodo.25301563) |
| **ZND-16** | [`dse-lgpd-zeroize-c17`](https://github.com/merun-labs/dse-lgpd-zeroize-c17) | Dead-Store Elimination disassembly proofs & deterministic RAM erasure | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305931.svg)](https://doi.org/10.5281/zenodo.25305931) |
| **ZND-24** | [`br-pii-nodiv-c17`](https://github.com/merun-labs/br-pii-nodiv-c17) | Zero-LLM, zero-malloc Brazilian PII scanner (`1,715.6 MB/s`, `0` FP) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305949.svg)](https://doi.org/10.5281/zenodo.25305949) |

---

*Methodology Note: Research drafting, build automation, and empirical verification across these open repositories are AI-accelerated under human architectural direction and independently validated on bare-metal Windows and Linux silicon.*
