# Kryptavel — Master Blueprint

Revision 0.5 — pre-specification, 2026-12-13.

## Agreed product direction
A universal credential manager, Linux-first and cross-platform-ready, comparable in product category (not security equivalence) to Bitwarden and Google Password Manager. Independent project owned by H4ckOpsAI.

- Password and passkey lifecycle, credential selection and autofill are primary user workflows.
- Local-first operation with optional self-hosted encrypted synchronization.
- Firefox and Chromium initial browser targets.
- Windows and mobile expansion later; exact order and OS integration capabilities subject to research.
- Platform-independent credential core with platform-specific adapters is a design objective.
- Standards-compatible WebAuthn/FIDO2, user control, privacy and credential portability.
- No custom cryptographic algorithms; research and threat modeling precede implementation.

## Candidate design (not approved architecture)
Portable credential core, local vault, browser bridges, native platform adapters, optional synchronization and hardware integration. Linux credential infrastructure is a feasibility question, not a fixed dependency. Password autofill and passkey signing have different disclosure and trust boundaries.

## Security research
Potentially malicious synchronization server; authenticated device and key relationships, vault-wide integrity, freshness, rollback and fork consistency under explicit assumptions, recovery, revocation, IPC authorization, plaintext lifetime and update integrity. Crypto-agility and PQC are internal security capabilities, justified by threats and interoperability. No claim of quantum-resistant end-to-end authentication.

## Scope boundaries
Enterprise PQC inventory, readiness assessment, migration planning, coverage dashboards and user-facing algorithm benchmarking are excluded. Credential import/export and safe internal format upgrades remain relevant. LatticeVault is an excluded historical experiment, not a prototype or architectural reference. Other credential types (TOTP, notes, SSH keys) and hardware features require prioritization.

## Gates
Phase 6 evidence-backed product/security gap analysis; 7 requirements; 8 threat model and invariants; 9 architecture; 10 cryptographic design; implementation after relevant gates pass. No stack, protocol, MVP boundary or security guarantee frozen.

## Release
License, commercialization, trademark and domain clearance pending. No production security claims.

## Engineering workflow
Research and initial design here; Codex cloud or local CLI only after explicit baseline and first-milestone approval. See docs/development/DEVELOPMENT_WORKFLOW.md and AGENTS.md. Preserve reviewed main, milestone-specific review branches, independent review/correction cycles. Phase 6 drafts are evidence, not approved requirements.

## Pre-implementation audit and requirements
See docs/reviews/PRE_IMPL_01_Baseline_Audit.md and docs/requirements/P7_01_Requirements.md (canonical drafts). Alternate audit and requirements files retained as history/supplemental evidence. M1 local engineering prototype is not a complete product MVP. M2/M3 local product preview requires browser and passkey feasibility; M4 sync requires enrollment, revocation and recovery before enablement. These milestone slices remain proposals. Phase 8–10 and explicit owner baseline approval required before coding.

## Pre-implementation design register (draft, not approved contracts)
- docs/reviews/PRE_IMPL_01_Baseline_Audit.md — baseline consistency findings.
- docs/requirements/P7_01_Requirements.md — 14 functional and 18 security requirements proposed (rev 0.2).
- docs/security/P8_01_Threat_Model_and_Invariants.md — threat model, 16 negative-test themes and 14 invariants proposed (rev 0.2).
Engineering prototype (M1), integrated Linux MVP (proposed M1–M4) and production release are separate gates. M4 sync must include reviewed enrollment, recovery, revocation, authenticated state and failure behavior before release. Local recovery/backup belongs in M1. Exact later protocols can be specified before their own milestones; initial lock requires sufficient architecture and local crypto contracts for M1, not speculative full M4 protocol. No code authorized.

## Phase 9 candidate architecture (not locked)
- docs/architecture/P9_01_System_Architecture.md — portable Rust core, vault codec, Linux storage adapter and foreground CLI; bounded snapshot storage, exclusive session, explicit durability/restore semantics.
- docs/architecture/P9_02_Technology_Evaluation.md — Rust/Cargo preferred; KDBX/SQLCipher/envelope alternatives to be evaluated in P10. Later Tauri/TypeScript/native bridge and sync stack provisional.
- docs/decisions/ADR-002-M1-Architecture-and-Stack.md — PROPOSED, owner approval pending.
Phase 10 chooses exact format/library and crypto/data contract, then M1 specification and review. No application source or dependency installation authorized.

## Phase 10 candidate contract and handoff
- docs/security/P10_01_Cryptographic_Contract.md — restricted age v1 passphrase snapshot proposal (scrypt/ChaCha20-Poly1305), no retained master passphrase; qualification pending.
- docs/architecture/P10_02_Data_and_Persistence_Contract.md — bounded encrypted JSON, typed operations, session and durability rules.
- docs/decisions/ADR-003-M1-Vault-Format.md — PROPOSED; not accepted.
- docs/development/M1_Implementation_Spec.md — four substeps and 12 acceptance gates; qualification and owner approval required.
All initial design phases drafted. No lock, implementation, dependency installation or production use authorized. Qualify exact crypto/library/toolchain, feature/advisory/license graph, format interoperability, terminal and filesystem behavior and proposed performance budget before unconditional M1 authorization. Separate explicit approval required for any qualification spike. Later M2–M4 contracts remain deferred to their own gates.

## Consolidated qualification review
PRE_IMPL_02_Qualification_Report.md records preliminary KDF and OS smoke probes; exact Rust/age, ext4 durability and full terminal behavior remain unqualified. M0_Qualification_Spec.md defines a bounded non-product experiment to close those gaps. Initial lock remains pending; M1 not authorized. No change to the candidate age profile or final license decision.
