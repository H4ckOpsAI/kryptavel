# P6.1 — Production-system comparison, revision 0.3
Date: 2026-12-13. Status: research draft; not frozen. Supersedes product emphasis of earlier draft, not its historical observations.

## Product scope
ADR-001 governs: Linux-first universal credential manager; passwords and passkeys; Firefox/Chromium; local-first with optional self-hosted synchronization; Windows/mobile later. Crypto-agility/PQC internal. LatticeVault excluded.

## Workflow and capability evidence
| System | Documented capability | Research implication |
|---|---|---|
| Bitwarden | Browser autofill, passkeys, JSON/CXP import, read-only offline use, self-host deployment | Full local-only writable vault differs from cached server account |
| KeePassXC | Local KDBX, browser passkeys, Secret Service, 2.8.0 external remote synchronization | Strong local-first baseline; no novelty claim for local storage or external sync |
| Google Password Manager | Chrome password/passkey import/export | Seamless credential UX and standards-based portability are competitive requirements |
| Proton Pass | Browser/desktop, passkeys, import/export, documented offline mode | Verify offline restrictions and hosting options before making comparative claims |
| 1Password | Browser passkeys, Linux desktop, export restrictions for passkeys | Verify platform-specific transfer support; desktop export is not universally lossless |
| Psono | Firefox/Chromium, synced/shared passkeys, encrypted read-only offline copy | Strong overlapping competitor; verify server trust and recovery design |

## Primary source register (consulted 2026-12-13)
- Bitwarden: https://bitwarden.com/help/using-bitwarden-offline/ ; https://bitwarden.com/help/install-and-deploy-offline/ ; https://bitwarden.com/help/storing-passkeys/ ; https://bitwarden.com/help/import-data/ ; https://bitwarden.com/help/auto-fill-browser/
- KeePassXC: https://keepassxc.org/docs/KeePassXC_UserGuide ; https://keepassxc.org/docs/KeePassXC_GettingStarted ; https://keepassxc.org/blog/2026-10-21-2.8.0-released/
- Google: https://support.google.com/chrome/answer/13068232
- Proton: https://proton.me/support/how-to-use-proton-pass-desktop-app ; https://proton.me/support/pass/import-export-passwords ; https://proton.me/pass/passkeys
- 1Password: https://support.1password.com/export/ ; https://support.1password.com/system-requirements/ ; https://support.1password.com/save-use-passkeys/
- Psono: https://doc.psono.com/user/getting-started/features.html ; https://doc.psono.com/user/other/offline-mode.html ; https://doc.psono.com/user/other/passkeys.html

## Platform feasibility
Native messaging documented for Firefox and Chromium, not by itself a WebAuthn provider API. Linux provider integration remains a feasibility question. Windows WebAuthn plugin APIs, Android credential-provider APIs (Android 14+ enablement), Apple AuthenticationServices credential-provider extensions establish plausible future adapters; verify versions, entitlements, packaging and security constraints before commitment.
Sources: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_messaging ; https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging ; https://learn.microsoft.com/en-us/windows/apps/develop/security/third-party ; https://learn.microsoft.com/en-us/samples/microsoft/windows-classic-samples/passkeymanager/ ; https://developer.android.com/identity/sign-in/credential-provider ; https://developer.apple.com/documentation/authenticationservices/ascredentialproviderviewcontroller/

## Portability
Evaluate FIDO CXF and CXP instead of inventing a transfer standard. CXF 1.0 proposed standard dated 2025-08-14 excludes passkeys with nonzero signature counters from export; hardware-bound credentials must not be assumed exportable. Sources: https://fidoalliance.org/specs/cx/cxf-v1.0-ps-20250814.html ; https://fidoalliance.org/fido-alliance-credential-exchange-specifications-overview/

## Candidate acceptance tests (not approved requirements)
1. Create/unlock/edit local vault without server account; persistence after restart.
2. Save/generate/fill password on test site in Firefox and Chromium; reject unrelated origin.
3. Register and use passkey against test relying party; enforce RP ID and user verification; preserve fallback.
4. Import/export supported credential types; explicitly report unsupported items; prevent silent loss.
5. Optional synchronization: enrollment, concurrent edits, revocation, network outage, recovery; reject tampered or stale state under documented assumptions.
6. Portable core independent of platform-specific UI/IPC; adapters tested separately.

## Remaining work
Version-pin product builds, validate edition-specific features and offline semantics, inspect audit scope and remediation, and run controlled laboratory tests. No architecture or novelty claim approved. P6.1 remains a documentary research draft.

## Revision 0.3 — remaining systems, recovery, and audit evidence
Reviewed 2026-12-13. Evidence is documentation-level. Version labels below are specific feature/release anchors, not a claim that these are the latest installed builds.

| System | Evidence | Version / restriction | Remaining unknown |
|---|---|---|---|
| Vaultwarden | Alternative Bitwarden client API server in Rust, AGPL-3.0 | Release notes examined include 1.37.1; actual client/server pair not tested | Compatibility, hostile-server properties, recovery, deployment limits |
| Passbolt | Client-side encryption, self-hosting, website passkeys and offline mode | Offline mode introduced in 5.16; passkeys excluded from offline use; website passkey import from KeePass unsupported; admin recovery not in CE | Native provider integration, passkey portability and integrity under malicious server |
| Dashlane | Conditional offline access, recovery key, mobile CXP transfer | Rolling support docs, platform/account dependent; previously authenticated device required for master-password offline use | Writable local-only vault, platform/plan restrictions, current protocol guarantees |
| LastPass | Local-device recovery OTP and other account-dependent recovery paths | Rolling support community documentation; availability depends on prior setup | Offline write semantics, current client/version, export and passkey constraints |

Sources:
- https://github.com/dani-garcia/vaultwarden
- https://github.com/dani-garcia/vaultwarden/releases
- https://github.com/dani-garcia/vaultwarden/security
- https://www.passbolt.com/docs/admin/offline-mode/
- https://www.passbolt.com/docs/user/basic-features/browser/passkeys-for-websites/
- https://www.passbolt.com/docs/user/quickstart/browser/admin-assisted-recovery/
- https://www.passbolt.com/docs/user/introduction/how-passbolt-secures-your-data/
- https://support.dashlane.com/hc/en-us/articles/202625182-Can-I-access-Dashlane-offline
- https://support.dashlane.com/hc/en-us/articles/11282971791634-Account-recovery-options-for-Dashlane
- https://support.dashlane.com/hc/en-us/articles/202625092-Export-your-Dashlane-data
- https://community.lastpass.com/kb/articles/2-lastpass-troubleshooting-tips

### Audit register (discovery only)
Bitwarden lists multiple component-specific audits including mobile apps and SDK; Proton announces a January–April 2026 Pass audit; Psono announces a March 2026 Cure53 assessment covering console UI, REST API and infrastructure. These establish the existence of assessment material, not proof that any system is secure or covers our threat model. Obtain full reports and record versions, scope, exclusions, findings and retest evidence in P6.3 / subsequent validation.
- https://bitwarden.com/help/is-bitwarden-audited/
- https://proton.me/business/blog/proton-pass-audit-2026
- https://psono.com/blog/security-audit-2026

### Product conclusions
All ten named systems have initial documentary coverage. KeePassXC is a useful local-first comparator; Bitwarden and Psono are important self-hosted comparators; Google Password Manager is a usability/platform comparator. No feature combination has been established as novel. Offline use is not necessarily local-first writable use, and recovery is not a synonym for resetting account authentication. P6.1 can now be reviewed as a documentary baseline while deeper version-pinned experiments and audit/remediation review remain outstanding. No source-code audit or runtime verification performed. Historical revision 0.1 is preserved at archive/P6_01_Production_Systems_rev0.1.md.
