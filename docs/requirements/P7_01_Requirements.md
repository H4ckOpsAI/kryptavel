# Phase 7 — Functional and security requirements

Date: 2026-12-13 | Revision 0.2 | PROPOSED — not locked

Authority: ADR-001, MASTER_BLUEPRINT.md. Evidence: P6.1–P6.6, PRE-IMPL-01. Requirement language expresses candidate obligations for review, not implemented functionality.

## Product and release boundaries
Initial audience: Linux users seeking user-controlled passwords and passkeys (market hypothesis). Local-first means a fresh install can create, unlock and edit a vault without account/network. Optional self-hosted sync must not be needed for local operation. Linux desktop + Firefox/Chromium initial; Windows/mobile later, native OS integration subject to feasibility. Portable core objective. Product experience independent of cryptographic algorithm jargon.

M1 = local password vault engineering slice (synthetic data only); M2 = desktop/browser password integration; M3 = passkey support; M4 = optional same-user synchronization with all prerequisite security controls, no public sync release before they pass. Integrated Linux MVP target = M1–M4 reviewed together; exact deliverable boundary subject to owner approval. M5+ = enhanced transfer, optional OS provider, sandbox packaging, Windows/mobile. No production release solely because MVP tests pass. Enterprise sharing/admin recovery, arbitrary SSH/TOTP/notes scope, and PQC dashboards excluded from initial MVP unless separately approved. Crypto-agility internal; PQ algorithms conditional.

## Functional requirements and candidate acceptance criteria
| ID | Requirement | Gate | Acceptance evidence |
|---|---|---|---|
| FR-01 | Create/open local vault with no account or network | M1 | Fresh environment with network disabled; create, restart, unlock |
| FR-02 | Lock/unlock with user-held secret; wrong secret fails | M1 | Wrong password, locked state and repeated lock/unlock tests |
| FR-03 | Password records CRUD with stable identity and searchable title/account/site | M1 | Synthetic create/edit/delete, duplicate titles, restart persistence |
| FR-04 | Password generator using approved CSPRNG; configurable bounded policy | M1 | Length/charset/constraint tests, invalid policy rejected; review RNG use |
| FR-05 | Encrypted backup and explicit restore; no silent overwrite | M1 | Valid restore, wrong key/corrupt file, interruption; preserve original |
| FR-06 | Linux desktop workflow: unlock, find, create/edit, lock | M2 | Scripted user workflow on pinned desktop environment |
| FR-07 | Firefox and Chromium save/update/select/fill on supported sites | M2 | Controlled HTTPS forms on both browsers; no silent unrelated fill |
| FR-08 | Passkey registration/authentication and discoverable credential selection where supported | M3 | Controlled relying party, supported algorithms, user verification, cancellation/fallback |
| FR-09 | Credential portability: explicitly scoped password import/export, report unsupported fields | M2 or M3, owner review | Round trip fixture, duplicate handling, plaintext export confirmation, no silent loss |
| FR-10 | Optional server opt-in/offline edit and reconnect with deterministic conflict policy | M4 | Network failure, parallel edits, conflict/delete preservation; server never required locally |
| FR-11 | Explicit trusted device enrollment, revoke and recovery | M4 prerequisite | Lost-device, unauthorized enrollment, revoked-device and account-reset cases |
| FR-12 | Clear lock/sync/error/recovery status without exposing secrets | M1–M4 | UX walkthrough and sanitized logs; errors do not falsely assert safety |
| FR-13 | Standards-based credential exchange including supported passkeys | M5+ or earlier approved slice | CXF/CXP conformance, non-exportable exclusions, user authorization |
| FR-14 | Future platform adapter boundary | M1 design; later implementations | Core tests independent of GUI/IPC and OS-specific APIs; later platform tests |

## Security and quality requirements
| ID | Requirement | Gate | Candidate test / review |
|---|---|---|---|
| SR-01 | Authenticate encrypted vault content and security-critical metadata; no plaintext secrets at rest | M1 | Corrupt/transplant/truncate fixture; reject before use; storage inspection and crypto review |
| SR-02 | Approved password KDF with per-vault salt, bounded parameters and version policy | M1 | Known vectors, resource bounds, weak/unsupported parameter rejection; benchmarks |
| SR-03 | Key separation, nonce safety, randomness and explicit lifecycle | M1 | Crypto contract review and known vectors; tests across repeated writes and restore; no bespoke primitive |
| SR-04 | Crash-consistent writes; preserve prior valid state before replacement; explicitly report indeterminate durability after replacement | M1 | Fault injection at persistence boundaries; exclusive writer and safe paths; reopen/authenticate after uncertain outcome |
| SR-05 | Minimize plaintext/key lifetime; explicit lock and inactivity policy invalidate authorization; clear owned buffers best-effort | M1–M4 | Lock race, no secret logs/argv/environment/default stdout; runtime limitations documented |
| SR-06 | Bounded untrusted parsing, fail-closed unsupported formats and authenticated version policy | M1 | Malformed/oversized fixture, fuzzing, downgrade rejection |
| SR-07 | Least privilege; authenticated local IPC and operation-scoped authorization | M2 | Spoofed caller, stale session, malformed request and lock tests; same-user malware limits explicit |
| SR-08 | Bind browser request to trusted tab/frame/origin and intended credential; consent policy | M2 | Foreign origin, navigation race, iframe, stale request and ambiguous origin tests |
| SR-09 | Passkey keys not disclosed during signing; validate supported WebAuthn semantics | M3 | RP mismatch, unsupported algorithm, UV/UP, cancellation; authorized transfer separate |
| SR-10 | Recovery not an implicit server/account-reset decryption bypass | M1/M4 | Backup restore with authorized secret; lost-all-secrets behavior; reset cannot decrypt vault |
| SR-11 | Malicious sync server cannot decrypt or authorize arbitrary device under stated assumptions | M4 | MS-01–04; protocol review, unauthorized enrollment, substituted metadata |
| SR-12 | Detect known-state rollback and define conditional fork detection | M4 | MS-05/06; trusted checkpoint and restore/bootstrap tests; no global freshness claim |
| SR-13 | Revocation restricts future protected state; no recall of previously known secrets | M4 | MS-07/08; revoked device and transition tests |
| SR-14 | Sync failure preserves local valid state and unsynced changes | M4 | MS-09; timeout/drop/corruption/concurrency |
| SR-15 | Dependency and release integrity; synthetic fixtures, no credentials in repo | M1–release | Lockfiles, provenance policy, secret scanning and security review; MS-10 |
| SR-16 | Safe import/export and backup handling | M1/M2/M5 | Bounded parser, explicit authorization, no silent loss; no physical secure-deletion claim |
| SR-17 | Portable core with minimal platform-specific trusted code | M1 design | Dependency review; OS boundary interfaces; no premature universal abstraction |
| SR-18 | Internal versioned crypto-agility without silent downgrade | M1 design/M4 | Format evolution contract, invalid algorithm/version rejection, migration fault tests when supported |

## Non-goals and explicit limitations
No unhackable/zero-knowledge/PQ-safe claim without precise proven properties. Full unlocked endpoint compromise outside guaranteed confidentiality. Password delivered to authorized web origin may be read by that page. Local file rollback cannot universally be detected without independent trustworthy state; encryption alone does not prove freshness. Revocation does not erase secrets already obtained. Server denial of service cannot be prevented by crypto. No arbitrary website automation, enterprise access management or OS-wide provider promise until feasibility established. No recovery if all required user-held secrets are lost unless separately designed mechanism exists.

## Traceability and validation
G01 -> FR-01–05, SR-01–06; G02 -> FR-10–11, SR-10–14; G03 -> FR-06–08, SR-07–09; G04 -> FR-14/SR-17; G05 -> SR-01–15,18; G06 -> FR-09,13/SR-16; G07 -> FR-06,07,12. P6.3 MS requirements mapped above. All tests proposed; zero executed. Phase 8 specifies attacker assumptions/invariants; Phase 9 defines components, contracts and stack decision; Phase 10 defines crypto format and validation. Before M1 authorization assign final test IDs and exact commands, target OS, benchmark limits and failure behavior. No implementation permitted.

## Open decisions for review
Local-first UI (CLI harness vs desktop first), master unlock and recovery semantics, vault file vs database, supported record fields and URL matching, exact threat scope, native browser packages, language/library selection, import timing, sync protocol and fork policy, license, release and audit gates. Quantitative performance budgets after target hardware/benchmark plan. Must resolve security-critical M1 decisions before lock; defer later platform and sync-specific choices to approved milestone specifications without weakening first-slice guarantees.

## Revision 0.2 reconciliation
This is the canonical candidate requirements register; P7_Functional_and_Security_Requirements.md is a historical alternate draft with different IDs. P9_01 and ADR-002 propose safe local directory/ownership/permission, stable lock, no-clobber create and restore-to-new-path semantics. SR-04 and SR-16 include these obligations. After atomic replacement but before directory durability confirmation, prior state cannot be guaranteed; report COMMIT_UNCERTAIN, stop writes and authenticate actual state on reopening. Explicit old authenticated backup restoration does not establish freshness. Accessibility and actionable errors retained in FR-06/12. No plaintext export in M1; explicit terminal reveal only, with residual screen/scrollback risk. No approval or implementation authorization implied.
