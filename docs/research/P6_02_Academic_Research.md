# P6.2 — Academic research and existing implementations
Date: 2026-12-13. Revision 0.1. Status: initial literature mapping, review pending.
Scope: ADR-001; universal credential management, Linux-first, portable core, browser integration, optional self-hosting. LatticeVault excluded. This is based on publisher abstracts, project documentation and the QES HTML preprint, not a complete full-text review or reproduction.

## Evidence register
| Work | Type and evidence | Product relevance | Limitation / follow-up |
|---|---|---|---|
| Oesch and Ruoti, That Was Then, This Is Now (USENIX Security 2020) | Empirical evaluation of 13 managers, generation/storage/autofill | Test randomness, metadata exposure, unsafe defaults and autofill | Historical findings; do not assume current products affected |
| Hutchinson et al., Measuring the Prevalence of Password Manager Issues Using In-Situ Experiments | Empirical study, four managers across 60 sampled websites | Test form recognition, generation prompts, site password policies and autofill failures | Publisher abstract reviewed; full methods and corpus pending |
| FeIDo (ACM CCS 2022) | Implemented virtual FIDO2 token, repository available | Recovery, virtual authenticator and hardware trust | eID/TEE assumptions; repo states anonymous credentials not implemented; not reproduced |
| A Formal Analysis of the FIDO2 Protocols (ESORICS 2022) | Formal model and FIDO2Verif artifact | Explicit authentication and confidentiality properties | Model assumptions and applicability to our provider require review |
| FIDO2, CTAP 2.1, and WebAuthn 2: Provable Security and Post-Quantum Instantiation (IEEE S&P 2023) | Formal protocol analysis | Future crypto-agility and PQC feasibility | Not evidence of widespread deployed PQ passkeys |
| CASPER (USENIX Security 2025) | Research detection framework | Understand synchronized-passkey compromise | Relying-party participation; not a standalone manager or breach prevention guarantee |
| Arias Cabarcos and Mayer (SOUPS 2025) | Longitudinal study: 37 novice participants, 3-month license | Onboarding and usable security feedback | Limited sample, one product; avoid generalizing to every user |
| QES-Backed Virtual FIDO2 Authenticators (arXiv 2601.06554, 2026) | Implemented baseline, OPRF-hardened variant analyzed but not implemented | Hardware-rooted passkey protection and sync | Cross-protocol risk; proposed variant unvalidated in implementation; preprint |
| The State of Passkeys (USENIX Security 2026) | Empirical RP study, 872 passkey-enabled sites identified, 103 tested, 18 critical and 53 high severity findings | WebAuthn interoperability, negative tests | RP findings do not prove provider vulnerabilities; categories may overlap; no claim of current unpatched status |
| Passkeys in the Wild (SOUPS 2026) | Comparative analysis of 111 sites, 28 UX factors | Consistent passkey selection, clear fallback and recovery | Website behavior varies outside provider control |
| Zero Knowledge (About) Encryption (USENIX Security 2026) | Malicious-server analysis of Bitwarden, LastPass, Dashlane | Authenticated state, keys and metadata | Vendor remediation analysis pending P6.3 |
| SUNDR (OSDI 2004) | Untrusted storage protocol and fork consistency | State history, detection under explicit observation assumptions | Not a credential manager; isolated clients cannot guarantee immediate detection |

## Source register
- https://www.usenix.org/conference/usenixsecurity20/presentation/oesch
- https://www.ndss-symposium.org/ndss-paper/auto-draft-505/
- https://www.sigsac.org/ccs/CCS2022/proceedings/ccs-proceedings.html
- https://github.com/feido-token/feido
- https://github.com/CactiLab/FIDO2Verif
- https://ieeexplore.ieee.org/document/10179454/
- https://www.usenix.org/conference/usenixsecurity25/presentation/islam
- https://www.usenix.org/conference/soups2025/presentation/cabarcos
- https://arxiv.org/html/2601.06554
- https://www.usenix.org/conference/usenixsecurity26/presentation/jannett
- https://www.usenix.org/conference/soups2026/presentation/ramat
- https://www.usenix.org/conference/usenixsecurity26/presentation/scarlata
- https://www.usenix.org/conference/osdi-04/secure-untrusted-data-repository-sundr

## Candidate test themes (not approved requirements)
- Onboarding: create/unlock vault locally, explain recovery, measure time and task completion without requiring knowledge of cryptography.
- Password generation: use approved CSPRNG and test policy compatibility; no insecure silent fallback.
- Autofill: verify intended origin, iframe policy, user consent, form-change behavior and safe failure on controlled test pages.
- Passkeys: registration, authentication, user verification, fallback, origin/RP ID handling, credential selection and transfer restrictions.
- Recovery: simulate device loss, encrypted backup restore, wrong recovery secret and revoked device; separate account authentication from vault decryption.
- Sync: offline operation, concurrent changes, tamper/rollback and split views under documented assumptions.
- Formal analysis: evaluate model tools for selected security-critical protocols only after defining requirements.

## Prioritization
Primary: usable credential lifecycle, local-first operation, correct password/passkey browser behavior. Supporting: secure recovery, authenticated synchronization and platform adapters. PQC and hardware mechanisms justified by threat model and feasibility. No novelty, architecture approval or implementation claim.

## Next
Read full papers and inspect artifacts with pinned revisions; extract threat assumptions, reproducible results and limitations. P6.3 will examine malicious-server research and vendor responses. P6.2 remains an initial draft, not frozen.
