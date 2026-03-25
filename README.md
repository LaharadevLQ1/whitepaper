# LQ-1 Whitepaper

**Lahara Quantum-1 (LQ-1)** — A Post-Quantum Layer-1 Blockchain Protocol

Version 1.0 | March 2026 | Author: Pavi Sanker

---

## Overview

LQ-1 is a clean-slate Layer-1 blockchain protocol designed for the post-quantum era. It combines four properties no existing production protocol provides simultaneously:

| Property | Implementation |
|----------|---------------|
| Full NIST PQC stack from genesis | Falcon-1024, SLH-DSA, ML-KEM |
| Parallel execution | ORCA dependency-DAG scheduler |
| Hardware-native VM | NexaVM (RISC-V) |
| Linear-complexity BFT | HotStuff-2 |

## Document

| File | Pages | Description |
|------|-------|-------------|
| [`LQ1_Whitepaper_v1.0.pdf`](LQ1_Whitepaper_v1.0.pdf) | 20 | Architecture, cryptography, consensus, execution, tokenomics, security, benchmarks |

## Measured Results

| Component | Metric | Value |
|-----------|--------|-------|
| Falcon-1024 | Verify throughput | 10,121 ops/sec/core |
| ORCA | Parallel efficiency | 95.1% at 5% conflict |
| HotStuff-2 | Live testnet finality | 232ms |
| cPQC-Agg SNARK | Constraints | 95,704 |

## Related

- [cpqc-agg-benchmark](https://github.com/LaharadevLQ1/cpqc-agg-benchmark) — SNARK circuit code
- [cpqc-agg-paper](https://github.com/LaharadevLQ1/cpqc-agg-paper) — cPQC-Agg research paper
- [LQ1-SIMULATOR](https://github.com/LaharadevLQ1/LQ1-SIMULATOR) — Rust protocol simulator

## Contact

pavi@lq1.org | Lahara Protocol Foundation

## License

Copyright 2026 Lahara Protocol Foundation. All rights reserved.
