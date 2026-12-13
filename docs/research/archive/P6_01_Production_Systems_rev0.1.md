# Kryptavel — P6.1 Production-system capability and security comparison

**Owner:** H4ckOpsAI | **Date:** 2026-12-13 | **Revision:** 0.1 | **Status:** Draft for review; gate not passed

## 1. Purpose and method
Compare deployed systems against the historical master context, without interpreting undocumented properties as absent. This is a documentation-level review, not a source-code audit or reproducible attack evaluation. Version pins are provided where established; rolling documentation is otherwise identified by review date. No architecture or algorithm selection is approved.

## 2. Evidence register and system findings

| ID | System / baseline | Documented evidence | Remaining verification |
|---|---|---|---|
| E01 | Bitwarden, whitepaper revision November 23 2026 | New-account encryption v2: XAES-GCM, RSA encryption, ML-DSA-44 signatures; official self-hosting | Signed object coverage, migration of old accounts, freshness and fork guarantees, remediation by client/server version |
| E02 | KeePassXC 2.8.0, October 21 2026 | Local KDBX vault, browser/native messaging, passkeys, external-tool remote synchronization; native messaging memory safety fix | Remote merge semantics, rollback detection, exact browser protocol and trust boundaries |
| E03 | Proton Pass, rolling documentation | E2EE, OpenPGP/Curve25519 sharing, Linux client, browser/mobile passkeys, published audit program | Key authenticity, malicious-server model, recovery and consistency; official self-hosting not established |
| E04 | 1Password, rolling documentation | Account password plus client Secret Key, SRP, documented provisioning key substitution limitation | Current key verification and recovery guarantees; version-specific remediation |
| E05 | Vaultwarden, rolling repository | Rust Bitwarden-compatible self-hosted server, published threat model | Pin server/client versions; determine inherited versus distinct protocol properties |
| E06 | LastPass, rolling documentation | Client-side AES-256, passkeys, sharing, vendor hardening response | Independent validation of fixes and metadata coverage |
| E07 | Dashlane, vendor response | Malicious-server study response, extension fix 6.2544.1 dated November 5 2025 | Map each finding to affected and fixed versions; verify remaining conditions |
| E08 | Psono, rolling documentation | Self-hosting, client-side authenticated encryption, Linux client, synchronized/shared passkeys, 2026 audit announcement | Key authentication, state history, recovery, audit remediation |
| E09 | Passbolt, rolling documentation | Self-hosting, OpenPGP credential sharing; passkeys for account MFA | Distinguish account authentication from third-party passkey storage; verify sharing and revocation guarantees |
| E10 | Google Password Manager, rolling documentation | E2EE passkey synchronization including Chrome on Linux | Provider trust, enrollment, recovery, portability; independent implementation evidence |
| E11 | Scarlata et al., USENIX Security 2026 and expanded report | Active malicious-server research against cloud password managers | P6.3 must map historical findings to current versions, not presume unresolved vulnerabilities |

## 3. Capability comparison
D = documented; E = external-tool integration; A = account authentication only in inspected evidence; U = not established by this review. U does not mean absent. Scope is third-party passkey storage, not merely login with a passkey.

| System | Self-hosted sync | Linux access | Third-party passkeys | Sync | Sharing |
|---|---|---|---|---|---|
| Bitwarden | D | D | D | D | D |
| KeePassXC | E | D | D | E | U |
| Proton Pass | U | D | D | D | D |
| 1Password | U | D (historical baseline; recheck) | D (historical baseline; recheck) | D | D |
| Vaultwarden | D | Via compatible clients | Via compatible clients; version check | D | D |
| LastPass | U | Browser | D | D | D |
| Dashlane | U | U | U | D (cloud model) | U |
| Psono | D | D | D | D | D |
| Passbolt | D | Browser | A | D (server-backed) | D |
| Google Password Manager | U | Chrome | D | D | U |

## 4. Security properties and candidate experiments

| ID | Property | Proposed acceptance evidence | Limitation |
|---|---|---|---|
| G01 | Hostile-server confidentiality and authorization | Synthetic malicious server attempts unauthorized key/device substitutions; clients reject and disclose no secrets | Trusted client distribution and enrollment anchors required |
| G02 | State integrity, freshness, fork consistency | Replay older snapshots, omit items, split device histories; test rejection/detection under defined assumptions | Offline isolated clients cannot guarantee global freshness; deletion/availability cannot be prevented cryptographically |
| G03 | Linux-native provider | Demonstrate supported provider interface and interoperability in Firefox and Chromium | Upstream API maturity must be established in P6.4 |
| G04 | Minimal browser trust | Document least-privilege operations; test unauthorized requests and origin binding | A compromised browser can observe passwords delivered to it; do not promise complete isolation |
| G05 | Recovery and enrollment | Reject unauthorized enrollment, recovery substitution and revoked-device updates | Revocation cannot erase previously copied secrets |
| G06 | Crypto migration | Reject authenticated-but-obsolete modes under explicit migration policy and trusted checkpoint assumptions | Algorithm signatures alone do not prove freshness |
| G07 | PQC protection | Identify threats per layer, interoperability and measurable benefits | Existing products already use PQ signatures; no blanket quantum-safe claim |

## 5. Decision record (proposed)
- Reject feature-level novelty claims for Linux, passkeys, self-hosting, encrypted vaults, sync, sharing or PQC usage alone.
- Prioritize G01/G02 as one coherent research problem; G05/G06 are lifecycle subproblems. G03/G04 are feasibility and integration differentiators. G07 remains conditional.
- Treat Bitwarden v2, KeePassXC and Psono as primary comparison systems; retain 1Password for key protection, Passbolt for sharing and Vaultwarden for self-hosting.
- Do not claim competitor vulnerabilities are currently exploitable without version-specific evidence.
- No production code, repository changes or final license decisions are authorized by this report.

## 6. Gate status
P6.1 remains draft pending version-pinned evidence, inspection of architecture details for each system, explicit property-by-property comparison, and user review. P6.2 academic comparison and P6.3 remediation analysis remain pending. Historical master context retains the former name and must be updated separately without erasing history.

## 7. Sources (reviewed 2026-12-13)
- E01: https://bitwarden.com/help/bitwarden-security-white-paper/ ; https://bitwarden.com/en-gb/help/hosting-faqs/ ; https://bitwarden.com/help/is-bitwarden-audited/
- E02: https://keepassxc.org/blog/2026-10-21-2.8.0-released/ ; https://github.com/keepassxreboot/keepassxc/releases
- E03: https://proton.me/blog/proton-pass-security-model ; https://proton.me/pass/security ; https://proton.me/business/blog/proton-pass-audit-2026 ; https://proton.me/pass/passkeys
- E04: https://support.1password.com/secret-key-security/ ; https://support.1password.com/secure-remote-password/ ; https://support.1password.com/provisioning-security/ ; https://1password.com/blog/eth-zurich-zero-knowledge-malicious-server-review ; https://1password.com/blog/update-on-nov-2026-security-incident
- E05: https://github.com/dani-garcia/vaultwarden ; https://github.com/dani-garcia/vaultwarden/security
- E06: https://www.lastpass.com/company/about-us ; https://blog.lastpass.com/posts/details-on-hardening-in-response-to-eth-zurich-reported-security-issues
- E07: https://www.dashlane.com/blog/zero-knowledge-malicious-server
- E08: https://doc.psono.com/user/getting-started/features.html ; https://doc.psono.com/admin/development/cryptography.html ; https://psono.com/download ; https://psono.com/blog/security-audit-2026
- E09: https://www.passbolt.com/docs/user/introduction/what-is-passbolt/ ; https://www.passbolt.com/solutions/for-devops ; https://www.passbolt.com/docs/admin/authentication/mfa/passkeys/
- E10: https://developers.google.com/identity/passkeys/supported-environments
- E11: https://www.usenix.org/conference/usenixsecurity26/presentation/scarlata ; https://opencryptology.org/2026/058

Vendor statements are not independent proof; audit announcements are not equivalent to inspecting full audit reports. The historical master context is a research input, not normative evidence.