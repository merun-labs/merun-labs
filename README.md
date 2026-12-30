# Merun Labs · Open Systems & Benchmarking Research

**Independent Systems Engineering, Deterministic ISO C17, Formal Verification (Z3 SMT), and Adversarial Benchmarking**  
Brasília, DF, Brazil · Lead Author: **R. Morbeck** ([ORCID `0009-0009-8291-4263`](https://orcid.org/0009-0009-8291-4263)) · [merunlabs.com.br](https://merunlabs.com.br)

> Every repository in the **Merun Labs Open Research (`ZND`)** series (`29/29` complete series) is **100% reproducible, zero-dependency MIT code** paired with **bilingual (`EN` + `PT-BR`, `CC BY 4.0`) LaTeX preprints**, **permanent CERN/Zenodo DOIs**, **independent cryptographic Bitcoin timestamp proofs (`20` repositories)**, and **cross-compiler bare-metal/cross-OS validation** (`MSVC 19.50` & `GCC`).

---

## Flagship Benchmarking Suite
- **[`merun-bench-c17`](https://github.com/merun-labs/merun-bench-c17) (`ZND-33 v1.4`)** — [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305910.svg)](https://doi.org/10.5281/zenodo.25305910)  
  Single-header ISO C17 adversarial benchmarking suite (`merun_bench.h`) + blind cross-platform CLI auditor (`merun_audit.py`): embedded FIPS 180-4 SHA-256 pre-registration, Core-2 pinning, adaptive sub-100 ns auto-batching, ABBA interleaving, `p50/p95/p99/max` latency tails, `rIQR <= 5%` fail-closed gating, deterministic 95% bootstrap CIs (`B=4000`), exact Wilcoxon & binomial sign tests, Cliff's $\delta$, and dual `dumpbin`/`objdump` ISA Gates.

---

## Complete Open Research Catalog (29 Formally Verified & Reproducible Publications)

### 1. Adversarial Benchmarking, Anytime-Valid Statistics & Conformal Calibration (`10` Papers)
| ID | Repository | Core Contribution | Release / DOI |
|---|---|---|---|
| **ZND-33** | [`merun-bench-c17`](https://github.com/merun-labs/merun-bench-c17) | Unified single-header C17 benchmarking suite + G1–G5 blind auditor | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305910.svg)](https://doi.org/10.5281/zenodo.25305910) |
| **ZND-01** | [`abba-bench-c17`](https://github.com/merun-labs/abba-bench-c17) | ABBA palindromic interleaving, `rIQR <= 5%` gates & Class A/B/C taxonomy | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25294442.svg)](https://doi.org/10.5281/zenodo.25294442) |
| **ZND-03** | [`os-noise-bench-c17`](https://github.com/merun-labs/os-noise-bench-c17) | OS scheduler jitter, Windows Core-0 DPC tax & causal POSIX affinity proof (`0/60` A/A FP) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305914.svg)](https://doi.org/10.5281/zenodo.25305914) |
| **ZND-04** | [`ci-regression-gate-c17`](https://github.com/merun-labs/ci-regression-gate-c17) | Local CI regression MDE & empirical ROC AUC (`1.0000` from `+2%`, `0/80` FAR) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305918.svg)](https://doi.org/10.5281/zenodo.25305918) |
| **ZND-32** | [`prereg-sha256-bench`](https://github.com/merun-labs/prereg-sha256-bench) | Cryptographic SHA-256 pre-registration & virgin seeds locking $p$-hacking | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305923.svg)](https://doi.org/10.5281/zenodo.25305923) |
| **ZND-05** | [`blind-artifact-audit`](https://github.com/merun-labs/blind-artifact-audit) | Narrative-free 6-gate fail-closed auditor (`14/14` exact verdicts, `0 FP/FN`) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305925.svg)](https://doi.org/10.5281/zenodo.25305925) |
| **ZND-26** | [`sr-anytime-q16-z3-c17`](https://github.com/merun-labs/sr-anytime-q16-z3-c17) | Zero-FP `Q16.16` Shiryaev–Roberts sequential detection (`Z3`, `5.03–5.13×` over FP64) | `v1.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25451746.svg)](https://doi.org/10.5281/zenodo.25451746) |
| **ZND-28** | [`ppi-rectified-nofma-c17`](https://github.com/merun-labs/ppi-rectified-nofma-c17) | FMA-free Prediction-Powered Inference (`PPI++`) & `+4 LSB` Hoare-verified `Q16.16` CIs (`Z3`) | `v1.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25451749.svg)](https://doi.org/10.5281/zenodo.25451749) |
| **ZND-27** | [`probit-argmax-q16-c17`](https://github.com/merun-labs/probit-argmax-q16-c17) | Argmax-invariant Zero-FP `Q16.16` MacKay Probit calibration (`Z3`, `-89.84%` ECE, `0/150k` flips) | `v1.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25451752.svg)](https://doi.org/10.5281/zenodo.25451752) |
| **ZND-22** | [`conformal-abstain-q16-c17`](https://github.com/merun-labs/conformal-abstain-q16-c17) | Division-free `Q16.16` split-conformal calibration & 2-pass radix sort (`Z3`, `16.9–21.9×`) | `v1.0.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25802180.svg)](https://doi.org/10.5281/zenodo.25802180) |

### 2. Compilers, Microarchitecture & Static Assembly Gates (`6` Papers)
| ID | Repository | Core Contribution | Release / DOI |
|---|---|---|---|
| **ZND-02** | [`l1i-footprint-bench`](https://github.com/merun-labs/l1i-footprint-bench) | Controlled active instruction-footprint sweep (4→512 functions) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25294685.svg)](https://doi.org/10.5281/zenodo.25294685) |
| **ZND-06** | [`isa-gate-c17`](https://github.com/merun-labs/isa-gate-c17) | Six-class static assembly gate (`0 FP/FMA/DIV/CHK/ABI/EVEX`, MSVC+GCC) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25294687.svg)](https://doi.org/10.5281/zenodo.25294687) |
| **ZND-07** | [`fp-fma-drift-c17`](https://github.com/merun-labs/fp-fma-drift-c17) | IEEE-754 FMA cancellation (`-2^-54` vs `0`), Kahan destruction & exact `Q32.32` | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25341270.svg)](https://doi.org/10.5281/zenodo.25341270) |
| **ZND-08** | [`multi-tu-cpuid-c17`](https://github.com/merun-labs/multi-tu-cpuid-c17) | Multi-TU isolation preventing silent VEX contamination (`28`/`56 VEX` caught) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305932.svg)](https://doi.org/10.5281/zenodo.25305932) |
| **ZND-09** | [`branchless-crossover-c17`](https://github.com/merun-labs/branchless-crossover-c17) | Empirical Class-C entropy curves (`9.73×` peak / `15.3×` sorted inversion) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25341279.svg)](https://doi.org/10.5281/zenodo.25341279) |
| **ZND-15** | [`sparse-bitset-popcnt-c17`](https://github.com/merun-labs/sparse-bitset-popcnt-c17) | Multi-TU sparse bitset `POPCNT`/AVX2 (`140.5–148.2 GB/s`), `Z3` & 64 B split-line tax (`+28.4%`) | `v1.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25451755.svg)](https://doi.org/10.5281/zenodo.25451755) |

### 3. Deterministic Memory, Fixed-Point Math & Supply-Chain Verification (`8` Papers)
| ID | Repository | Core Contribution | Release / DOI |
|---|---|---|---|
| **ZND-10** | [`static-arena-c17`](https://github.com/merun-labs/static-arena-c17) | Wraparound-safe zero-malloc linear arenas & sub-4 KiB `__chkstk` discipline | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305934.svg)](https://doi.org/10.5281/zenodo.25305934) |
| **ZND-12** | [`fixed-q16-z3-c17`](https://github.com/merun-labs/fixed-q16-z3-c17) | Saturating `Q16.16` with `Z3 5.5.0` proofs (`1 SAT + 6 UNSAT`, `0 FP`) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305937.svg)](https://doi.org/10.5281/zenodo.25305937) |
| **ZND-14** | [`cordic-poly-q15-nofpu-c17`](https://github.com/merun-labs/cordic-poly-q15-nofpu-c17) | Strict ISO C17 Zero-FP `Q1.15` CORDIC vs. Chebyshev Poly-7 (`3.52–5.67×`, `≤1 ULP`, `Z3`) | `v1.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25451759.svg)](https://doi.org/10.5281/zenodo.25451759) |
| **ZND-13** | [`deterministic-topk-c17`](https://github.com/merun-labs/deterministic-topk-c17) | Cross-libc `qsort` tie divergence & L1D Min-Heap Top-k (`49.6×–206.5×` Linux) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25341288.svg)](https://doi.org/10.5281/zenodo.25341288) |
| **ZND-17** | [`crc32c-failclosed-c17`](https://github.com/merun-labs/crc32c-failclosed-c17) | Fail-closed framing (`Z3`) + Multi-TU RFC 7143 `CRC32C` (`14.85–15.47 GB/s` Linux) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25341299.svg)](https://doi.org/10.5281/zenodo.25341299) |
| **ZND-18** | [`immutable-vault-seal-c17`](https://github.com/merun-labs/immutable-vault-seal-c17) | Three-plane workspace/vault segregation, constant-time `SHA-256` & `Z3` segment DFA (`10.1–18.0×`) | `v1.0.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25802187.svg)](https://doi.org/10.5281/zenodo.25802187) |
| **ZND-19** | [`merkle-btc-prior-art`](https://github.com/merun-labs/merkle-btc-prior-art) | RFC 9162 domain-separated SHA-256 Merkle timestamp anchoring on Bitcoin | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305943.svg)](https://doi.org/10.5281/zenodo.25305943) |
| **ZND-20** | [`sbom-license-gate-c17`](https://github.com/merun-labs/sbom-license-gate-c17) | Bounded distributive SPDX risk lattice & EU CRA compliance gate (`Z3`, `13.3M deps/s`) | `v1.0.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25802183.svg)](https://doi.org/10.5281/zenodo.25802183) |

### 4. Privacy, LGPD & Brazilian Legal-Document Engineering (`5` Papers)
| ID | Repository | Core Contribution | Release / DOI |
|---|---|---|---|
| **ZND-11** | [`br-mod97-nodiv-z3`](https://github.com/merun-labs/br-mod97-nodiv-z3) | Division-free CNJ mod 97 & CPF/Alphanumeric CNPJ mod 11 with Z3 proofs | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25294691.svg)](https://doi.org/10.5281/zenodo.25294691) |
| **ZND-16** | [`dse-lgpd-zeroize-c17`](https://github.com/merun-labs/dse-lgpd-zeroize-c17) | Dead-Store Elimination disassembly proofs & deterministic RAM erasure | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305930.svg)](https://doi.org/10.5281/zenodo.25305930) |
| **ZND-24** | [`br-pii-nodiv-c17`](https://github.com/merun-labs/br-pii-nodiv-c17) | Zero-LLM, zero-malloc Brazilian PII scanner (Alnum CNPJ, `1,085.7 MiB/s` Linux v1.2 full, `0 DIV/FP`) | `v1.4` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25305948.svg)](https://doi.org/10.5281/zenodo.25305948) |
| **ZND-21** | [`ptbr-dehyphen-ao90-c17`](https://github.com/merun-labs/ptbr-dehyphen-ao90-c17) | Statutory AO90 Base XVI UTF-8 post-OCR dehyphenation automaton (`Z3`, `449–491 MiB/s`) | `v1.0.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25802199.svg)](https://doi.org/10.5281/zenodo.25802199) |
| **ZND-25** | [`ptbr-readability-q16-c17`](https://github.com/merun-labs/ptbr-readability-q16-c17) | Division-free `Q16.16` Portuguese Flesch readability under Law 15.263/2025 (`Z3`, `0` band drift) | `v1.0.1` · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25802189.svg)](https://doi.org/10.5281/zenodo.25802189) |

---

*Methodology Note: Research drafting, build automation, and empirical verification across these open repositories are AI-accelerated under human architectural direction and independently validated on local Windows and Linux x86-64 silicon.*
