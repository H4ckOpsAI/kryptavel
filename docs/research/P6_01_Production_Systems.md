# P6.1 — Production-system comparison, revision 0.2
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
Version-pin product builds; verify license/edition restrictions, platform-specific offline semantics, recovery and audit scope; compare Vaultwarden, Passbolt, Dashlane and LastPass from earlier draft; laboratory tests and source-code review not performed. Do not claim novelty or superior security. P6.1 remains draft. Historical original document not yet archived in repository.
