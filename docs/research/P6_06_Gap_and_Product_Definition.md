# P6.6 — Product gap synthesis and scope proposal
Date: 2026-12-13 | Rev 0.1 | Review candidate; Phase 6 gate NOT passed.
Sources: P6.1–P6.5 documentary drafts and ADR-001. No claim of novelty, competitor weakness today, or tested implementation.

## Product problem
Users who want independent control of passwords and passkeys need usable local credential management and browser integration, with optional self-hosted synchronization and future OS adapters. Existing tools address substantial portions of this problem. Kryptavel aims to combine them with clearly documented security boundaries; demand and differentiation remain hypotheses.

| ID | Evidence and overlap | Candidate product objective | Validation |
|---|---|---|---|
| G01 | KeePassXC documents local vault + browser/passkeys; LocalKey claims overlapping functionality, not independently verified | Writable local vault without account | Offline lifecycle tests |
| G02 | Bitwarden offers self-hosting but documents read-only offline use; KeePassXC has external sync | Optional same-user encrypted synchronization with local write capability | Offline edits, reconnect, conflict handling |
| G03 | Native messaging established; experimental Linux Credential portal | Linux browser interoperability without requiring experimental portal | Two-browser synthetic RP and package matrix |
| G04 | Windows, Android and Apple have documented provider APIs | Platform adapters around portable core | Later separate platform proofs |
| G05 | Malicious-server papers; vendor fixes and authenticated trust approaches exist | Explicit integrity, enrollment, rollback and recovery guarantees | P6.3 negative tests; independent review |
| G06 | FIDO CXF/CXP, provider-specific transfer support | Credential portability and clear unsupported item handling | Round trip on synthetic fixtures |
| G07 | Usability studies demonstrate onboarding and autofill friction | Minimal clear flows, safe defaults and actionable errors | Task completion and negative UX tests |

No individual gap is established as unaddressed in the market. LocalKey and Fenko Vault added to comparative evidence; detailed source/code audit pending. Prioritize measurable benefits over claims of first PQ manager.

## Proposed scope slices (not approved MVP)
M1: local single-user password vault, create/unlock/lock, CRUD, generator, encrypted backup/restore, no account; minimal CLI or desktop surface subject to design.
M2: native Linux desktop and Firefox/Chromium password integration with origin checks and user consent.
M3: passkey registration/authentication and standards-compatible fallback; keep private key inside trusted core.
M4: optional self-hosted same-user sync; enrollment, revocation, recovery and known-state rollback detection are prerequisites before user enablement.
M5+: import/export interoperability improvements, optional system provider, sandbox support, Windows/mobile. Exact ordering and baseline feature requirements to be approved in Phase 7. Enterprise sharing, admin recovery, arbitrary secrets/SSH, PQC suite dashboards out of initial scope. Internal crypto-agility planned from design, PQ mechanisms conditional.

## Phase 6 gate
All six subphase documents now drafted; documentary research pass recorded, not locked. Before approval: validate key primary sources and links, full-paper priority reads, pin relevant baseline versions, distinguish unverified evidence from absent features, agree problem/scope and move implementation-only unknowns into bounded spikes. No requirement to audit every competitor before prototyping, but unresolved critical protocol questions must block production features. Phase 7–10 must produce approved requirements, threat model, architecture, crypto contract and first milestone acceptance criteria before Codex writes product code.

## Audit 01 addendum
M1 is an engineering prototype; M2/M3 local product-preview candidate; M4 sync-capable product candidate; release requires a separate approval gate. See docs/development/PRE_IMPLEMENTATION_AUDIT_01.md and docs/requirements/P7_Functional_and_Security_Requirements.md. No gate passed.
