# Historical Phase 7 alternate draft — superseded for design traceability
Date: 2026-12-13 | Rev 0.1 | PROPOSED / review pending
Authority: ADR-001 and MASTER_BLUEPRINT.md. Sources: Phase 6 evidence and audit 01. No code authorized. Requirements are candidate contracts; MUST below means proposed normative requirement for the stated stage, not an approved baseline.

## Product boundaries
Personal/single-user first. Linux-first, Firefox and Chromium. Passwords and passkeys are primary. Fully writable local vault without account; optional self-hosted same-user synchronization. Windows/mobile later. No enterprise administration, sharing, universal system-wide provider, PQ dashboard, TOTP/SSH/secure notes or mandatory cloud in initial scope. No security parity/novelty claim.

## Stage definitions and roadmap mapping
| Stage | Roadmap | Outcome |
|---|---|---|
| M1 | Phase 11 | Local engineering prototype; synthetic data only; minimal CLI test surface proposed |
| M2 | Phase 12a | Native Linux UI and password browser integration; bounded browser feasibility test first |
| M3 | Phase 12b | Passkey registration/use; local credential manager product-preview candidate, synthetic until release gate |
| M4 | Phase 13 | Optional same-user sync including enrollment, revocation and recovery BEFORE enablement |
| M5+ | Phases 14–16 | Release hardening, supported transfer enhancements, crypto-agility/PQC as justified, Windows/mobile adapters |
Security tests and format agility begin in M1 and recur every stage. Phase 14 is dedicated hardening, not first security testing. No release merely because M3/M4 passes engineering tests; separate independent security review and release approval.

## Functional requirements
| ID | Target | Candidate MUST | Acceptance evidence |
|---|---|---|---|
| FR-01 | M1 | Create/open local vault without network or account | AT-01 network-disabled create, unlock, edit, restart |
| FR-02 | M1 | Create/read/update/delete password records; stable IDs and explicit duplicate behavior | AT-02 round trip, edit, deletion, persistence |
| FR-03 | M1 | Generate passwords using CSPRNG; explicit bounded length and character policy; reject impossible policies | AT-03 deterministic injected RNG for tests only; validate policy and production source |
| FR-04 | M1 | Lock/unlock, auto-lock policy, clear error on wrong password; no silent reset | AT-04 wrong secret and locked read/write denied |
| FR-05 | M1 | Create encrypted backup and restore only after validation and explicit confirmation; preserve existing state on failure | AT-05 backup/restore, corrupt backup, interrupted restore |
| FR-06 | M1 | Versioned bounded format, atomic writes and explicit concurrent access policy | AT-06 incompatible/corrupt format, process crash, conflicting writer |
| FR-07 | M2 | Usable native Linux interface for lifecycle; accessibility and actionable errors | AT-07 user task walkthrough, lock/failed save |
| FR-08 | M2 | Firefox and Chromium save/generate/select/fill on supported web pages, with consent | AT-08 pinned browser matrix and test HTTPS pages |
| FR-09 | M3 | Register and use standards-compatible passkeys; selection, cancellation, fallback and negotiated algorithms | AT-09 controlled RPs; interoperability and negative conformance |
| FR-10 | M2/M3 | Credential import/export for selected supported formats; preview unsupported/lossy items, no silent loss | AT-10 fixtures, malformed data, plaintext warnings; format scope review |
| FR-11 | M4 | Opt-in encrypted sync, no required server for local edits, clear pending/conflict status | AT-11 two clients, offline concurrent edits, reconnect/outage |
| FR-12 | M4 | Trusted enrollment, device listing, revocation, recovery and safe restore | AT-12 wrong-device authorization, lost device, revoked device, recovery |
| FR-13 | M5+ | Platform-specific adapters reuse portable core where feasible | AT-13 later OS proof, not promise of identical UX |

## Security and quality requirements
| ID | Target | Candidate MUST | Acceptance evidence |
|---|---|---|---|
| SR-01 | M1 | Authenticated encryption at rest; no plaintext credential/master secret persistence in app-managed files or logs | ST-01 synthetic secret scan incl temp/error paths; crypto review |
| SR-02 | M1 | Password-based unlock uses reviewed memory-hard KDF and authenticated key hierarchy; bound untrusted KDF costs | ST-02 KDF vectors, tamper and resource-limit cases; benchmarks |
| SR-03 | M1 | Reject corrupt/unsupported/unauthorized format or policy downgrade; preserve last valid state | ST-03 malformed header/tag/version and interrupted write |
| SR-04 | M1 | Minimize plaintext/key lifetime; no secrets in argv, environment, stdout by default, panic or telemetry; document swap/core dump limits | ST-04 inspect outputs, lock lifecycle, redaction; no guarantee of perfect zeroization |
| SR-05 | M1 | Enforce safe local file permissions and ownership, symlink/path handling, no silent overwrite | ST-05 wrong owner, links, unsafe permissions, concurrent writes |
| SR-06 | M2 | Bind password disclosure to browser-verified origin/frame/request and explicit user policy; prevent page-controlled identity spoofing | ST-06 cross-origin, iframe, navigation race, locked vault |
| SR-07 | M2 | Authenticated/scoped IPC, bounded messages, reject unauthorized caller and replay; state what same-user attacker can do | ST-07 malformed, oversized, wrong client, stale request |
| SR-08 | M3 | Passkey private key not returned to browser during assertion; enforce RP ID, challenge, UP/UV and applicable WebAuthn semantics | ST-08 wrong RP/challenge, no consent, cancellation, invalid options |
| SR-09 | M4 | Sync server lacks decryption authority under defined assumptions; authenticate record context and device/key relationship | ST-09 MS-01–03 synthetic traces, tamper, unauthorized key |
| SR-10 | M4 | Reject unauthorized downgrade and known-old state under trusted checkpoint assumptions; report observed forks under defined conditions | ST-10 MS-04–06 replay and divergent state |
| SR-11 | M4 | Recovery and revocation do not silently weaken trust; cannot recall already disclosed secrets | ST-11 MS-07–08 restore/revoke test |
| SR-12 | M4 | Preserve local valid state and unsynced edits on server failure; no promise remote availability | ST-12 MS-09 outage/corruption |
| SR-13 | All | Review dependencies and provenance; trusted distribution/update mechanism before release | ST-13 MS-10 dependency lock, SBOM, signing/update review |
| SR-14 | All | Synthetic fixtures only; no real credentials in tests, commits or traces; bounded parsers and negative tests | ST-14 secret scanning and malformed-input suite |
| SR-15 | All | Portable domain boundaries and explicit adapter contracts, no hidden network dependency | ST-15 core dependency checks and offline tests |

## Open design decisions
M1 UI/CLI scope; vault file vs embedded database, key wrapping, crypto format and nonce lifecycle; minimum supported OS/browser package versions; lock/session behavior; local attacker boundary; backup/restore semantics; import format order; sync protocol; library licensing; performance budgets and accessibility metrics. Phase 8–10 resolve relevant blockers before M1. Later sync design may remain a separately approved extension but no insecure placeholder or promised guarantee.

## Gate and traceability
P6 G01–G07 map to FR-01/02/11/08/09/13/12/10/07 and SR-01–15; P6.3 MS-01–10 map to SR-09–13. Tests are planned, not executed. Each milestone spec must list applicable requirements, exact acceptance tests, pinned environments, expected failure behavior and excluded scope. Release requires independent security review, documented limitations, dependency/license clearance, reproducible validation and owner approval. Owner approval required before requirements frozen.


## Reconciliation notice — 2026-12-13
This alternate draft is preserved, not the current requirements register. Use P7_01_Requirements.md for all current FR/SR identifiers and P8_01_Threat_Model_and_Invariants.md for threat traceability. IDs are not interchangeable. No requirements are approved. Crosswalk (old -> canonical draft, approximate by subject): FR-01 -> FR-01; FR-02 -> FR-03; FR-03 -> FR-04; FR-04 -> FR-02/SR-05; FR-05 -> FR-05; FR-06 -> SR-04/SR-06/SR-18; FR-07 -> FR-06/12; FR-08 -> FR-07; FR-09 -> FR-08; FR-10 -> FR-09/13; FR-11 -> FR-10; FR-12 -> FR-11; FR-13 -> FR-14. SR-01 -> SR-01; SR-02 -> SR-02/03; SR-03 -> SR-04/06/18; SR-04 -> SR-05; SR-05 -> SR-04/16 and P9 storage contract; SR-06 -> SR-08; SR-07 -> SR-07; SR-08 -> SR-09; SR-09 -> SR-11; SR-10 -> SR-12/18; SR-11 -> SR-10/13; SR-12 -> SR-14; SR-13 -> SR-15; SR-14 -> SR-06/15; SR-15 -> SR-17. Exact acceptance tests in later milestone spec use canonical IDs only. Older audit remains supplemental evidence, not conflicting authority.
