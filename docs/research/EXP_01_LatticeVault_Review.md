# EXP-01 — LatticeVault AI-generated prototype review

Date: 2026-12-13. Status: historical experiment; excluded from Kryptavel prototype and architecture references. Source: user-supplied latticevault-dec-13-2026-6-06-10-am.zip (48 archive entries). No dependency installation or execution; exact generating model not verified.

## Observed implementation
React/TypeScript, Express, browser localStorage, JSON server store, Noble ML-KEM/ML-DSA/X25519/AEAD/KDF calls, four cipher suites, versioned keyrings, encrypted envelopes, signed manifests, migration and benchmarks. Tests exist but were not executed. No native Linux provider or WebAuthn/passkey implementation identified.

## Findings
- LV-01: suites.ts:634–658 trusts manifest-supplied verification key; independent authenticity not established.
- LV-02: App.tsx:266–291 accepts downloaded valid state without demonstrated trusted freshness checkpoint; server conflict check is not hostile-server resistance.
- LV-03: suites.ts:218–230 deterministic reusable login proof; not a demonstrated zero-knowledge protocol.
- LV-04: unlocked session retains master password, private keys and decrypted credentials in React state; server-delivered frontend is a trust boundary.
- LV-05: suites.ts:407–420 custom hybrid composition requires validation; static recipient keys do not establish forward secrecy.
- LV-06: suites.ts:562–591 digest/signature omit some envelope fields and direct commitment to encrypted keyring.
- LV-07: suites.ts:805 onward measures suite labels, not overall PQ security.
- LV-08: store.ts inspectServerView hardcodes plaintextSecretsStored: 0; schema checks do not establish secrecy.
- LV-09: suites.ts:719–803 retains old encryption keys, changes signing key without demonstrated authenticated continuity; migration safety not established.

## Disposition — superseding decision (2026-12-13)
Retained only as historical evidence of an exploratory experiment. Not a Kryptavel reference prototype, design input or implementation baseline. Do not merge source or use real credentials. Original observations were static, not exploit verification or a complete audit. See ADR-001. Enterprise migration assessment and benchmarking are outside Kryptavel scope.
