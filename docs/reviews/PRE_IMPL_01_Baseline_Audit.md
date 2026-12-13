# PRE-IMPL-01 — Baseline consistency audit

Date: 2026-12-13 | Rev 0.1 | Maintainer review pending

## Scope and evidence
Reopened 16 known current documentation paths plus the historical context and original P6.1 archive. Repository metadata: public; main; admin/push/read permission flags present. The historical archive headings and selected markers were inspected; no byte-for-byte original comparison or comprehensive secret scan. No complete tree enumeration, source-code audit, build, runtime test or independent cryptographic review. Selected primary references were rechecked, not every claim/link. ADR-001 is authoritative for product direction.

## Verified source anchors (2026-12-13)
- https://bitwarden.com/help/using-bitwarden-offline/ — unlocked offline clients read-only.
- https://keepassxc.org/blog/2026-10-21-2.8.0-released/ — external-tool database synchronization; no inference of hostile-server protocol guarantees.
- https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.experimental.Credential.html — experimental, WebAuthn only.
- https://www.w3.org/TR/2026/REC-webauthn-3-20260825/ — Level 3 Recommendation; actual browser support still needs testing.
- https://specifications.freedesktop.org/secret-service/latest/ch10.html — no mandatory access control mechanism.
- https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_messaging and https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging — extension allowlists, not website origin authentication.
- https://www.usenix.org/conference/usenixsecurity26/presentation/scarlata — 12+7+6 historical findings; https://zkae.io/ — 31 expanded findings; not current unpatched counts. Expanded paper landing page could not be opened in this pass; authors' site confirms aggregate. Full-paper review pending.
- https://fidoalliance.org/specs/cx/cxf-v1.0-ps-20250814.html — non-zero-counter passkeys excluded; imported counters zero and not incremented under this specification.
- https://github.com/webtech781/localkey — documented local password and passkey project; claims not independently tested.
- https://www.rfc-editor.org/rfc/rfc9106.html and https://www.rfc-editor.org/rfc/rfc9807.html — Argon2 and OPAQUE references; not selected implementations.

## Findings and proposed disposition
| ID | Finding | Disposition |
|---|---|---|
| AUD-01 | Drafts must not become approved contracts | Explicit authority hierarchy; Phase 7 draft only |
| AUD-02 | AGENTS prohibits choosing stack before lock although architecture design must propose/select stack before lock | Clarify pre-lock planning versus dependency installation or implementation; owner approves selection |
| AUD-03 | Sync dependencies could be misread as recovery/enrollment later | Require enrollment, revocation, authenticated state, recovery and failure handling before sync release; local backup/restore designed in M1 |
| AUD-04 | Competitor release and runtime evidence incomplete | Keep documentation-only labels; prioritize KeePassXC, Bitwarden and LocalKey in bounded experiments |
| AUD-05 | Historical vulnerabilities and vendor remediation not equivalent to present exposure | Keep dated evidence; no current exposure claim; issue-specific independent review outstanding |
| AUD-06 | MVP versus public release ambiguity | Define engineering slices, integrated Linux MVP and separate production release gate |
| AUD-07 | Public repo, undecided license, name clearance | Owner decision before external contributions/distribution; no implicit license; no real credentials |
| AUD-08 | Missing traceability matrix | Phase 7 requirement IDs, milestones and candidate tests; refine in Phases 8–10 |
| AUD-09 | No validated market gap | Combination/usability is a hypothesis, not novelty. Benchmark against existing products |
| AUD-10 | Local vault integrity does not prove freshness after filesystem rollback | Separate local tamper detection from remote checkpoint guarantees; explicit restore semantics and residual risk |
| AUD-11 | Passkey private-key non-disclosure during authentication must not contradict authorized transfer | Distinguish normal signing from explicitly authorized, supported export; hardware-bound credentials not exportable |
| AUD-12 | Review workflow is policy, not enforced branch protection | No branch protection verified; verify actual merge settings and protections before implementation |

## Gate disposition
Phase 6 documentary coverage exists; selected claims confirmed; not locked. Draft Phase 7 may proceed in parallel without authorizing implementation. Full-paper review and version-pinned verification remain tracked; avoid blocking M1 on unrelated competitor audits or future platform features. Security-critical local vault contracts and dependencies must be resolved before M1. No code, tests, architecture/crypto choice or owner approval implied.

## Repository write limitation
The GitHub connector could retrieve existing documents, but its file creation/update actions were absent during this session. The attempted file creation returned a tool-not-available error; no new repository commit was made. This audit and the requirements draft are supplied locally in a documentation-only bundle, not represented as current main.