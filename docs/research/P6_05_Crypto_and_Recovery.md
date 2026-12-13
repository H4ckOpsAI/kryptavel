# P6.5 — Cryptographic lifecycle, recovery and PQC feasibility
Date: 2026-12-13 | Rev 0.1 | Candidate mechanisms, not approved crypto specification.

## Principles
Credential manager must recover passwords for intentional autofill; unlike a website's password verifier, vault data cannot merely be hashed. Separate master-password derivation, vault data encryption, device/account authentication and passkey signing. No custom primitives or unreviewed composition. Never store real credentials in research builds.

| Function | Candidate | Required validation |
|---|---|---|
| Unlock | Argon2id RFC 9106 | Per-device latency/memory benchmarks, minimum policy, salt, bounded input and parameter integrity |
| Vault | Random data key; AES-256-GCM or AES-256-GCM-SIV candidates | Nonce lifecycle, key separation, authenticated format/context, tamper rejection, atomic persistence |
| Derivation | HKDF RFC 5869 for high-entropy key separation | Domain separation and test vectors; not password stretching |
| Server authentication | WebAuthn or established aPAKE such as OPAQUE RFC 9807 | Distinguish account auth from decryption, library maturity and threat model |
| Device transfer | Reviewed authenticated key establishment / envelope protocol | Explicit trusted bootstrap, transcript binding, recipient identity, revocation |
| Passkey | WebAuthn Level 3 compatible negotiated algorithms | RP ID/origin and user verification, key protection, test vectors, compatibility |
| PQC | ML-KEM (FIPS 203), ML-DSA (204) only where justified | Interoperability, library audit, size/performance, standardized composition and downgrade protection |

NIST considers AES-192/256 suitable against foreseeable quantum threats; symmetric protection does not require a KEM for each password. ML-KEM is key establishment, not direct password encryption. WebAuthn relying parties negotiate algorithms; no unilateral PQ signing claim. Crypto-agility is versioned authenticated formats, supported policy and safe transitions, not user-facing suite switches. No guarantee that updating algorithms protects previously exposed ciphertext/keys.

## Recovery decision space
- Local-only: explicit encrypted backup and independently held unlock/recovery secret; losing every secret may mean irrecoverable vault. No hidden reset.
- Synchronized: distinguish server account reset from vault recovery. Candidate trusted existing-device enrollment or offline recovery key; no server-only decryption authority.
- Lost device: revocation and future state/key changes; cannot recall data already disclosed. Recovery must not silently bypass checkpoint freshness.
- Restore: validate format and integrity, explicit user approval, preserve local state on failure; distinguish intentional restoration from malicious rollback.
- Hardware protection: platform adapter candidate; do not assume portable or exportable hardware keys.
- Import/export: CXF/CXP where feasible, warn on plaintext exports, reject silent loss and unsupported non-exportable credentials.

## Required design work
Formal key hierarchy, key wrapping and lifecycle, authenticated header and version policy, bounded parser, nonce strategy, deletion/backup semantics, crash consistency, memory hygiene limitations, standard library selection and independent review. No format or algorithms frozen here. Choose the simplest validated local vault before adding device protocol. Synthetic tests: wrong password, corrupt header/tag, resource exhaustion, interrupted save, backup restore, no plaintext logs, incompatible format and downgrade. Negative tests not yet run.

## Sources
https://www.rfc-editor.org/rfc/rfc9106.html
https://www.rfc-editor.org/rfc/rfc8452.html
https://www.rfc-editor.org/info/rfc5869/
https://www.rfc-editor.org/rfc/rfc9807.html
https://www.rfc-editor.org/rfc/rfc9180.html
https://www.rfc-editor.org/rfc/rfc9958.html
https://csrc.nist.gov/pubs/fips/203/final
https://csrc.nist.gov/pubs/fips/204/final
https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/faqs
https://www.w3.org/TR/2026/REC-webauthn-3-20260825/
https://fidoalliance.org/specs/cx/cxf-v1.0-ps-20250814.html

## Exit
Candidate design space documented. Benchmarking, protocol review and library/format selection pending Phase 10. No production security claims.
