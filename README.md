# CA-QCA-CDCL — Structure-Aware SAT Solving (Research Preview)

**Research author:** Mehmet Keçeci  
**Status:** Experimental research software — published release v1.0.0 (research engine v3.4.1); C++ structural port is an *incomplete preview*.

[Zenodo research release](https://zenodo.org/records/24955965) · [GitHub repository](https://github.com/mhmtkceci/CA_QCA_CDCL)

> **Scope:** CA-QCA-CDCL operates on DIMACS CNF formulas and explores structure-aware methods including functional gate extraction, bounded resolution, independent-component decomposition, SIMD-based candidate evaluation, and optional algebraic/CDCL backends. The C++ structural preview reuses the original C++ search cores but does **not** port every Python-managed feature. This research does **not** claim to break full SHA-256, outperform every SAT solver, or improve worst-case complexity.

## Preliminary benchmark results

The experiments below were run by the author on **one** Linux/WSL machine (Intel Core i7-7700HQ, AVX2), pinned to CPU 0, with a 30-second wall-time cutoff. These are 24-round reduced SHA-256 compression problems (not full-round preimage attacks). `U14` and `U22` mean respectively 14 and 22 unknown input bits; other input bits are fixed.

| Solver | 24 rounds / U14 | 24 rounds / U22 | Input representation |
|---|---:|---:|---|
| Native SHA-256 enumeration (scalar C++) | **0.005 s** | **0.233 s** | Specialized native search |
| CA-QCA-CDCL C++ structural preview | **0.127 s** | **1.228 s** | DIMACS CNF |
| CA-QCA-CDCL original (Python + C++ cores) | 0.640 s | 1.633 s | DIMACS CNF |
| CaDiCaL 1.7.3 | 6.293 s | Timeout | DIMACS CNF |
| Kissat 4.0.4 | 7.205 s | Timeout | DIMACS CNF |
| Bitwuzla 0.11.1 | 15.252 s | Timeout | Native SMT bit-vectors |
| CryptoMiniSat 5.11.15 | 18.780 s | Timeout | XOR-extended CNF |
| Yices2 2.8.0 | Timeout | Timeout | Native SMT bit-vectors |
| Z3 4.8.12 | Timeout | Timeout | Native SMT bit-vectors |

**Methodology:** The table above reports **one run per solver/instance**. All ten completed SAT answers in the 18-run comparison were recorded as externally verified by the experiment harness; the remaining eight reached timeout. The solver-specific encodings differ, so the numbers compare *end-to-end task solving in native formats*, not identical solver input files. Hardware and encoding favorability may influence these outcomes. Native direct SHA-256 enumeration was faster than the structure-aware solver on both tests. Independent outside reproduction is pending.

### C++ preview versus original (five paired repetitions)

| Instance | Original median | C++ preview median | Speedup |
|---|---:|---:|---:|
| SHA-256 R24 U14 | 0.5639 s | 0.1265 s | 4.46× |
| SHA-256 R24 U22 | 1.6691 s | 1.2349 s | 1.35× |

All 20 executions in that paired experiment reported verified SAT results. These speedups primarily reflect reduced orchestration overhead, *not* an algorithmic reduction in the search space. The complete data and exact commands should be published alongside the source, after checking logs for personal filesystem paths. Medians are wall-clock values; external re-verification is reported separately.

## Software versions and reproduction

The published **original research release** includes Python 3.9+ and C++17 sources. Its native solver builds require a GCC-compatible compiler with OpenMP. After placing the original release files at the repository root:

```bash
python3 build.py --test
python3 solver.py --cnf benchmarks/sha256_r24_first_u022.cnf --mode split --timeout 60 --assignment example-model.bits
python3 verify.py --cnf benchmarks/sha256_r24_first_u022.cnf --assignment example-model.bits
```

The C++ structural preview is **separate**. It includes its own `Makefile.cpp` and `CPP_PORT_README_TR.md`. Once its source tree is uploaded under `cpp-preview/`, Linux users can run:

```bash
cd cpp-preview
make -f Makefile.cpp -j2
make -f Makefile.cpp test
```

**Important:** The present repository must contain the source files before the commands above will work. At repository creation, only the README and `.gitignore` were present. Do not mark this as a complete reproducible GitHub release until the source and benchmark archives have been uploaded.

## Limits and open questions

- The structural cutset approach can still require exponential enumeration over independent roots.
- Current favorable results use **two selected restricted-input reduced-round SHA-256 instances**, rather than an independent broad benchmark suite.
- The C++ structural port does **not** yet reproduce the full Python/CDCL/GF(2)/portfolio workflow.
- The included experimental UNSAT proof/certificate workflows are not a substitute for an independently audited standard DRAT/LRAT proof system.
- Future work: multiple random instances, changed variable orders, same-CNF SAT baselines, longer timeouts, repeatability and scaling tests, independent model/certificate verification.

## Collaboration

Feedback, bug reports, independent reproduction, and critical benchmark suggestions are welcome. In particular, we welcome tests on instances where structural extraction fails, cases with many independent roots, and fair comparisons against modern SAT/SMT solvers.

## Attribution, licensing, and citation

Copyright © 2026 Mehmet Kececi. Newly authored software is made available under the included **MIT LICENSE**. **Some inherited material in `core/qca_core.cpp` remains under CC BY 4.0**, and its original attribution terms must be preserved; see [`NOTICE.md`](NOTICE.md). External dependencies retain their respective licenses. AI-assisted development was used and is acknowledged in the notice.

Research record: [Zenodo 24955965](https://zenodo.org/records/24955965). For precise citation metadata, see the published record and the original release's `CITATION.cff`; do not cite the C++ preview as an independently published Zenodo version.
