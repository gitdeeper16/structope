<div align="center">

# QuantGuard

### A Measurement-Driven Research Framework for Post-Quantum Cryptographic Transition

*Assessment, monitoring and protection against quantum-computing threats, anchored in reproducible TLS 1.3 measurements, crypto-agile architecture and the Mosca margin.*

[![Version](https://img.shields.io/badge/Version-0.1.0-blue)](CHANGELOG.md)
[![PyPI](https://img.shields.io/pypi/v/pqguard?color=gold&label=PyPI)](https://pypi.org/project/pqguard/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://python.org)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.24766430-blue)](https://doi.org/10.5281/zenodo.24766430)
[![OSF DOI](https://img.shields.io/badge/OSF-10.17605%2FOSF.IO%2FW4S7Y-green)](https://doi.org/10.17605/OSF.IO/W4S7Y)
[![Figshare DOI](https://img.shields.io/badge/Figshare-10.6084%2Fm9.figshare.35203780-blue)](https://doi.org/10.6084/m9.figshare.35203780)
[![Tests](https://img.shields.io/badge/tests-53%20passed-brightgreen)](#testing-and-verification)
[![License: CC BY 4.0](https://img.shields.io/badge/Docs-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)
[![License: MIT](https://img.shields.io/badge/Code-MIT-yellow.svg)](LICENSE)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--8903--0029-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0009-0003-8903-0029)
[![Status](https://img.shields.io/badge/Status-Research%20Draft%20v0.1.0-orange)](PROJECT_STATUS.md)

[Website](https://github.com/gitdeeper16/QuantGuard) ·
[Paper (PDF)](docs/manuscript/) ·
[Zenodo](https://doi.org/10.5281/zenodo.24766430) ·
[OSF](https://doi.org/10.17605/OSF.IO/W4S7Y) ·
[Figshare](https://doi.org/10.6084/m9.figshare.35203780) ·
[PyPI](https://pypi.org/project/pqguard/) ·
[Figures](figures/conceptual/)

</div>

---

> [!IMPORTANT]
> **Status (v0.1.0):** a working research paper (December 2026) with reproducible TLS 1.3 measurements, a corrected hybrid-security bound, an analytical wire-size model, two case studies, and 53 automated tests passing.
>
> **What does not exist yet:** peer review, independent replication, network-level measurements, or ML-DSA authentication measurements. The project is **review-first**: design, documentation and measurement precede any integrated implementation, and new implementation remains unauthorized until Protocol v0.2 is published.
>
> **Decision: (E) Under Review.** The final verdict on the deployment-readiness of hybrid key exchange at scale is still being prepared.

## Contents

- [Overview](#overview)
- [Central question](#central-question)
- [Research questions](#research-questions)
- [Scope](#scope)
- [Five research axes](#five-research-axes)
- [What is measured vs. what is claimed](#what-is-measured-vs-what-is-claimed)
- [Evidentiary labels](#evidentiary-labels)
- [Key findings](#key-findings-v010)
- [Methodological choices](#methodological-choices)
- [Experimental programme](#experimental-programme)
- [Figures](#figures)
- [Installation](#installation)
- [Quickstart](#quickstart)
- [Command-line interface](#command-line-interface)
- [Features](#features)
- [Repository structure](#repository-structure)
- [Testing and verification](#testing-and-verification)
- [What this repository does not claim](#what-this-repository-does-not-claim)
- [Threats to validity](#threats-to-validity)
- [Related work](#related-work)
- [Citation](#citation)
- [Author](#author)
- [License](#license)

---

## Overview

**QuantGuard** studies how systems can be **assessed, monitored and protected** against quantum-computing threats, with a specific focus on the **post-quantum transition of key establishment** in TLS 1.3.

Classical public-key cryptography (RSA, ECC, finite-field DH) is broken by Shor's algorithm on a sufficiently large fault-tolerant quantum computer. The **harvest-now-decrypt-later (HNDL)** threat makes the question urgent today: adversaries record encrypted traffic and decrypt it once a cryptographically relevant quantum computer (CRQC) exists. **Hybrid key exchange**, which combines a classical primitive (X25519) with a post-quantum KEM (ML-KEM-768), is the deployed response, standardized as the TLS group `X25519MLKEM768` (RFC 10024).

> **QuantGuard does not propose a new cryptographic primitive.** It treats a fixed set of existing primitives (X25519, ML-KEM-768, X25519MLKEM768) as objects whose *measured costs and guarantees* are audited.

The project studies four questions, in order:

1. **What hybrid actually guarantees:** a minimum bound, not a sum (paper §3.3).
2. **What it costs:** CPU, bytes and flights, measured rather than estimated.
3. **How to deploy it safely:** crypto-agile architecture and negotiation behavior.
4. **When to migrate:** the Mosca margin and data-class prioritization.

> [!NOTE]
> The nine figures in this repository are **illustrative** (label **[I]**, see [Evidentiary labels](#evidentiary-labels)). They are plans of analysis and conceptual diagrams, **not executed results**. Executed measurements are in `measurements/` and `results/`. See threat [T3](#threats-to-validity).

## Central question

> What does a hybrid combiner actually guarantee, what does it cost in a real TLS 1.3 handshake, and how should a system decide when to migrate?

**Sub-question:** can a crypto-agile architecture keep the cost of the *next* algorithm change low, even if the current hybrid choice is later revised?

| # | Component | Focus | Status |
|:-:|---|---|:-:|
| 1 | **Hybrid-security bound** | What does `Adv_Hyb ≤ min{Adv_cl, Adv_pq} + Adv_KDF` actually promise? | ✅ Corrected (paper Eq. 4) |
| 2 | **Measured cost** | Marginal CPU, bytes and flights for `X25519MLKEM768` in TLS 1.3 | ✅ Measured (Study B, 30k handshakes) |
| 3 | **Negotiation behavior** | When does the hybrid cost an extra round trip (HRR)? | ✅ Measured (Study C, 6 scenarios) |
| 4 | **Migration timing** | Mosca margin, capacity planning, data-class ranking | ✅ Analytical (Study D) |

## Research questions

| ID | Question | Paper § | Status |
|:-:|---|:-:|:-:|
| **RQ1** | What does a hybrid combiner actually guarantee, and what does it leave open? | §3.3 | ✅ Answered |
| **RQ2** | What is the marginal CPU, byte and latency cost of X25519MLKEM768 in a real TLS 1.3 handshake? | §5.4 | ✅ Measured |
| **RQ3** | Which negotiation and wire-size effects decide whether that cost is paid in extra round trips? | §5.5 | ✅ Measured |
| **RQ4** | How should urgency and sequencing be decided, and what architecture keeps the next algorithm change cheap? | §6, §7 | ✅ Analytical |

## Scope

**In scope**

- Post-quantum transition of key establishment in TLS 1.3.
- Hybrid key exchange (`X25519MLKEM768`, RFC 10024).
- Reproducible measurement of CPU, byte and flight costs.
- Negotiation behavior across six client/server scenarios.
- Crypto-agile architecture and migration sequencing.
- Mosca margin and data-class prioritization.

**Out of scope**

- New cryptographic primitives.
- Quantum-safe signature measurement (ML-DSA sizes only, from FIPS 204).
- Network-level latency (model outputs only).
- Production deployment or operational readiness.
- CRQC date forecasting (Z is a swept parameter).
- QKD deployment claims (formula only, not measured).

**Explicit non-goals**

- Proving that hybrid key exchange is an end state (NIST: "typically temporary").
- Proving that any specific primitive is superior.
- Producing a reference implementation before Protocol v0.2 is frozen.
- Reproducing the 15–28% latency-penalty claim from the supplied draft. It was refuted (paper Appendix C).

## Five research axes

| Axis | Focus | Status |
|:-:|---|:-:|
| **A1 — Assessment** | Cryptographic inventory, vulnerability, hybrid-security bound | ✅ Paper §3, §4 |
| **A2 — Monitoring & measurement** | Reproducible TLS 1.3 benchmarks, negotiation behavior | ✅ Paper §5 |
| **A3 — Protection & architecture** | Crypto-agile architecture, transition planning | ✅ Paper §6 |
| **A4 — Coupling & case studies** | Mosca margin, capacity planning, data-class ranking | ✅ Paper §7 |
| **A5 — Experimental evaluation** | Methodology (L1/L2/L3), discrepancy register, threats to validity | ✅ Paper §10, App. C |

## What is measured vs. what is claimed

**Measured in this project**

- **30,000 full TLS 1.3 handshakes per group** (X25519, ML-KEM-768, X25519MLKEM768) with OpenSSL 3.0.13 + oqs-provider.
- **Primitive costs** for ML-KEM-512/768/1024 (liboqs `speed_kem`).
- **Negotiation behavior** across six scenarios (3,000 handshakes each), including the **HelloRetryRequest** penalty.
- **Flight sizes** for the hybrid handshake with an ECDSA P-256 leaf.
- **Bootstrap confidence intervals** (4,000 resamples, seed `20261203`).

**Analytical (computed, not measured)**

- Wire-size and TCP-flight model for ML-DSA certificate chains (FIPS 204 sizes).
- Mosca margins for five synthetic data classes.
- Capacity-planning calculation from measured CPU deltas.
- QKD secret-key-rate formula.

**Not claimed**

- Network-level latency (model outputs only, no real network).
- ML-DSA authentication by measurement (sizes only).
- Hybrid as an end state (NIST: "typically temporary").
- A CRQC date forecast (Z is a swept parameter).
- Production deployment or operational readiness.

## Evidentiary labels

Every table, figure and headline number in the paper carries one of four labels.

| Label | Meaning |
|:-:|---|
| **[M]** | **Measured**: produced by running code for this paper. |
| **[A]** | **Analytical**: computed from published sizes or [M] values with a stated model. |
| **[I]** | **Illustrative**: built on stated assumptions, not real data. |
| **[C]** | **Cited**: taken from a source in the reference list. |

The convention is enforced throughout the manuscript and appendices. **All nine figures in [Figures](#figures) are [I].**

## Key findings (v0.1.0)

1. **Corrected hybrid bound** (paper Eq. 4): `Adv_Hyb ≤ min{Adv_cl, Adv_pq} + Adv_KDF`. The sum bound in the supplied draft is vacuous when one component fails, which is exactly the case the argument is about.
2. **Hybrid cost measured:** +72 µs median total CPU per handshake vs. X25519 (+12%), 95% bootstrap interval 71–74 µs.
3. **Wire overhead:** +1,176 B (client) and +1,087 B (server) per flight.
4. **No extra round trip** with an ECDSA leaf under an initial window of ten segments.
5. **HelloRetryRequest penalty:** one extra round trip (5 flights instead of 3) when the client offers hybrid and the server supports only X25519.
6. **ML-DSA-65 two-cert chain:** computed 15.7 kB server flight, above the 14.5 kB initial window.
7. **15–28% latency-penalty claim not reproduced** (it was in the supplied draft).
8. **Mosca margin ranking robust** for classes 4–5 (exposed for all Z in the sweep) and 1–2 (never exposed); class 3 is Z-sensitive.

## Methodological choices

The TLS group, primitive sizes and measurement protocol are fixed in advance and recorded in `docs/decisions/`.

**TLS group**

| Group | Outcome | Reason |
|---|:-:|---|
| X25519 | ✅ Baseline | Classical, deployed, RFC 8446 |
| ML-KEM-768 | ✅ PQ-only baseline | FIPS 203, standardized |
| **X25519MLKEM768** | ✅ **Selected (hybrid)** | RFC 10024, deployed in Chrome and Firefox |

**Measurement environment**

| Parameter | Value |
|---|---|
| OS | Linux (Termux, Android) |
| OpenSSL | 3.0.13 |
| oqs-provider | 0.7.0 |
| liboqs | 0.10.0 |
| Python | 3.11 |
| Seed | Fixed (`20261203`) |
| Handshakes per group | 30,000 |

**Statistical protocol**

| Step | Method |
|---|---|
| Central tendency | Median (not mean; heavy tail) |
| Confidence interval | Bootstrap, 4,000 resamples, seed `20261203` |
| Effect size | Common-Language Effect Size (CLES) |
| Distribution comparison | Mann–Whitney U |

## Experimental programme

| Component | Count | Detail |
|---|:-:|---|
| Studies | 4 | A (primitives), B (handshake CPU), C (negotiation), D (analytical) |
| TLS groups | 3 | X25519, ML-KEM-768, X25519MLKEM768 |
| Scenarios | 6 | C1–C6, including HRR-triggering combinations |
| Handshakes (Study B) | 90,000 | 30,000 × 3 groups |
| Handshakes (Study C) | 18,000 | 3,000 × 6 scenarios |
| Validation tests | 53 | All passing |

| Stage | Status |
|---|:-:|
| Study A (primitives) | ✅ Completed |
| Study B (handshake CPU) | ✅ Completed |
| Study C (negotiation) | ✅ Completed |
| Study D (analytical) | ✅ Completed |
| Reproducibility diff | ✅ `0.00` (all 9 medians) |

**Reproducibility snapshot**

| Check | Result |
|---|---|
| Median CPU diff (3 groups × 3 metrics) | `0.00` |
| Bootstrap CI (total CPU) | `[71.08, 73.83] µs` (paper: `[71, 74]`) |
| CLES | `0.711` (paper: `0.71`) |
| Test suite | `53 / 53 passed` |

---

## Figures

> [!WARNING]
> All nine figures are **[I] illustrative**. Numbers drawn in Figures 5, 6 and 7 are **not** the executed measurements, which use a different platform, sample size and results (see [Key findings](#key-findings-v010) and `measurements/`). Figure 3 shows the **superseded sum form** of the hybrid bound; the corrected bound is `min{Adv_cl, Adv_pq} + Adv_KDF` (paper Eq. 4).

<p align="center">
  <a href="figures/conceptual/Figure_01_QuantGuard_Lattice_LWE_Noise_Geometry.png"><img src="figures/conceptual/Figure_01_QuantGuard_Lattice_LWE_Noise_Geometry.png" alt="Figure 1: Module-LWE lattice illustration" width="760"></a>
  <br><sub><b>Figure 1 [I].</b> Module-LWE intuition on a lattice: <code>b = A·s + e (mod q)</code> is the point <code>A·s mod q</code> displaced by a small noise vector <code>e</code>. Distinguishing <code>b</code> from uniform is believed to be intractable.</sub>
</p>

<p align="center">
  <a href="figures/conceptual/Figure_02_QuantGuard_Hybrid_Key_Exchange_Flow.png"><img src="figures/conceptual/Figure_02_QuantGuard_Hybrid_Key_Exchange_Flow.png" alt="Figure 2: Two-dimensional projection of an n-dimensional integer lattice" width="760"></a>
  <br><sub><b>Figure 2 [I].</b> Alternative rendering of the lattice illustration: a 2D projection of an <i>n</i>-dimensional integer lattice with the same <code>b = A·s + e (mod q)</code> construction.</sub>
</p>

<p align="center">
  <a href="figures/conceptual/Figure_03_QuantGuard_Hybrid_Security_Venn_Diagram.png"><img src="figures/conceptual/Figure_03_QuantGuard_Hybrid_Security_Venn_Diagram.png" alt="Figure 3: Hybrid security Venn diagram" width="760"></a>
  <br><sub><b>Figure 3 [I].</b> Hybrid security: secure if at least one primitive holds. Classical X25519 is broken by Shor's algorithm (future CRQC); ML-KEM-768 only by a hypothetical algebraic breakthrough. <b>Note:</b> the formula printed in the figure is the superseded sum bound; the paper's corrected bound is a minimum (Eq. 4).</sub>
</p>

<p align="center">
  <a href="figures/conceptual/Figure_04_QuantGuard_Key_Size_Payload_Comparison.png"><img src="figures/conceptual/Figure_04_QuantGuard_Key_Size_Payload_Comparison.png" alt="Figure 4: Public key and ciphertext size comparison" width="760"></a>
  <br><sub><b>Figure 4 [I].</b> Public key and ciphertext sizes at NIST Security Level 3: X25519 (32 / 32 B), ML-KEM-768 (1,184 / 1,088 B), X25519MLKEM768 (1,216 / 1,120 B).</sub>
</p>

<p align="center">
  <a href="figures/conceptual/Figure_05_QuantGuard_CPU_Overhead_Iterations.png"><img src="figures/conceptual/Figure_05_QuantGuard_CPU_Overhead_Iterations.png" alt="Figure 5: CPU processing overhead across handshake iterations" width="760"></a>
  <br><sub><b>Figure 5 [I].</b> Illustrative plan for CPU time per handshake across iterations for X25519, ML-KEM-768 and hybrid. The plotted values and platform label are not the executed measurements (Study B: 30,000 handshakes per group, Linux/Termux).</sub>
</p>

<p align="center">
  <a href="figures/conceptual/Figure_06_QuantGuard_Handshake_Latency_vs_RTT.png"><img src="figures/conceptual/Figure_06_QuantGuard_Handshake_Latency_vs_RTT.png" alt="Figure 6: Handshake latency versus RTT" width="760"></a>
  <br><sub><b>Figure 6 [I].</b> Illustrative handshake latency across LAN, WAN and mobile/satellite settings for classical, pure PQC and hybrid. Network-level latency is <b>not</b> measured or claimed by this project (model outputs only).</sub>
</p>

<p align="center">
  <a href="figures/conceptual/Figure_07_QuantGuard_Throughput_by_Packet_Size.png"><img src="figures/conceptual/Figure_07_QuantGuard_Throughput_by_Packet_Size.png" alt="Figure 7: Throughput versus effective payload size" width="760"></a>
  <br><sub><b>Figure 7 [I].</b> Illustrative post-handshake throughput versus effective payload size for classical and hybrid, with the fragmentation zone and the ≈2.3 KB handshake expansion marked.</sub>
</p>

<p align="center">
  <a href="figures/conceptual/Figure_08_QuantGuard_Crypto_Agility_Architecture.png"><img src="figures/conceptual/Figure_08_QuantGuard_Crypto_Agility_Architecture.png" alt="Figure 8: Crypto-agile abstraction layer architecture" width="760"></a>
  <br><sub><b>Figure 8 [I].</b> Crypto-agile abstraction layer: applications, transport and application interfaces (TLS, IPsec, SSH, QUIC), an agility layer (policy and negotiation engine, provider abstraction interface, telemetry and CBOM inventory), and cryptographic providers (OpenSSL providers, PKCS#11, liboqs).</sub>
</p>

<p align="center">
  <a href="figures/conceptual/Figure_09_QuantGuard_PQC_Migration_Roadmap.png"><img src="figures/conceptual/Figure_09_QuantGuard_PQC_Migration_Roadmap.png" alt="Figure 9: Phased enterprise transition roadmap to post-quantum cryptography" width="760"></a>
  <br><sub><b>Figure 9 [I].</b> Phased enterprise transition roadmap: discovery and inventory, hybrid TLS/VPN deployment, PKI and authentication upgrade, and deprecation of classical primitives, against NIST IR 8547 milestones (2024, 2030, 2035).</sub>
</p>

---

## Installation

Requires Python 3.10+, NumPy 1.26+ and SciPy 1.12+.

```bash
pip install pqguard
```

From source (development):

```bash
git clone https://github.com/gitdeeper16/QuantGuard.git
cd QuantGuard
pip install -e ".[dev]"
```

> [!NOTE]
> The PyPI package is named **`pqguard`**, while the import name is **`quantguard`**. This mirrors Pillow → `import PIL` and scikit-learn → `import sklearn`.

## Quickstart

```python
import numpy as np
from quantguard import (
    mosca_margin,
    capacity_planning,
    wire_size_analysis,
)

# 1. Mosca margin for a synthetic data class
#    X = migration time (years), Y = shelf-life (years), Z = CRQC horizon (years)
X, Y, Z = 3.0, 5.0, 8.0
margin = mosca_margin(X=X, Y=Y, Z=Z)
print(f"Mosca margin = {margin:.2f} years  (exposed = {margin < 0})")

# 2. Capacity planning from a measured CPU delta
#    delta_cpu_us = 72 (measured), target_qps = 10_000
plan = capacity_planning(delta_cpu_us=72, target_qps=10_000)
print(f"Additional cores required: {plan['extra_cores']:.2f}")

# 3. Wire-size model for a hybrid handshake
sizes = wire_size_analysis(
    group="X25519MLKEM768",
    signature="ECDSA-P256",
)
print(f"Client flight: {sizes['client_bytes']} B")
print(f"Server flight: {sizes['server_bytes']} B")
```

## Command-line interface

```bash
pqguard --version
# pqguard 0.1.0

pqguard --info
# QuantGuard v0.1.0 — measurement-driven research on PQC transition.
# Zenodo:   10.5281/zenodo.24766430
# OSF:      10.17605/OSF.IO/W4S7Y
# Figshare: 10.6084/m9.figshare.35203780
# Repo:     https://github.com/gitdeeper16/QuantGuard
```

Subcommands:

```bash
pqguard-analyze    # Analyze Study B handshake CPU data
pqguard-model      # Model Study D wire sizes and flights
pqguard-mosca      # Compute Mosca margins
pqguard-capacity   # Capacity-planning calculation
pqguard-wire       # Wire-size analysis for a given TLS group
```

## Features

| Feature | Status |
|---|:-:|
| Corrected hybrid-security bound (`min{Adv_cl, Adv_pq} + Adv_KDF`) | ✅ |
| Measured TLS 1.3 handshake CPU (30k × 3 groups) | ✅ |
| Negotiation behavior (6 scenarios, HRR detection) | ✅ |
| Wire-size model (ML-DSA sizes from FIPS 204) | ✅ |
| Mosca margin calculator | ✅ |
| Capacity-planning calculator | ✅ |
| Bootstrap confidence intervals (4,000 resamples) | ✅ |
| CLES effect size | ✅ |
| CLI (`pqguard --version`, `--info`, subcommands) | ✅ |
| Reproducibility diff = 0.00 | ✅ |

## Repository structure

```text
QuantGuard/
├── README.md
├── PROJECT_STATUS.md
├── CHANGELOG.md
├── CITATION.cff
├── LICENSE                     # CC-BY-4.0 docs, MIT code
├── AUTHORS.md
├── INVENTORY.md
│
├── docs/
│   ├── manuscript/             # Paper v0.1.0 (PDF + 6 appendices)
│   ├── protocol/               # Protocol v0.1 template
│   └── decisions/              # Q1–Q5 decision log
│
├── figures/
│   └── conceptual/             # Figure_01 … Figure_09 (PNG, illustrative)
│
├── measurements/               # Reproducible benchmarks (2.2 MB)
│   ├── Study_A_Primitives/     # liboqs speed_kem
│   ├── Study_B_Handshake_CPU/  # 30,000 handshakes × 3 groups
│   ├── Study_C_Negotiation/    # 3,000 handshakes × 6 scenarios
│   └── Study_D_Analytical/     # Wire-size + TCP-flight model
│
├── harness/                    # Measurement tools
│   ├── tls13_handshake_bench.c
│   ├── tls13_handshake_bench_v2.c
│   ├── Makefile
│   ├── scripts/
│   └── configs/
│
├── src/quantguard/             # Python package (import name)
│   ├── __init__.py
│   ├── analyze_study_b.py
│   ├── model_study_d.py
│   ├── mosca_margin.py
│   ├── capacity_planning.py
│   ├── wire_size_analysis.py
│   └── py.typed
│
├── analysis/                   # Analysis scripts (legacy layout) + plots/
├── tests/                      # 53 validation tests
├── design/                     # Architecture and threat model
├── data/                       # External data
├── results/                    # Processed results
├── logs/                       # Execution traces
└── netlify/                    # ⚠️ Site content (audit pending)
```

This is a **protocol plus executed measurements** repository. It is not a general-purpose PQC library.

## Testing and verification

| Element | Status |
|---|:-:|
| Problem formulation | ✅ Complete |
| Hybrid-security bound | ✅ Corrected (paper Eq. 4) |
| Measurement protocol | ✅ Frozen (seeds, versions, commits) |
| Study A (primitives) | ✅ Executed |
| Study B (handshake CPU) | ✅ Executed (90,000 handshakes) |
| Study C (negotiation) | ✅ Executed (18,000 handshakes) |
| Study D (analytical) | ✅ Executed |
| Automated tests | ✅ 53 / 53 passed |
| Reproducibility diff | ✅ 0.00 (all 9 medians) |
| Final decision | 🟡 Under review |

```bash
pytest tests/ -q
# 53 passed
```

## What this repository does not claim

- ✖ That hybrid key exchange is an end state.
- ✖ That any specific PQC primitive is superior.
- ✖ Network-level latency (model outputs only).
- ✖ ML-DSA authentication measured (sizes only, from FIPS 204).
- ✖ CRQC date forecasts (Z is a swept parameter).
- ✖ Production deployment or operational readiness.
- ✖ A general-purpose PQC library.

## Threats to validity

| # | Threat | Description |
|:-:|---|---|
| T1 | Measurement environment | Single-host measurements (Linux/Termux); cross-platform replication pending. |
| T2 | Version pinning | OpenSSL 3.0.13 + oqs-provider 0.7.0; newer versions may differ. |
| T3 | Illustrative figures | All nine figures in `figures/conceptual/` are plans of analysis or conceptual diagrams ([I]); real data is in `measurements/`. |
| T4 | Analytical wire-size model | ML-DSA sizes from FIPS 204; no measured ML-DSA handshakes yet. |
| T5 | Bootstrap seed | 4,000 resamples with seed `20261203`; different seeds may shift CIs marginally. |
| T6 | Author-on-author reasoning | The hypothesis and the protocol were written by the same author. |

## Related work

| Area | References | Role |
|---|---|---|
| Post-quantum cryptography | Shor (1994); NIST FIPS 203/204/205 | Primitive background |
| TLS 1.3 | RFC 8446; RFC 10024 | Protocol and hybrid group |
| Hybrid key exchange | Bindel et al.; Stebila et al.; Celi et al. | Combiners and proofs |
| Harvest-now-decrypt-later | Mosca (2018); NIST IR 8547 | Threat framing |
| Crypto-agility | Housley; NIST SP 800-227 (draft) | Architecture |
| Measurement methodology | Georges et al.; Laaber et al.; Raasveldt et al. | Benchmark design |
| Mosca margin | Mosca (2018); Mosca & Piani (2024) | Migration timing |
| QKD | Scarani et al.; Diamanti et al. | Out-of-scope formula only |

## Citation

Machine-readable metadata is in [`CITATION.cff`](CITATION.cff).

**APA**

> Baladi, S. (2026). *QuantGuard: A Measurement-Driven Research Framework for Post-Quantum Cryptographic Transition* (Version 0.1.0). Zenodo. https://doi.org/10.5281/zenodo.24766430

<details>
<summary><b>BibTeX (protocol)</b></summary>

```bibtex
@misc{baladi2026quantguard,
  author    = {Baladi, Samir},
  title     = {QuantGuard: A Measurement-Driven Research Framework for Post-Quantum Cryptographic Transition},
  year      = {2026},
  version   = {0.1.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24766430},
  url       = {https://doi.org/10.5281/zenodo.24766430},
  note      = {OSF Preregistration: 10.17605/OSF.IO/W4S7Y. Figshare: 10.6084/m9.figshare.35203780}
}
```

</details>

<details>
<summary><b>BibTeX (Python package)</b></summary>

```bibtex
@misc{baladi2026quantguard_pypi,
  author       = {Baladi, Samir},
  title        = {{pqguard}: Python Package for the QuantGuard Protocol},
  year         = {2026},
  month        = {December},
  howpublished = {Python Package Index (PyPI)},
  url          = {https://pypi.org/project/pqguard/},
  note         = {Install: pip install pqguard. Import name: quantguard. MIT License.}
}
```

</details>

**Related identifiers**

| Resource | Identifier | Type |
|---|---|:-:|
| OSF preregistration | [10.17605/OSF.IO/W4S7Y](https://doi.org/10.17605/OSF.IO/W4S7Y) | DOI |
| Zenodo (paper + code) | [10.5281/zenodo.24766430](https://doi.org/10.5281/zenodo.24766430) | DOI |
| Figshare (alternative DOI) | [10.6084/m9.figshare.35203780](https://doi.org/10.6084/m9.figshare.35203780) | DOI |
| PyPI | [pqguard](https://pypi.org/project/pqguard/) | Package |
| ORCID | [0009-0003-8903-0029](https://orcid.org/0009-0003-8903-0029) | ORCID |

## Author

**Samir Baladi**, Interdisciplinary AI Researcher, Ronin Institute / Rite of Renaissance

| | |
|---|---|
| Email | gitdeeper@gmail.com |
| ORCID | [0009-0003-8903-0029](https://orcid.org/0009-0003-8903-0029) |
| Website | [github.com/gitdeeper16/QuantGuard](https://github.com/gitdeeper16/QuantGuard) |
| Mirrors | [GitHub](https://github.com/gitdeeper16/QuantGuard) · [GitLab](https://gitlab.com/gitdeeper16/QuantGuard) · [Codeberg](https://codeberg.org/gitdeeper16/QuantGuard) · [Bitbucket](https://bitbucket.org/gitdeeper16/QuantGuard) |

## License

Documentation and paper: **CC BY 4.0**. Code: **MIT** (see [LICENSE](LICENSE)).

---

<div align="center">

**QuantGuard v0.1.0** — *measurement-driven research on post-quantum cryptographic transition.*

© 2026 Samir Baladi · Ronin Institute / Rite of Renaissance

Paper DOI: 10.5281/zenodo.24766430 · ORCID: 0009-0003-8903-0029

</div>
