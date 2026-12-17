# Merun Labs · Open Systems & Benchmarking Research

**Independent Systems Engineering, Deterministic ISO C17, Formal Verification (Z3 SMT), and Adversarial Benchmarking**  
Brasília, DF, Brazil · Lead Author: **R. Morbeck** ([ORCID `0009-0009-8291-4263`](https://orcid.org/0009-0009-8291-4263)) · [merunlabs.com.br](https://merunlabs.com.br)

> Every repository in the **Merun Labs Open Research (`ZND`)** series is **100% reproducible, zero-dependency MIT code** paired with **bilingual (`EN` + `PT-BR`, `CC BY 4.0`) LaTeX preprints**, **CERN/Zenodo DOIs**, **independent Bitcoin Mainnet prior-art proofs**, and **dual-silicon bare-metal validation** across:
> - **Platform W:** AMD Ryzen 9 3950X (Zen 2, Windows 11, MSVC 19.50)
> - **Platform L:** Intel Core Ultra 9 275HX (Arrow Lake, Ubuntu 26.04.1 LTS, GCC 15.2.0)

---

## Flagship Benchmarking Suite
- **[`merun-bench-c17`](https://github.com/merun-labs/merun-bench-c17) (`ZND-33 v1.2`)** — [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305910.svg)](https://doi.org/10.5281/zenodo.25305910)  
  Single-header ISO C17 adversarial benchmarking suite (`merun_bench.h`) + blind cross-platform CLI auditor (`merun_audit.py`): embedded FIPS 180-4 SHA-256 pre-registration, Core-2 pinning, adaptive sub-100 ns auto-batching, ABBA interleaving, `rIQR <= 5%` fail-closed gating, deterministic 95% bootstrap CIs (`B=4000`), exact Wilcoxon tests, Cliff's $\delta$, and dual `dumpbin`/`objdump` ISA Gates.

---

## Complete Open Research Catalog (19 Dual-Silicon `v1.2` Publications)

### 1. Adversarial Benchmarking, Statistics & Blind Auditing (`6` Papers)
| ID | Repository | Core Contribution | Zenodo DOI |
|---|---|---|---|
| **ZND-33** | [`merun-bench-c17`](https://github.com/merun-labs/merun-bench-c17) | Unified single-header C17 benchmarking suite + G1–G5 blind auditor | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305910.svg)](https://doi.org/10.5281/zenodo.25305910) |
| **ZND-01** | [`abba-bench-c17`](https://github.com/merun-labs/abba-bench-c17) | ABBA palindromic interleaving, `rIQR <= 5%` gates & Class A/B/C taxonomy | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25294442.svg)](https://doi.org/10.5281/zenodo.25294442) |
| **ZND-03** | [`os-noise-bench-c17`](https://github.com/merun-labs/os-noise-bench-c17) | OS scheduler jitter, Windows Core-0 DPC tax & causal POSIX affinity proof (`0/60` A/A FP) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305914.svg)](https://doi.org/10.5281/zenodo.25305914) |
| **ZND-04** | [`ci-regression-gate-c17`](https://github.com/merun-labs/ci-regression-gate-c17) | Local CI regression MDE & empirical ROC AUC (`1.0000` from `+2%`, `0/80` FAR) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305918.svg)](https://doi.org/10.5281/zenodo.25305918) |
| **ZND-32** | [`prereg-sha256-bench`](https://github.com/merun-labs/prereg-sha256-bench) | Cryptographic SHA-256 pre-registration & virgin seeds locking $p$-hacking | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305923.svg)](https://doi.org/10.5281/zenodo.25305923) |
| **ZND-05** | [`blind-artifact-audit`](https://github.com/merun-labs/blind-artifact-audit) | Narrative-free 6-gate fail-closed auditor (`14/14` exact verdicts, `0 FP/FN`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305925.svg)](https://doi.org/10.5281/zenodo.25305925) |

### 2. Compilers, Microarchitecture & Static Assembly Gates (`5` Papers)
| ID | Repository | Core Contribution | Zenodo DOI |
|---|---|---|---|
| **ZND-02** | [`l1i-footprint-bench`](https://github.com/merun-labs/l1i-footprint-bench) | Controlled active instruction-footprint sweep (4→512 functions) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25294685.svg)](https://doi.org/10.5281/zenodo.25294685) |
| **ZND-06** | [`isa-gate-c17`](https://github.com/merun-labs/isa-gate-c17) | Six-class static assembly gate (`0 FP/FMA/DIV/CHK/ABI/EVEX`, MSVC+GCC) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25294687.svg)](https://doi.org/10.5281/zenodo.25294687) |
| **ZND-07** | [`fp-fma-drift-c17`](https://github.com/merun-labs/fp-fma-drift-c17) | IEEE-754 FMA cancellation (`-2^-54` vs `0`), Kahan destruction & exact `Q32.32` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25341270.svg)](https://doi.org/10.5281/zenodo.25341270) |
| **ZND-08** | [`multi-tu-cpuid-c17`](https://github.com/merun-labs/multi-tu-cpuid-c17) | Multi-TU isolation preventing silent VEX contamination (`28`/`56 VEX` caught) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305932.svg)](https://doi.org/10.5281/zenodo.25305932) |
| **ZND-09** | [`branchless-crossover-c17`](https://github.com/merun-labs/branchless-crossover-c17) | Empirical Class-C entropy curves (`9.79×` peak / `15.3×` sorted inversion) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25341279.svg)](https://doi.org/10.5281/zenodo.25341279) |

### 3. Deterministic Memory, Selection & Formal Verification (`5` Papers)
| ID | Repository | Core Contribution | Zenodo DOI |
|---|---|---|---|
| **ZND-10** | [`static-arena-c17`](https://github.com/merun-labs/static-arena-c17) | Wraparound-safe zero-malloc linear arenas & sub-4 KiB `__chkstk` discipline | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305934.svg)](https://doi.org/10.5281/zenodo.25305934) |
| **ZND-12** | [`fixed-q16-z3-c17`](https://github.com/merun-labs/fixed-q16-z3-c17) | Saturating `Q16.16` with `Z3 5.5.0` proofs (`1 SAT + 6 UNSAT`, `0 FP`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305937.svg)](https://doi.org/10.5281/zenodo.25305937) |
| **ZND-13** | [`deterministic-topk-c17`](https://github.com/merun-labs/deterministic-topk-c17) | Cross-libc `qsort` tie divergence & L1D Min-Heap Top-k (`49.6×–206.5×` Linux) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25341288.svg)](https://doi.org/10.5281/zenodo.25341288) |
| **ZND-17** | [`crc32c-failclosed-c17`](https://github.com/merun-labs/crc32c-failclosed-c17) | Fail-closed framing (`Z3`) + Multi-TU RFC 7143 `CRC32C` (`14.85–15.47 GB/s` Linux) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25341299.svg)](https://doi.org/10.5281/zenodo.25341299) |
| **ZND-19** | [`merkle-btc-prior-art`](https://github.com/merun-labs/merkle-btc-prior-art) | RFC 9162 domain-separated SHA-256 Merkle timestamp anchoring on Bitcoin | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305943.svg)](https://doi.org/10.5281/zenodo.25305943) |

### 4. Security, Privacy & LGPD Compliance Engineering (`3` Papers)
| ID | Repository | Core Contribution | Zenodo DOI |
|---|---|---|---|
| **ZND-11** | [`br-mod97-nodiv-z3`](https://github.com/merun-labs/br-mod97-nodiv-z3) | Division-free CNJ mod 97 & CPF/Alphanumeric CNPJ mod 11 with Z3 proofs | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25294691.svg)](https://doi.org/10.5281/zenodo.25294691) |
| **ZND-16** | [`dse-lgpd-zeroize-c17`](https://github.com/merun-labs/dse-lgpd-zeroize-c17) | Dead-Store Elimination disassembly proofs & deterministic RAM erasure | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305930.svg)](https://doi.org/10.5281/zenodo.25305930) |
| **ZND-24** | [`br-pii-nodiv-c17`](https://github.com/merun-labs/br-pii-nodiv-c17) | Zero-LLM, zero-malloc Brazilian PII scanner (Alnum CNPJ, `1,138 MB/s` Linux v1.2, `0 DIV/FP`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305948.svg)](https://doi.org/10.5281/zenodo.25305948) |

---

*Methodology Note: Research drafting, build automation, and empirical verification across these open repositories are AI-accelerated under human architectural direction and independently validated on bare-metal Windows and Linux silicon.*
