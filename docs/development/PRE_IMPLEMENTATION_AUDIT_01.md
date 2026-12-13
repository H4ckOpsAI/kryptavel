# Pre-implementation audit 01
Date: 2026-12-13 | Status: review findings, not baseline approval

## Method
Reopened 18 known repository documents, including the two historical archives, all six P6 research drafts, governance and workflow documents. This is a document consistency audit, not an exhaustive repository tree enumeration, source-code audit, or lab test. Checked selected primary source records using public documentation. Unchecked citations remain provisional.

## Findings
| ID | Finding | Disposition |
|---|---|---|
| A01 | Phase numbers and M1–M5 slices differ in granularity | Map engineering milestones to roadmap; Phase 7 draft |
| A02 | Local vault alone is not the user-facing credential manager MVP | Distinguish M1 engineering baseline, local product preview after M2/M3, sync-capable product after M4 |
| A03 | Earlier narrative placed enrollment/recovery after sync | Enrollment, revocation, recovery and rollback protections are prerequisites to enabling sync for users |
| A04 | Native messaging is not a WebAuthn authenticator API | Browser integration spike before committing passkey mechanism |
| A05 | Crypto building blocks are not a complete design | Phase 10 contract required before relevant code |
| A06 | Evidence is unevenly pinned and vendor claims not independently reproduced | Select critical evidence checks below; preserve remaining unknowns |
| A07 | Requirements lack stable IDs and test traceability | Phase 7 draft establishes IDs, scope and acceptance evidence |
| A08 | Historical archive uses superseded name/assumptions | Preserve as non-authoritative history; ADR-001 governs |
| A09 | No locked baseline or approved first milestone | Keep AGENTS guard; explicit owner approval required |
| A10 | License and business model undecided; repository public | No license selection or visibility change; resolve licensing before adopting incompatible dependencies or distribution |
| A11 | Changelog/roadmap lag recent work | Update governance docs |
| A12 | Untrusted-server protection assumes trusted endpoint and local checkpoint | Explicit threat assumptions, including same-user malware, backup rollback and availability; Phase 8 |
| A13 | P6.6 phrases LocalKey capability as fact despite project-level claims only | Treat as unverified prior-art lead; not a verified competitor capability |
| A14 | AGENTS prohibits choosing stack before lock, but Phase 9 must propose stack | Clarify coding agents cannot independently choose stack; reviewed design work can propose selection |

## Selected primary-source rechecks (2026-12-13)
| Evidence | Result | Source |
|---|---|---|
| Bitwarden unlocked offline use | Documentation explicitly read-only; no claim all future versions same | https://bitwarden.com/help/using-bitwarden-offline/ |
| KeePassXC 2.8.0 | Stable 2026-10-21 release includes external-tool remote database sync; versioned user guide supports passkeys via extension | https://keepassxc.org/blog/2026-10-21-2.8.0-released/ ; https://keepassxc.org/docs/KeePassXC_UserGuide |
| WebAuthn | Level 3 Recommendation 2026-08-25; Level 4 work exists; pin Level 3 normative baseline not floating /TR/webauthn/ | https://www.w3.org/TR/2026/REC-webauthn-3-20260825/ ; https://www.w3.org/TR/webauthn/ |
| Linux portal | Experimental, currently WebAuthn only | https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.experimental.Credential.html |
| Firefox/Chromium bridge | Allowlisted extension ID/origin, not proof of website identity | https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_messaging ; https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging |
| Windows/Android | Windows 11 24H2 plugin passkey manager; Android 14 credential provider APIs | https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/webauthn-apis ; https://developer.android.com/identity/sign-in/credential-provider |
| Malicious-server study | USENIX original three vendors; authors' expanded version reports 31 distinct attacks in four vendors, not current open vulnerability count | https://www.usenix.org/conference/usenixsecurity26/presentation/scarlata ; https://zkae.io/ |
| Argon2id and OPAQUE | RFC 9106 and 9807 confirmed; no implementation selected | https://www.rfc-editor.org/rfc/rfc9106.html ; https://www.rfc-editor.org/rfc/rfc9807.html |
| CXF | 2025-08-14 Proposed Standard exists; not claim universal implementation | https://fidoalliance.org/specs/cx/cxf-v1.0-ps-20250814.html |

## Gate disposition
No scope restart. Phase 6 remains review pending; start Phase 7 draft in parallel without approving either. Remaining: full-paper priority reviews, unverified links/author details, vendor retests, exact installed build pins, competitor demand validation, native browser runtime feasibility. Allocate empirical checks to relevant milestone gates; do not make the project wait for a full audit of every competitor. No implementation authorized.
