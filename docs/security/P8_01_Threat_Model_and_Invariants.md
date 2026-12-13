# Phase 8 — Threat model and security invariants

Date: 2026-12-13 | Revision 0.2 | PROPOSED — not locked
Authority: ADR-001; candidate requirements P7_01 (FR-01–14, SR-01–18); evidence P6.1–6.6 and PRE-IMPL-01. This is a design-level threat model, not a formal proof, selected architecture, implementation or executed test report. Security properties apply only within stated assumptions.

## 1. Scope and protected assets
M1 local password vault; M2 desktop and browser password integration; M3 passkeys; M4 optional same-user sync with enrollment, revocation and recovery prerequisites. M5+ and production readiness separately gated. Local use must not depend on an account or a network.
A01 passwords; A02 passkey private keys; A03 master password; A04 vault keys; A05 metadata (site/account/title, sensitive usage patterns); A06 device identity and authorization; A07 recovery secrets; A08 authenticated state/history/checkpoints; A09 browser request context; A10 release signing and update trust; A11 vault and backups; A12 security policy/algorithm configuration. Protect confidentiality, integrity, authorized use and recoverability as appropriate; minimize but do not promise elimination of metadata.

## 2. Logical components and trust boundaries (not architecture selection)
| Boundary | Crossing | Trust rule |
|---|---|---|
| B01 | User -> local unlock/consent UI -> credential authority | Trusted UI only for explicit user decisions; do not pass master password in argv, logs or environment |
| B02 | Credential authority -> filesystem/backup | Treat bytes, paths and metadata as untrusted input; authenticated encryption and bounded parsing; secure file ownership/permissions |
| B03 | Browser page/content script -> privileged extension | Page messages and content script data untrusted; obtain actual tab/frame/origin from browser, bind to live document and operation |
| B04 | Privileged extension -> native bridge -> credential authority | Authenticate authorized peer/session and operation; extension allowlist alone insufficient against same-user malware; no general vault dump API |
| B05 | Credential authority -> relying party via browser | Password release only for intended authorized context; passkey signing returns protocol result, never private key in routine ceremony |
| B06 | Local device -> network/sync server -> other device | TLS for channel protection, server not a vault trust anchor; validate encrypted state, identity, policy and transitions |
| B07 | User/existing trusted device -> new/recovering device | Establish trust independently of server assertions; explicit authorization and recovery policy; no server-only decryption reset |
| B08 | Build/dependency/release pipeline -> installed client | Review and authenticate distribution, pin dependencies; separate trust root from sync service |
| B09 | Credential core -> future OS adapters | Explicit scoped API; platform-specific permissions and assumptions; no cross-platform security equivalence promise |

The credential authority is a logical role; a process, daemon or library split is Phase 9 work. In M1 there is no browser or remote sync trust path. Local storage and all backups are treated as attacker-readable/alterable. The client OS, intended credential authority and their integrity mechanisms are trusted for the claimed local protection; full client compromise breaks that premise.

## 3. Adversaries and residual assumptions
| ID | Capability | Scope |
|---|---|---|
| ADV-01 | Steal or copy locked vault, backups, disks; attempt offline password guessing | M1; no promise against weak master secret; KDF increases cost only |
| ADV-02 | Modify/truncate/replace vault or backup, supply malformed or oversized data | M1; detect unauthorized edits; authenticated old whole-vault copies may remain valid |
| ADV-03 | Interrupt writes, exhaust disk, race concurrent writers | M1; distinguish definite failure before replacement from indeterminate durability after replacement |
| ADV-04 | Malicious web page, iframe, confused-deputy request, navigation race | M2/M3; constrain credential disclosure and signing |
| ADV-05 | Unauthorized local IPC caller/other unprivileged user, malformed messages | M2; authenticate and bound authority; same-UID arbitrary code stronger than ordinary IPC caller |
| ADV-06 | Compromised privileged browser extension, client UI or same-UID process | Partial mitigation through limited authority and explicit consent; do not claim general resistance to code with access to unlocked memory/UI/keys |
| ADV-07 | Malicious network, active sync server, storage operator | M4; can observe metadata, deny service, replay/drop/reorder/fork, substitute keys/policy |
| ADV-08 | Lost/revoked device; unauthorized recovery attempt | M4; future protected state only after required transition; previously learned secrets remain known |
| ADV-09 | Malicious dependency, compromised build/update channel | All; pin, review, provenance and authenticated distribution; signing-key or trusted-build compromise residual |
| ADV-10 | Root/kernel/firmware compromise, physical memory capture, coercion | Out of guaranteed confidentiality; document limits; hardware protection separately researched |

No promise of availability against malicious server or destructive local attacker. No protection for secrets intentionally disclosed to an authorized relying party or copied/exported by the user. No guarantee of perfect memory erasure, flash deletion, screen/clipboard isolation or freshness after full trusted-state rollback. Loss of every required unlock/recovery secret may be irrecoverable. Do not claim formal security from passing functional tests.

## 4. Threat register and candidate negative tests
| ID | Scenario | Mitigation objective / requirement | Test / gate |
|---|---|---|---|
| T01 | Stolen encrypted vault; offline guessing | Password KDF, unique salt, encrypted records; SR-01/02/03 | NT01 vectors, policy bounds, locked disk inspection; M1 |
| T02 | Malformed header, altered tag, swapped record, unsupported format | Authenticate complete context, reject before use; SR-01/06/18 | NT02 mutate fixtures and oversized inputs; M1 |
| T03 | Nonce reuse after update, crash, restore or concurrency | Explicit nonce/key lifetime and writer policy; SR-03/04 | NT03 fault and repeated-write/restore tests plus design review; M1 |
| T04 | Partial save, disk exhaustion, concurrent write | Transaction/atomicity and preserved last valid state; SR-04 | NT04 failure at persistence boundaries, no silent overwrite, distinguish indeterminate commit; M1 |
| T05 | Locked vault grants cached operation; secret in log/CLI arg | Invalidate authorization on lock, minimize plaintext, redact; SR-05 | NT05 race lock and operation, inspect logs/process args; M1+ |
| T06 | Backup substitution, old authenticated backup, unauthorized recovery | Verify integrity and explicit restore, no reset bypass; SR-10/16 | NT06 wrong secret, corrupt backup, explicit old restore, preserve original; M1/M4 |
| T07 | IPC spoof or replay; arbitrary vault dump | Scoped authorization, bounded session, lock-aware requests; SR-07 | NT07 unauthorized caller, stale session, unknown operations, malformed frames; M2 |
| T08 | Wrong site/frame or navigation during autofill | Browser-derived context, revalidate at disclosure; SR-08 | NT08 unrelated origin, nested frame, changed document, cancellation; M2 |
| T09 | Untrusted passkey request or false verification flag | Correct RP ID binding, supported algorithm, truthful UP/UV, request-scoped consent; SR-09 | NT09 wrong RP, incompatible algorithms, cancellation, UP/UV and signature checks; M3 |
| T10 | Silent credential loss or plaintext export | Explicit authorization and report unsupported items; SR-16 | NT10 round trip, corrupt import, unsupported passkeys; M2/M5 |
| T11 | Server substitution of device key, enrollment or policy | Authenticate trust changes and key relationships; SR-11/18 | NT11 unauthorized enrollment or invalid policy, preserve local trust; M4 |
| T12 | Server returns valid older state or forks clients | Authenticated checkpoint + documented bootstrap/observation; SR-12 | NT12 replay known state, compare divergent authenticated histories; M4 |
| T13 | Revoked device receives new secrets, account reset unlocks vault | Defined epoch/key transition and independent recovery authority; SR-10/13 | NT13 post-revocation state and reset tests; M4 |
| T14 | Server outage or malicious conflict drops offline edits | Preserve local state and explicit conflict/error status; SR-14 | NT14 drop/reorder/timeout/duplicate, reconcile without silent loss; M4 |
| T15 | Malicious update or compromised dependency | Provenance and reviewed trust chain; SR-15 | NT15 reject invalid release evidence, audit dependencies; release |
| T16 | Platform adapter bypasses authority | Minimal shared interface and platform-specific review; SR-17 | NT16 unsupported action and cross-adapter contract tests; M1 design/M5+ |

Tests use synthetic fixtures only; none executed. Negative tests demonstrate selected behavior, not cryptographic security proofs.

## 5. Candidate security invariants
INV-01 (FR-01, SR-17): local create/unlock/read/write works without network, remote account or sync token.
INV-02 (SR-01/02/03/06): no successful vault read before authenticated decrypt under approved format/policy; untrusted parameters bounded before expensive operations. No plaintext secret persistence by Kryptavel except explicit authorized plaintext export, which is outside default vault storage.
INV-03 (SR-03): key use and nonce uniqueness requirements hold across successful writes, failures, restore and concurrency; exact mechanism to be specified in Phase 10.
INV-04 (SR-04/16): failed operation before replacement preserves prior state; after atomic replacement but before durability confirmation outcome may be indeterminate. Report COMMIT_UNCERTAIN, stop writes, reopen and authenticate actual state; no blind retries or false success. Committed operation returns success only after defined durability boundary. Concurrent writer policy explicit.
INV-05 (SR-05/07): locked session cannot start new secret operations; in-flight requests must be cancelled or rejected before disclosure/commit according to defined linearization rule. Secrets already delivered cannot be recalled. Best-effort cleanup not guaranteed erasure.
INV-06 (SR-07/08): disclosure allowed only for authenticated authorized session, scoped operation and current intended browser context. Browser allowlist is not RP identity. Default deny unknown or ambiguous origins. Exact password match policy Phase 9.
INV-07 (SR-09): passkey signing never returns private key in ordinary registration/authentication result; no false UP/UV flags or silent algorithm substitution. Authorized export of supported exportable credentials separate consent/protocol; hardware-bound keys not assumed exportable.
INV-08 (SR-10/16): vault recovery requires documented user-held material or trusted authorization; account authentication reset alone cannot decrypt vault. Explicit backup restore distinguishable from rollback.
INV-09 (SR-11): server-only assertions cannot establish vault identity, trusted device authority or key ownership. Server has no usable decryption keys under stated assumptions.
INV-10 (SR-12/18): reject known-stale or unauthorized downgraded state using trusted reference when available. New/restored/isolated clients have conditional guarantees; no global freshness claim.
INV-11 (SR-13): post-revocation confidentiality only after required key/authorization transition and honest client enforcement; previous plaintext remains known.
INV-12 (SR-14): remote failure or conflict does not erase locally committed/unsynced changes without explicit authorized resolution.
INV-13 (SR-15): distribution integrity verified against independent trusted release policy; no silent unverified update. No real credentials or private keys in repository.
INV-14 (SR-17/18): platform adapters do not bypass credential authority, cryptographic policy or consent; unsupported formats/features fail explicitly.

## 6. Candidate state and failure rules
Local session states: CLOSED (no open vault), LOCKED (encrypted vault available), UNLOCKING (bounded validation), UNLOCKED (session-scoped operations), LOCKING (invalidate new authority; settle/cancel in-flight operations), ERROR (fail closed, do not overwrite valid data). A bad unlock returns locked, not a partial session. Exact state-transition and concurrency contract in P9/P10. Persistence state separate from session state.
Sync status, later M4: disabled, offline, pending, syncing, conflict, rejected, synchronized-to-known-checkpoint. Sync status never proves complete global freshness. Preserve local data; never auto-accept invalid remote data, silently weaken policy, or imply recovery succeeded before verification.

## 7. Design decisions and gates
P9 must define trusted computing base, process/API boundaries, local storage model, lock/operation linearization, test environments, dependency/stack evaluation and data contracts. P10 must choose reviewed primitives/libraries, format, KDF bounds, nonce strategy, key hierarchy, recovery/backup and exact vectors/fault tests for M1. M2/M3 require browser and native integration feasibility proof; M4 requires separate reviewed protocol and explicit trust bootstrap, freshness, recovery and conflict policy before implementation/release. Do not require final M4 wire protocol for M1, but M1 format/core must not preclude reviewed future evolution. Production release requires independent security assessment and maintainer approval beyond these tests.
Unresolved: attacker same-user isolation mechanisms, UI/process boundary, OS package and update trust, master-secret policy, exact data/metadata limits, local backup semantics, sync bootstrap and fork observation, later platform requirements. No architecture, protocol or security guarantee frozen.

## References
- OWASP Threat Modeling Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html
- W3C WebAuthn Level 3 Recommendation: https://www.w3.org/TR/2026/REC-webauthn-3-20260825/
- Chrome native messaging and extension message security: https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging ; https://developer.chrome.com/docs/extensions/develop/concepts/messaging
- RFC 9106 Argon2: https://www.rfc-editor.org/rfc/rfc9106.html
- P6.3 malicious-server research and P6.4/P6.5 source registers.
Selected references checked 2026-12-13; threat register and invariants are proposed Kryptavel design requirements, not source claims.


## Revision 0.2 reconciliation
Canonical requirements are P7_01_Requirements.md rev 0.2. P9_01 proposes a serialized foreground M1 session, explicit backup restore to a new destination, safe local paths and exclusive stable lock. This clarifies rather than removes failure/lock invariants. Future daemon operation races need separate review. No tests executed; no approval.
