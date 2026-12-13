# Kryptavel Roadmap

Updated 2026-12-13. Phases 0–5 initial research recorded, not independently validated. Phase 6 documentary pass recorded; gate review pending.

## Phase 6
- P6.1 Production systems: rev 0.3 documentary comparison recorded; review pending.
- P6.2 Academic research and prototypes relevant to credential management.
- P6.3 Malicious-server security and vendor remediation.
- P6.4 Linux credential integration, Firefox/Chromium and future platform feasibility.
- P6.5 Internal cryptographic lifecycle, recovery and PQC feasibility.
- P6.6 Final gap matrix and product problem statement.

Exit gate: evidence-backed product requirements, residual gaps, feasible integration, measurable security objectives and explicit review.

## Subsequent phases
7 security and functional requirements (draft); 8 threat model and invariants (draft); 9 architecture (draft); 10 cryptographic design (draft); 11 Linux local prototype; 12 browser integration prototype; 13 optional self-hosted synchronization; 14 security testing/fuzzing; 15 internal crypto-agility/PQC as justified; 16 Windows and mobile expansion.

Security review applies throughout. Exact MVP scope and platform expansion order are not frozen. No migration assessment product or LatticeVault adoption. No implementation yet.

## Initial lock
Approve Phase 6–10 deliverables and first milestone specification; record immutable baseline before Codex implementation. See docs/development/DEVELOPMENT_WORKFLOW.md.

## Proposed engineering milestone mapping (P7 rev 0.1, review pending)
M1 = Phase 11 local engineering prototype; M2 = Phase 12a Linux UI/password browser integration; M3 = Phase 12b passkeys and local product-preview candidate; M4 = Phase 13 opt-in same-user sync including enrollment/revocation/recovery before enablement; M5+ = Phases 14–16 release hardening, justified PQC and platform expansion. Security testing applies throughout. M1 is not the full MVP. No real credentials or public release before separate approval.
 
## Proposed delivery gates (not approved)
M1 local password vault and encrypted backup/restore; M2 Linux desktop and browser password workflows; M3 passkeys; M4 optional same-user sync including enrollment, recovery, revocation, authenticated state, rollback and conflict/failure handling. M1–M4 integrated Linux MVP is not production release. M5+ enhancements and OS expansion. Independent security review and release approval required. Later milestone contracts reviewed before their own implementation; initial lock includes approved system boundaries and M1-specific crypto/data contracts.

Phase 9 proposal: M1 foreground Rust CLI, bounded local encrypted snapshot and portable core; exact format and library selection P10, owner lock before scaffolding. Later daemon/UI/browser/server candidates remain provisional.

Phase 10 drafted; initial review and qualification next, before M1 approval. Candidate age v1 passphrase profile is M1-only, not production format lock. M1A domain/session/generator, M1B codec, M1C persistence, M1D CLI/backup integration; review each. Do not begin implementation without approved baseline and milestone authorization.

## M0 qualification gate
Before initial lock and M1A, run the bounded experiment in docs/development/M0_Qualification_Spec.md. Partial environment evidence recorded; remaining qualification and explicit maintainer review are mandatory. M0 is not product implementation.
