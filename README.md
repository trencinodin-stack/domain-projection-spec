# domain-projection-spec

Concrete Verification Harness, Mechanized Coq Proofs, Plonkish Gate Arithmetization, and Freestanding `#[no_std]` Reference Engine for the Domain Projection Paradigm

- **Governing Canonical Capstone Specification:** `ARC-CAPSTONE-2026-SYNTH-01-REV19` (DOI: `10.5281/zenodo.24093739` — *The Mechanics of Admissibility*)
- **Theoretical Monograph Anchor:** `ARC-SPEC-2026-DPP-01` (DOI: `10.5281/zenodo.24041851`)
- **Canonical Field Root:** `admissibilityscience.com`
- **Edge Verification Membrane:** `paradigm.admissibilityscience.com`
- **Master Epistemic Anchor:** `A-77-DELTA-SHIELD-LOCKED` | **Assurance Tier:** `ACS-4-ZERO-LEAKAGE-SEALED`

## 1. Executive & Architectural Overview

The Domain Projection Paradigm (DPP) formalizes the boundary where software-defined control intents transition into non-reversible, continuous physical plants. In cyber-physical and high-consequence robotic systems, software denial of execution cannot halt continuous mechanical inertia. Under latency, packet dropouts, or uncalibrated sensor drift, naive discrete assertions risk catastrophic boundary breaches.

`domain-projection-spec` implements the formal engineering specification `ARC-SPEC-2026-DPP-01` under the overarching mathematical ceiling established by *The Mechanics of Admissibility* (`ARC-CAPSTONE-2026-SYNTH-01-REV19`). It bridges continuous kinematics and discrete admissibility through:

- **Mechanized Theorem Proving:** Continuous differential inclusion proofs mechanized in Coq 8.18.0 without `Admitted.` statements (`Print Assumptions ≡ ∅`).
- **Plonkish Circuit Arithmetization:** Six normative boolean decomposition gates (`G1`–`G6`) executing over large prime fields (`Fp`) to certify intent permits before execution.
- **Freestanding Reference Engine:** A pure `#[no_std]` Rust kernel implementing certified double-integrator kinetic stopping barrier functionals (`M_stop^L`) inclusive of a mechanical deadband latch buffer (`d_latch`), with zero heap allocations (`M_alloc = 0`) and stack usage bounded to `S_max <= 4096 B`.
- **Continuous-Discrete Gronwall Airlock:** Offline extraction of the constructive outward rational margin (`gamma ∈ Q`) under Bellman-Gronwall inequalities to absorb bounded continuous sensor drift, observer estimation noise, and zero-order hold discretization error.

## 2. Core Invariants & Governance Bounds

All implementations, execution paths, and continuous observation mappings strictly adhere to the following layer-0 system invariants:

```text
========================================================================================
INVARIANT CLAMP MATRIX (A-77-DELTA-SHIELD-LOCKED / REV19)
========================================================================================
Operational Drag:        C_ops == 0                (Universal zero-drag deployment)
State Mutation Boundary: D(a) == DENY ==> Delta == 0 (Zero external state change on DENY)
Total Latency Budget:    T_total <= 16.50 ms       (14.51 ms verified / 1.99 ms timing slack)
Watchdog Ceiling:        tau_eval <= 10.00 ms      (Discrete hold cycle ceiling T_cycle)
Temporal Hardware Clamp: tau_override <= 11.99 ms  (Autonomous NMI power-stage pull-down)
Mechanical Latch Buffer: d_latch > 0               (Deadband latch displacement bound)
Memory Allocator:        M_alloc == 0 bytes        (Freestanding TCM SRAM / zero heap)
Stack Perimeter:         S_max <= 4096 bytes       (Non-cacheable static stack envelope)
Robust Gronwall Margin:  gamma in Q                (Constructive outward rational witness)
Proof Soundness:         P_err == 0                (Empty-axiom Coq verification)
Cryptographic Leakage:   K_leak == 0 bits          (Zero-knowledge R1CS proof boundary)
========================================================================================
```

### Poset Dominance Lattice

Execution paths evaluate strictly under non-collapsible partial order dominance (`Φ: L -> E`):

`POSIX 40 (BREACH) ≻ POSIX 32 (REFUSAL) ≻ POSIX 30 (CORRUPT) ≻ POSIX 12 (PWC) ≻ POSIX 10 (FREEZE) ≻ POSIX 0 (PASS)`

- Continuous Gronwall reachability deficit (`h(x^) - M_stop^L(x^) < gamma`) maps strictly to `POSIX 32 (REFUSAL)`.
- Evaluation cycle watchdog expiration (`tau_eval > 10.00 ms` or NMI override at `11.99 ms`) maps to `POSIX 40 (BREACH)`.

## 3. Mathematical Formulation & Cyber-Physical Kinetics

### Stopping Barrier Functional Inclusive of Latch Buffer (`M_stop^L`)

Per Section 4 of `ARC-CAPSTONE-2026-SYNTH-01-REV19`, for a continuous plant state with velocity `v`, maximum deceleration `a_brake`, and bounded acceleration `a_max`, the minimum certified stopping functional `M_stop^L(v)` is:

```text
M_stop^L(v) = v * T_total + (1/2) * a_max * T_total^2 + ((v + a_max * T_total)^2) / (2 * a_brake) + d_latch
```

Where the mechanical deadband latch buffer displacement is bounded by:

```text
d_latch = (eps_v^2) / (2 * a_brake) + eps_v * tau_latch-lock
```

guaranteeing zero physical boundary breach during low-velocity latch pin insertion (`v <= eps_v`).

### Conserved Cyber-Physical Latency Budget (`T_total`)

The global actuation delay budget is strictly partitioned across hardware and software stages:

```text
T_total = tau_sense + tau_eval + tau_sync + tau_brake-engage <= 16.50 ms
```

- Sensor ingress acquisition: `tau_sense <= 1.50 ms`
- Discrete admission evaluation: `tau_eval <= 10.00 ms`
- Cross-domain bus sync: `tau_sync <= 1.20 ms`
- Mechanical brake pad travel: `tau_brake-engage <= 1.81 ms`
- Empirical sum: `14.51 ms <= 16.50 ms`, preserving `1.99 ms` of certified timing slack.

### Constructive Outward Rational Margin (`gamma ∈ Q`)

Under observation boundary timing budget `Δt_max = tau_override + tau_fsync`, sensor estimation error `eps_d`, and velocity estimation error `eps_v`, the discrete Gronwall residual `gamma` is formulated under ADR-009 and certified as:

```text
gamma = 2^(-p) * ceil(2^p * (eps_d + K_M^cert * eps_v)) ∈ Q
```

The continuous certificate is extracted offline as a rational dyadic constant `gamma ∈ Q` and injected directly into the freestanding runtime, eliminating online floating-point ODE solvers.

### Robust Runtime Admissibility Predicate

The discrete `#![no_std]` runtime evaluates intent admission without floating-point arithmetic:

```text
D_robust(a) = PERMIT, if [h(x^(t)) - M_stop^L(x^(t)) >= gamma] AND [tau_eval <= 10.00 ms]
              DENY,   otherwise
```

## 4. The Formal Verification Boundary

Per Section 6 of the Master Canonical Manifest, this repository adheres to strict epistemic demarcation:

- **The Reference Specification Layer (`ARC-CAPSTONE-2026-SYNTH-01-REV19`):** Pure continuous mathematics, Lie derivative barrier handoffs (`F_L' >= 0, B' >= 0, F_L ≡ B`), closed-form kinetic envelopes (`M_stop^L`), and certified timing bounds. Exhaustive and closed on paper.
- **The Conformance & Verification Evidence Package (`domain-projection-spec`):** Downstream implementation realization comprising machine-checked Coq proof objects, freestanding `#![no_std]` Rust kernels, Plonkish circuits (`G1`–`G6`), and HIL oscilloscope execution traces. Implementation conformance packages demonstrate realization without reopening the reference specification.
- **Manifest-Tracked Discovery & Edge Surfaces:** `AGENTS.md`, `llms.txt`, and `index.html` are tracked as normative artifacts in `MACHINEFIRST.md` for digest/mirror parity, while carrying zero proof or execution authority (`I3`). Non-normative expository/external surfaces include `README.md` and external LLM audit records.

## 5. Repository Structure

```text
domain-projection-spec/
├── .github/
│   └── workflows/
│       ├── lint-machinefirst.yml   # Manifest lint & mirror parity check
│       └── verify.yml              # Mechanized proof check & cargo verification
├── docs/
│   ├── SPECIFICATION.md            # Normative ARC-SPEC-2026-DPP-01 definition
│   └── adr/
│       ├── ADR-008.md              # Phase 7 Baseline Immutability
│       ├── ADR-009.md              # Robust Gronwall Margins (Specification Errata)
│       └── ADR-010.md              # Cyber-Physical Kinetic Envelope Harmonization (REV19)
├── proofs/
│   ├── _CoqProject                 # Coq project configuration
│   ├── Invariants.v                # Microarchitectural invariants & verified bounds
│   └── Projection.v                # Discrete projection mapping & capability proofs
├── runtime/
│   ├── Cargo.toml                  # Freestanding no_std manifest
│   └── src/
│       └── lib.rs                  # Kernel root, rational arithmetic & robust predicate
├── AGENTS.md                       # Machine-actionable agent governance instructions
├── CITATION.cff                    # Zenodo DOI bibliographic citation metadata
├── LICENSE-APACHE                  # Apache License 2.0
├── LICENSE-MIT                     # MIT License
├── MACHINEFIRST.md                 # Epistemic evidence map contract
├── MACHINEFIRST.sha256             # SHA-256 checksums for manifest artifacts
├── machinefirst.txt                # Byte-identical web mirror of MACHINEFIRST.md
├── README.md                       # Repository overview & verification harness
├── robots.txt                      # Crawler directive surface
├── SECURITY.md                     # Vulnerability reporting policy
├── sitemap.xml                     # Edge route index
└── validate_machinefirst.py        # Strict manifest & mirror validator
```

## 6. Architectural Decision Records (ADRs)

- **ADR-008 (Baseline Immutability & Domain Projection Isolation):** Formally enforces that Phase 7 (`A-77-DELTA-SHIELD-LOCKED`) remains frozen and untouched. Phase 8 acts as an additive, decoupled outer projection airlock.
- **ADR-009 (Robust Gronwall Margins for Continuous Boundaries):** Closed the continuous-to-discrete observation gap identified during external adversarial audit by deriving the discrete Bellman-Gronwall residual `gamma ∈ Q`, preserving the `#![no_std]` zero-float profile.
- **ADR-010 (Cyber-Physical Kinetic Envelope Harmonization & Capstone REV19 Alignment):** Standardizes the conserved 4-stage latency budget (`T_total <= 16.50 ms`, `tau_eval <= 10.00 ms`) and mechanical deadband latch functional (`M_stop^L` with `d_latch`), serving as the governing refinement over ADR-008 and ADR-009.

## 7. Verification & Build Harness

### Prerequisites

- Rust 1.80+ (Nightly for `#![no_std]` bare-metal targets)
- Coq 8.18.0 / Coquelicot
- `valgrind` / `cargo-call-stack` (for memory ceiling verification; primarily Linux/POSIX)

### 1. Build and Test Freestanding Rust Runtime

```bash
cd runtime
cargo test --release --all-targets
```

To verify the freestanding `#![no_std]` profile on bare-metal target `thumbv7em-none-eabihf`:

```bash
cargo build --target thumbv7em-none-eabihf --release --no-default-features
```

### 2. Verify Zero Heap Allocation & Stack Bounds

```bash
cargo test --test boundary_checks -- --nocapture
```

- Enforces `M_alloc == 0 bytes`.
- Enforces stack depth ceiling `S_max <= 4096 bytes`.

### 3. Compile and Check Formal Proofs

```bash
cd proofs
coq_makefile -f _CoqProject -o Makefile
make -j4
```

- Compiles `Invariants.v` and `Projection.v`.
- Verifies zero `Admitted.` statements and empty assumptions (`Print Assumptions ≡ ∅`).

### 4. Downstream Mechanized Refinement & Simulation Airlock

To guarantee zero operational drag (`C_ops = 0`) on this core specification repository while preserving continuous verification against upstream compiler toolchain churn, full-program translation validation and forward simulation proofs are decoupled into a dedicated downstream harness:

- **Downstream Refinement Repository:** `arcstone-refinement-harness` (`v0.1.0`)
- **Formal Translation Stack:** Charon (LLBC extraction) -> Aeneas (functional Coq translation) -> Coq 8.18.0.
- **Verified Simulation Invariants:**
  - One-Way Forward Simulation: Concrete defensive evaluation implies abstract specification passage (`RustImpl ⊑ CoqSpec`).
  - Fail-Closed Capability Tripping: Capability invalidity deterministically triggers mechanical stop refusal (`c.is_valid = false -> mechanical_stop_tripped = true`).
- **Proof Standard:** Hermetic container verification with zero admitted axioms (`Print Assumptions == ∅`).
- **Governing Monograph Reference:** `ARC-MONO-2026-REFINEMENT-01` (shares archival Zenodo record `10.5281/zenodo.24041851` with `ARC-SPEC-2026-DPP-01`; assign a distinct DOI if published as a standalone record).
- **Cryptographic Proof Receipt:** `docs/attestations/REFINEMENT-AUDIT-2026-V1.json` (`REFINEMENT-PROOF-CHAIN-CLOSED`)
- **Pinned Baseline Anchor:** Commit `d8d8d3870dd8b9f449b445645ec73ca5d0f02e60` (`tree_sha256`: `fcd08cc86d9802f64442ab7162abcf23678900fda692a2427902cbaf05abd3da`)

## 8. Machine Ingress & Semantic Anchors

- **Governing Capstone Authority:** `ARC-CAPSTONE-2026-SYNTH-01-REV19` (DOI: `10.5281/zenodo.24093739`)
- **Layer 0 Monograph Authority:** Domain Projection Paradigm (Zenodo DOI: `10.5281/zenodo.24041851`)
- **Machine Ingress Map:** `llms.txt`
- **Agent Precedence Rules:** `AGENTS.md`
- **Live Canonical Edge:** `https://paradigm.admissibilityscience.com`
- **Canonical Root Clearinghouse:** `https://admissibilityscience.com`
- **Downstream Refinement Airlock:** `arcstone-refinement-harness` (`v0.1.0`)

## 9. Citation

If using this formal specification, circuit arithmetization, or reference runtime in academic or industrial infrastructure, cite both the capstone specification and this realization repository:

```bibtex
@techreport{tuohy2026capstone,
  author      = {Jesse Tuohy},
  title       = {{The Mechanics of Admissibility: Deterministic Admission Control and Certified Reachability for Cyber-Physical Substrates}},
  institution = {Arcstone Adaptive Science Systems, Inc.},
  number      = {ARC-CAPSTONE-2026-SYNTH-01-REV19},
  year        = {2026},
  month       = nov,
  doi         = {10.5281/zenodo.24093739},
  url         = {[https://doi.org/10.5281/zenodo.24093739](https://doi.org/10.5281/zenodo.24093739)}
}

@software{tuohy2026domainprojection,
  author       = {Jesse Tuohy},
  title        = {{Domain Projection Paradigm: Mechanized Invariant Air-Locks and Discrete Reachability Margins}},
  month        = nov,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v0.1.0},
  doi          = {10.5281/zenodo.24041851},
  url          = {[https://doi.org/10.5281/zenodo.24041851](https://doi.org/10.5281/zenodo.24041851)}
}
```

## 10. License

Dual-licensed under either:

- Apache License, Version 2.0 (`LICENSE-APACHE`)
- MIT License (`LICENSE-MIT`)

at your option.

## v3.11 DOI & Edge Notes
- **Tag & DOI Parity:** Release `v0.1.0` remains pinned at `ed58675dde9acd82774ab7f2486670fe3985e57c` (no re-tag); verify `CITATION.cff` against `10.5281/zenodo.24093739` (capstone), `10.5281/zenodo.24041851` (monograph/shared refinement note), and `10.5281/zenodo.24119501` (treasury bind).
- **Edge Endpoint Note:** `paradigm.admissibilityscience.com` reflects the documented projection/edge surface; do not conflate it with live runtime actuation guarantees.
- **Lineage Firewall:** No `v1.4.6-EXEC`, `v1.4.7-EXEC`, `STRAT-DOC-*`, `691f041`, or `v0.1.0-canonical` references permitted.
