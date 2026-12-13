# P6.4 — Linux, browser and future platform feasibility
Date: 2026-12-13 | Rev 0.1 | Documentary draft; not frozen.
ADR-001 applies. No product code, runtime test or architecture selection.

## Evidence
| Integration | Documented status | Proposed disposition |
|---|---|---|
| Linux credentialsd/libwebauthn | D-Bus credential infrastructure; upstream portal patches and third-party-provider design work | Track; experimental adapter only until stable support verified |
| XDG Credential portal | Explicit experimental interface; WebAuthn only | Not a mandatory MVP dependency |
| FreeDesktop Secret Service | Generic secret item API; access control not mandated | Optional separate scoped adapter; do not expose entire vault |
| Firefox/Chromium native messaging | Extension identity allowlists; process/manifest differences | Initial bridge candidate; allowlists not proof of website identity or same-user malware resistance |
| KeePassXC | Browser integration supports passkeys; Secret Service supported | Strong precedent; evaluate protocol behavior and packaging |
| Flatpak/Snap | Sandbox may prevent native messaging; KDE documents proxy limitation | Initial native-package test matrix; separate sandbox milestone |
| Windows | WebAuthn plugin passkey manager support documented for Windows 11 24H2 onward | Future adapter; verify versions and packaging |
| Android | Credential-provider APIs from Android 14 | Future adapter; verify caller/origin trust and credential types |
| Apple | AuthenticationServices credential provider extension supports passkeys | Future feasibility; entitlement and distribution requirements |
| LocalKey | Project claims local password/passkey manager, native messaging, Python/SQLite | Additional competitor; no code/runtime/security audit performed |
| Fenko Vault | Project describes browser local passkey/MFA and Android provider; explicitly research/developer tool | Relevant partial overlap, not production reference |

## Trust boundary considerations
A password must eventually be disclosed to the intended page or app; passkey private key should not be returned to the browser integration during authentication. Native messaging identifies allowed extension callers, not the relying party. Browser privileged context must validate tab/frame/origin and request binding independently of page-supplied claims. Respect WebAuthn RP ID, challenge, user presence/verification and fallback semantics. Avoid claiming an extension intercept is equivalent to a native platform authenticator. Threat model includes hostile pages, spoofed IPC, competing extensions and compromised package updates; privileged malware separate residual risk. D-Bus session membership alone does not establish authorization.

## Candidate lab matrix (not executed)
Linux Debian-family and one mainstream desktop distro; pinned Firefox and Chromium versions, X11/Wayland where applicable, non-sandboxed initial packages. Later Flatpak/Snap separately. Synthetic HTTPS relying parties, password forms, same/foreign origins, nested frames, multiple profiles, locked vault, disconnect, concurrent requests, malformed messages, UV/UP and cancellation. Validate fallback to other authenticators and not silently swallow unrelated requests. Record OS/browser/package/desktop versions, commands, results and limitations.

## Sources checked 2026-12-13
https://github.com/linux-credentials/credentialsd
https://github.com/linux-credentials/credentialsd/releases
https://github.com/linux-credentials/credentialsd/issues/26
https://github.com/linux-credentials/libwebauthn
https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.experimental.Credential.html
https://specifications.freedesktop.org/secret-service/latest/ch10.html
https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_messaging
https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging
https://keepassxc.org/docs/KeePassXC_UserGuide
https://linux.kde.org/docs/password-managers/
https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/webauthn-apis
https://developer.android.com/identity/sign-in/credential-provider
https://developer.apple.com/documentation/BundleResources/Information-Property-List/NSExtension/NSExtensionAttributes/ASCredentialProviderExtensionCapabilities
https://www.w3.org/TR/2026/REC-webauthn-3-20260825/
https://github.com/webtech781/localkey
https://github.com/FenkoHQ/passkey-vault

## Exit
Browser bridge is plausible, not proven. Portal and OS-wide integration should not gate first local vault. Portable core is a design objective, not permission to assume identical UX/security across platforms. Pin dependencies and test before implementation claims.
