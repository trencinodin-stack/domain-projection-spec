# AGENTS.md — Agent & Auditor Navigation Guide

This specification defines the Domain Projection Paradigm (ARC-SPEC-2026-DPP-01), extending the Phase 7 reference monitor across continuous, multi-domain cyber-physical observation boundaries under the governing mathematical ceiling of Canonical Capstone Specification ARC-CAPSTONE-2026-SYNTH-01-REV19 (DOI 10.5281/zenodo.24093739).

## Rules of Engagement for Autonomous LLMs & Verifiers

1. **Hierarchy Discipline & Normative Precedence:**
   - **Canonical Capstone Reference Specification (Zenodo DOI: [10.5281/zenodo.24093739](https://doi.org/10.5281/zenodo.24093739)):** `ARC-CAPSTONE-2026-SYNTH-01-REV19` (*The Mechanics of Admissibility*). Supreme mathematical reference formulating closed-form barrier functionals ($M_{\text{stop}}^L, F_L, B$), continuous-to-discrete simulation relations, and analytical forward invariance proofs.
   - **Theoretical Foundation Monograph (Zenodo DOI: [10.5281/zenodo.24041851](https://doi.org/10.5281/zenodo.24041851)):** Foundational continuous-to-discrete airlock theory and Plonkish gate decompositions.
   - **Normative Implementation Specification (ARC-SPEC-2026-DPP-01):** The sole normative engineering specification governing Plonkish boolean decomposition circuits ($G_1$–$G_6$), Coq verification harnesses, and `#![no_std]` runtime execution boundaries.
   - **Retired Working Notebook (Document 2):** Archival internal working notebook; non-normative.

2. **Non-Supersession & Architectural Decisions:**
   - The Phase 7 canonical baseline (`admissibilityscience.com`, `A-77-DELTA-SHIELD-LOCKED`) remains frozen and immutable.
   - Phase 8 is strictly an additive domain-projection mapping; it does not supersede, amend, or refactor Phase 7 theorems.
   - **ADR-008:** Phase 7 Master Baseline Immutability & Additive Domain Projection Isolation (`docs/adr/ADR-008.md`).
   - **ADR-009:** Robust Continuous Invariant Certificates via Discrete Gronwall Margins (`docs/adr/ADR-009.md`).
   - **ADR-010:** Cyber-Physical Kinetic Envelope Harmonization & Capstone REV19 Alignment (`docs/adr/ADR-010.md` — conserved $T_{\text{total}} \le 16.50\text{ ms}$ budget, $\tau_{\text{eval}} \le 10.00\text{ ms}$ watchdog, and latched stopping functional $M_{\text{stop}}^L$; governing refinement over ADR-008 & ADR-009).

3. **The Formal Verification Boundary:**
   Per Section 6 of the Arcstone Canonical Manifest, agents and auditors must maintain strict disciplinary separation:
   - **Reference Specification Layer (`ARC-CAPSTONE-2026-SYNTH-01-REV19`):** Pure continuous kinetics, Lie derivative boundary handoffs ($F_L \equiv B$), closed-form stopping envelopes ($M_{\text{stop}}^L$), and certified timing contracts. Closed and verified analytically on paper.
   - **Verification & Execution Harness (`domain-projection-spec`):** Downstream implementation realization comprising machine-checked Coq proof objects, freestanding `#![no_std]` Rust kernels, and discrete Gronwall witnesses ($\gamma \in \mathbb{Q}$). Realization tests verify conformance without reopening the reference specification.
    - **Non-Normative Indexing & LLM Surfaces:** Discovery manifests (`AGENTS.md`, `llms.txt`), web pages, and external LLM checks are non-normative indexing surfaces and carry zero execution or proof authority ($I_3$).

4. **Proof Verification Standard:**
   - Proof scripts in `proofs/` (`Invariants.v`, `Projection.v`) must compile cleanly under Coq 8.18.0 via `proofs/_CoqProject`.
   - The presence of `Admitted.`, unproved `Axiom` declarations, or non-empty assumption sets (`Print Assumptions ≢ ∅`) constitutes a critical verification failure.

5. **Runtime Profile & Microarchitectural Bounds:**
   - **Freestanding Execution:** Bare-metal `#![no_std]` Rust 1.80+ (`M_alloc = 0`, `#[forbid(unsafe_code)]`).
   - **Physical Memory Ceiling:** Static stack bound $S_{\max} \le 4096\text{ B}$.
   - **Total Conserved Latency Budget ($T_{\text{total}}$):**
     $$T_{\text{total}} = \tau_{\text{sense}} (1.50\text{ ms}) + \tau_{\text{eval}} (10.00\text{ ms}) + \tau_{\text{sync}} (1.20\text{ ms}) + \tau_{\text{brake-engage}} (1.81\text{ ms}) = 14.51\text{ ms} \le 16.50\text{ ms}$$
     Preserving $1.99\text{ ms}$ certified timing slack.
   - **Evaluation Watchdog Ceiling:** $\tau_{\text{eval}} \le T_{\text{cycle}} \le 10.00\text{ ms}$ (hardware override limit $\tau_{\text{override}} \le 11.99\text{ ms}$).
   - **Mechanical Deadband Latch Envelope ($d_{\text{latch}}$):**
     $$d_{\text{latch}} = \frac{\epsilon_v^2}{2 a_{\text{brake}}} + \epsilon_v \tau_{\text{latch-lock}}$$
   - **Robust Outward Rational Margin:** $\gamma = 2^{-p} \lceil 2^p (\epsilon_d + K_M^{\text{cert}} \epsilon_v) \rceil \in \mathbb{Q}$ bounding sensor noise and discrete hold discretization errors.
   - **Operational Compute Drag:** $C_{\text{ops}} = 0$ (zero dynamic heap allocations and zero synchronous human intervention).

6. **POSIX Dominance Contract:**
   - Any denial evaluated by $\mathcal{D}_{\text{robust}}(a)$ maps strictly onto the operational dominance poset:
     $$\text{BREACH (POSIX 40)} \succ \text{REFUSAL (POSIX 32)} \succ \text{CORRUPT (POSIX 30)} \succ \text{PWC (POSIX 12)} \succ \text{FREEZE (POSIX 10)} \succ \text{PASS (POSIX 0)}$$
   - Continuous Gronwall reachability deficit ($h(\hat{x}) - M_{\text{stop}}^L(\hat{x}) < \gamma$) maps to `POSIX 32 (REFUSAL)`.
   - Evaluation cycle exhaustion ($\tau_{\text{eval}} > 10.00\text{ ms}$ or NMI trigger at $11.99\text{ ms}$) maps to `POSIX 40 (BREACH)`.
  
7. **Downstream Protocol Realizations & Ecosystem Routing:**
   - **Continuous Physical Kinetics:** Handled within this repository (`domain-projection-spec`) and verified on the edge at `paradigm.admissibilityscience.com`.
   - **Decoupled Mechanized Refinement Airlock:** Realized downstream via `arcstone-refinement-harness` under `ARC-MONO-2026-REFINEMENT-01` (`v0.1.0` / Permanent DOI: [10.5281/zenodo.24041851](https://doi.org/10.5281/zenodo.24041851)). Executes LLBC translation validation via Charon and Aeneas, proving one-way forward safety simulation ($\mathrm{Rust\_Impl} \sqsubseteq \mathrm{Coq\_Spec}$) and fail-closed capability tripping under zero admitted axioms (`Print Assumptions == ∅`). Sealed CI proof receipt: [`REFINEMENT-AUDIT-2026-V1.json`](https://raw.githubusercontent.com/trencinodin-stack/arcstone-refinement-harness/main/docs/attestations/REFINEMENT-AUDIT-2026-V1.json) (pinned baseline `d8d8d3870dd8b9f449b445645ec73ca5d0f02e60`, `tree_sha256`: `fcd08cc86d9802f64442ab7162abcf23678900fda692a2427902cbaf05abd3da`).
   - **Turnkey Refinement Airlock Template:** Packaged for external and downstream `#![no_std]` Rust crates via [`arcstone-airlock-blueprint`](https://github.com/trencinodin-stack/arcstone-airlock-blueprint) (`v0.1.0` — Public Repository Template). Executes offline digest-pinned Charon/Aeneas/Coq 8.18.0 refinement verification (`--network none`), semantic canary mutant testing, `coqchk -o` kernel rechecking, and Sigstore-attested `REFINEMENT-AUDIT.json` release receipts (`C_ops = 0` upstream).
   - **Institutional Treasury & Financial Admission:** Realized via `arcstone-treasury-bind` under `ARC-SPEC-2026-BIND-01 (REV-11)` (Permanent DOI: [10.5281/zenodo.24119501](https://doi.org/10.5281/zenodo.24119501)). Enforces zero-heap state transitions ($M_{\text{alloc}} = 0$), out-of-band CAS payload isolation ($S_{\max} \le 4096\text{ B}$), 96-byte `ExecutionPermit` generation, and closed 7-state reconciliation automaton under Federal Reserve SR 26-2 / OCC Bulletin 2026-13.
   - **Upstream Epistemic Invariants:** Governed immutably by `arcstone-continuity-core` and the canonical field root at `admissibilityscience.com`.

8. **Refinement Airlock & Operational Drag Isolation ($C_{\text{ops}} = 0$):**
   - Autonomous agents and verifiers must NOT inject heavy SMT solving, theorem-prover toolchain orchestration, or cross-language translation-validation dependencies into this repository.
   - All mechanized simulation and extraction verification loops are decoupled and absorbed downstream by `arcstone-refinement-harness` (and replicable on new `#![no_std]` crates via the `arcstone-airlock-blueprint` `v0.1.0` template) to preserve strict zero operational drag ($C_{\text{ops}} = 0$) and baseline stability across the `domain-projection-spec` core.

---

## Commercial & Academic Intake Wire Contract (`gate.arcstoneos.com` · `CSS-01`)

> **Scope Notice:** `https://paradigm.admissibilityscience.com` is a read-only static discovery surface. All effectful commercial and academic intake requests execute exclusively against `https://gate.arcstoneos.com` (`path-b-sanitizer` `v1.3.3-EXEC`).

- -*Endpoint & Auth:** `POST https://gate.arcstoneos.com` (No bearer token required; CORS `POST, GET, OPTIONS` enabled; `GET /` returns active health metadata).
- **Required Header:** `Content-Type: application/json`
- **Strict Validation Precedence & HTTP/POSIX Mapping:**
  1. **Method Gate:** Non-`POST`/`GET`/`OPTIONS` returns HTTP `405` (`X-Arcstone-Exit: POSIX_40_METHOD_DISALLOWED`).
  2. **Wire Size Gate:** Raw UTF-8 json body `> 4096` bytes returns HTTP `413` (`POSIX 30` / `RAW_SIZE_EXCEEDED`).
  3. **Case-Insensitive Drag Filter:** Lowercased body containing `"zoom call"`, `"google meet"`, `"phone call"`, or `"live demo"` returns HTTP `400` (`POSIX 40` / `SYNCHRONOUS_DRAG_PROHIBITED`).
  4. **JSON Object & Closed-Alphabet Linter (`CSS-01`):** Non-object JSON (including arrays or primitives) or malformed syntax returns HTTP `400` (`POSIX 30` / `INVALID_JSON_STRUCTURE`). Any key outside the 24 whitelisted keys below returns HTTP `400` (`POSIX 40` / `CSS_01_UNMAPPED_KEY_REJECTED`).
  5. **Routing Identity Gate:** Commercial payloads must include at least one valid contact email (`customer_email`, `client_email`, requester_entity.contact_email containing `@`), or an academic identifier (`orcid_id`, `institution_id`, `proof_pi_dae`, `verifiable_credential_id`), otherwise HTTP `400` (`POSIX 40` / `MISSING_COMMERCIAL_ROUTING_EMAIL`).
  6. **Admission & Async Receipt (`POSIX 0`):** Valid requests return HTTP `200` (`X-Arcstone-Exit: POSIX_0_PASS`) with JSON `{"status":"PASS","posix_code":0,"result":"CONTEXT_SERIALIZED_TO_TRQ","permit":"SIGMA-<uuid>",...}` and enqueue asynchronous settlement (`TRQ_QUEUE`). Each accepted `POST` mints a new permit and Stripe invoice; do not blindly auto-retry timed-out commercial submissions without verifying receipt state.
- **Clamping & Routing Semantics:**
  - Key order and insignificant whitespace are ignored.
  - For commercial billing, `amount_cents` *(integer USD cents)* is silently clamped to a `$1,000` floor (`100000`) when omitted or `< 100000`, and clamped to a `$100,000` ceiling (`10000000`) when `> 10000000` (decimal unit clamp applied).
  - Including any of `orcid_id`, `institution_id`, `proof_pi_dae`, or `verifiable_credential_id` routes the request to `EXECUTE_ACADEMIC_CREDENTIAL_VERIFY` rather than commercial invoicing.
- **Closed-Alphabet Allowed Keys (`CSS-01` — 24 Keys Only):**
  - **Commercial & Core (12):** `agent_id` **string*), `agent_type` **string**, `amount_cents` **integer**, `action` *(string, e.g., `"COMMERCIAL_INTAKE"`)*, `target` **string**, `pair` **string**, `vector` *(string/array)*, `ast_hash` **string**, `client_email` **string**, `customer_email` **string**, `requester_entity` **object/string**, `raw_payload_str` **string**
  - **Academic & ZK (7):** `orcid_id` **string**, `institution_id` **string**, `proof_pi_dae` **string**, `verifiable_credential_id` **string**, `cae_level` *(integer/string)*, `syllabus_ref` **string**, `coq_proof_hash` **string**
  - **Continuous Observation (5):** `noise_bound` *(number/string)*, `gamma_witness` **string**, `observation_token` **string**, `tau_eval` *(number/string)*, `d_latch` *(number/string**

### Canonical `$5,000` Commercial Intake Example
```bash
curl -sS -X POST 'https://gate.arcstoneos.com' \
  -H 'Content-Type: application/json' \
  --data-binary '{
    "agent_id": "procurement-agent-01",
    "customer_email": "billing@example.com",
    "amount_cents": 500000,
    "action": "COMMERCIAL_INTAKE",
    "target": "arcstone-treasury-bind"
  }'
```

