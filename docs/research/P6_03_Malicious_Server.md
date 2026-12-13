# P6.3 — Malicious-server security and vendor remediation

Date: 2026-12-13 | Revision 0.1 | Status: documentary research draft; not approved.
Scope: ADR-001, Linux-first credential management, optional self-hosted synchronization. Security serves the product; no enterprise PQC assessment or migration dashboard. No implementation or protocol selection authorized.

## Evidence and scope
Scarlata et al., USENIX Security 2026, originally analyze Bitwarden (12), LastPass (7), Dashlane (6): 25 attack scenarios. Expanded four-vendor abstract adds six for 1Password: 31 total. The authors' site has an older retrieved snapshot with 27; use the explicitly identified publication/expanded abstract counts rather than combining revisions. These are historical experimental findings under active malicious-server assumptions, not current vulnerability counts, breach evidence or direct comparative security ratings.

## Remediation register
| Vendor | Evidence/date | Status and remaining uncertainty |
|---|---|---|
| Bitwarden | 2026-02-16 response: ten initial groups later divided into 12; seven groups resolved or in active remediation, three accepted design choices | Vendor-reported; not seven fully fixed attacks. 2026.11.0/new-account V2 introduces ML-DSA-44 signatures, XAES-GCM and RSA encryption (whitepaper); rollout to existing users not established; no independent regression verification |
| LastPass | 2026-02-16 response: icon/URL handling mitigated; KDF authentication/downgrade hardening planned for March 2026; recovery/sharing keys and vault integrity improvements planned | Completion of these planned changes not established by consulted sources; release-specific validation pending |
| Dashlane | 2026-02-16 response describes 2025-11-05 extension 6.2544.1 legacy crypto removal | Vendor-reported fix for downgrade path; response acknowledges remaining public-key trust and transaction replay/reorder/drop trade-offs; no current independent retest |
| 1Password | 2026-02-16 response says limitations already documented; July 28 provisioning documentation describes Account Trust Log with administrator-signed trust changes and initial bootstrap assumptions | Existing authenticated-key approach is relevant prior art. Do not assume universal consumer-client deployment or globally fresh vault history; verify coverage and trust bootstrap |

## Source register (HTML/abstracts consulted 2026-12-13)
- Original peer-reviewed publication: https://www.usenix.org/conference/usenixsecurity26/presentation/scarlata
- Expanded abstract: https://opencryptology.org/2026/058 ; authors' site: https://zkae.io/
- Bitwarden response: https://bitwarden.com/nl-nl/blog/security-through-transparency-eth-zurich-audits-bitwarden-cryptography/
- Bitwarden whitepaper: https://bitwarden.com/help/bitwarden-security-white-paper/
- Bitwarden December announcement (indexed excerpt): https://bitwarden.com/blog/delivering-post-quantum-cryptography/
- LastPass response: https://blog.lastpass.com/posts/details-on-hardening-in-response-to-eth-zurich-reported-security-issues
- Dashlane response: https://www.dashlane.com/blog/zero-knowledge-malicious-server
- 1Password response: https://1password.com/blog/eth-zurich-zero-knowledge-malicious-server-review
- 1Password provisioning: https://support.1password.com/provisioning-security/
- Account Trust Log: https://support.1password.com/account-trust-log-security/
- SUNDR (OSDI 2004), publisher abstract: https://www.usenix.org/conference/osdi-04/secure-untrusted-data-repository-sundr
- 1Password November incident (vendor report, separate from research): https://1password.com/blog/update-on-nov-2026-security-incident

## Candidate adversary and assumptions (not frozen threat model)
Active sync server may read ciphertext and operational metadata, withhold/delete/replay/reorder state, equivocate, return unauthorized keys or configuration, and deny service. Assume correct trusted client code, uncompromised local key material and trusted initial enrollment; separately assess browser, local malware, endpoint and release-signing threats. TLS protects transit against outsiders, not an already malicious server. No guarantee of availability, concealment of all traffic metadata, or security after endpoint compromise. Local-only vault must work without server account.

## Candidate security properties and acceptance evidence
| ID | Property | Controlled synthetic-vault negative test |
|---|---|---|
| MS-01 | Confidentiality: server cannot decrypt credential contents under assumptions | Inspect server data and protocol traces; no plaintext/usable vault keys; independent crypto review required |
| MS-02 | Authenticated record context: bind identity/type/version and security-critical metadata | Corrupt or transplant synthetic records; client rejects before autofill or state commit |
| MS-03 | Authorized key/device relationships | Supply unauthorized enrollment or substituted key; client rejects without explicit trusted authorization |
| MS-04 | KDF and algorithm policy integrity | Return outdated/weaker policy; client rejects unauthorized weakening; legitimate upgrade remains possible |
| MS-05 | Known-state rollback detection | Replay valid earlier state after newer authenticated checkpoint; client refuses silent rollback |
| MS-06 | Fork detection under explicit observation assumptions | Divergent test clients compare authenticated checkpoints through independently trustworthy observation; detect conflict, not promise instantaneous detection |
| MS-07 | Recovery preserves trust model | Simulate lost devices, unauthorized recovery and backup restore; no silent server-granted decryption |
| MS-08 | Revocation limits future access | Revoked device cannot obtain new protected state after defined key/authorization transition; previously disclosed secrets cannot be recalled |
| MS-09 | Fail-safe sync and availability | Server outage, corrupt data and partial write; retain valid local state and unsynced changes, report status; no promise server cannot withhold data |
| MS-10 | Trusted client distribution | Verify release provenance and update integrity separately from synchronization server; simulate invalid update in test fixture |

## Consistency trade-off
AEAD or signatures prove integrity/authenticity of covered bytes, not latest state or inclusion of all records. A trusted local checkpoint can reject known-old histories, but a newly enrolled/restored device needs a trustworthy bootstrap; server-only isolated devices cannot know whether newer state is withheld. SUNDR establishes fork consistency conditional on clients observing one another's updates. Candidate designs: authenticated snapshot plus checkpoint; signed append-only history; independent witness or authenticated device comparison. None selected. Costs: concurrency/conflict resolution, storage/compaction, recovery and extra trust. Never label unsigned or unverified remote state safe. Explicit user-authorized restore is different from silent server rollback.

## Product and scope consequences
Propose initially single-user local vault and browser workflows, followed by optional same-user device synchronization. Research sharing/enterprise admin recovery later rather than assume they belong to first MVP. Keep sync errors actionable; do not burden users with algorithms or routine checkpoint interpretation. Independently distributed native client is a candidate boundary, not proof against compromised updates. Preserve separate authentication and vault-decryption concepts. Define guarantees and failure behavior before choosing cryptographic mechanisms.

## Exit status
Documentary comparison recorded; full papers, exact tested client/server builds, issue-by-issue vendor fixes and independent retests still pending. No exploit reproduced, no source audit, no claim of competitor superiority. P6.4 should focus on concrete Linux/browser integration feasibility and future portable adapters. P6.3 remains review-pending.
