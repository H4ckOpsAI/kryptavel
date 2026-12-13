# Historical research archive — superseded by ADR-001

The following is the supplied December 8, 2026 historical context, retained under the former project name Cyphra. Current product direction and decisions are in MASTER_BLUEPRINT.md and docs/decisions/ADR-001-Product-Direction.md. This is a text archive, not a frozen specification. External references and historical assertions require verification.

---

# Cyphra — Master Context & Research History

**Project:** Cyphra  
**Project type:** Independent/open-source flagship security project  
**Current stage:** Research and gap analysis; implementation intentionally not started  
**Repository:** https://github.com/H4ckOpsAI/cyphra  
**Repository visibility:** Public  
**Project owner:** H4ckOpsAI  
**Status date:** 2026-12-08

---

## 1. Executive Summary

Cyphra is an independent, open-source, self-hostable credential and passkey security project that began from a practical question: Linux users need a trustworthy way to manage passwords and passkeys across browsers and devices, and existing platforms such as Google Password Manager, Windows Hello, Bitwarden, KeePassXC, Proton Pass and similar systems are tied to different ecosystems or make different trust/security trade-offs.

The original idea was to build something Linux-first and eventually cross-platform, with a strong emphasis on cryptography and especially post-quantum cryptography (PQC).

The project has since evolved substantially. Research established that the simple problem statement — "Linux does not have a password/passkey manager" — is false. Mature solutions already exist, and Linux itself now has an active effort to establish a standardized credential/passkey layer.

The research therefore shifted from building "another password manager" to investigating a deeper systems/security problem:

> Can an open-source, Linux-first, self-hostable credential platform act as a secure credential provider between browsers, Linux credential infrastructure, hardware authenticators and a self-hosted synchronization service, while minimizing trust in the synchronization server, supporting universal browser integration, and providing a crypto-agile path toward post-quantum protection?

This is a **working research hypothesis, not a final problem statement**.

Cyphra is deliberately not being treated as a college project. It is an independent personal/open-source flagship project with no academic deadline or fixed curriculum requirement.

---

# 2. How the Idea Originated

The initial inspiration came from using Kali Linux and considering how credentials and passkeys are handled on Linux.

The starting observation was roughly:

- Google Password Manager provides password/passkey storage in Google's ecosystem.
- Windows Hello provides an operating-system authentication/passkey experience on Windows.
- Android has a credential-provider architecture through Android Credential Manager.
- Bitwarden, Proton Pass, 1Password and KeePassXC provide password/passkey management across platforms.
- Linux does not have an equivalent universally dominant native credential experience comparable to the major OS ecosystems.

The initial thought was therefore:

> Could an open-source Linux password/passkey manager be built, then eventually extended into a cross-platform solution?

The project was immediately considered more interesting if it emphasized cryptography, security engineering and post-quantum cryptography rather than being another normal password manager.

The project was explicitly separated from the user's college/final-year projects. It is **not QuantumOps and must never be merged conceptually with the college PQC project**.

---

# 3. Early Architecture Idea

The first rough concept was:

```text
Browser
   ↓
Browser Extension
   ↓
Local credential manager
   ↓
Encrypted vault
   ↓
Optional self-hosted/cloud sync
```

The project would eventually support:

- Passwords
- Passkeys
- TOTP
- Secure notes
- SSH keys
- API tokens
- Recovery codes
- Certificates and other secrets

A local database and strong master-key encryption were initially considered.

The project was also discussed in terms of possible cryptographic primitives such as:

- Argon2id / strong password KDF
- AES-class symmetric encryption
- ML-KEM
- ML-DSA
- hybrid classical + PQC cryptography
- hardware-backed protection through TPM/FIDO2/YubiKey-class devices

However, an important project rule was established early:

> Do not invent new cryptographic algorithms. Use standardized and audited primitives and focus innovation on architecture, protocols, trust boundaries, crypto-agility and security engineering.

---

# 4. Self-Hosting Vision

A major requirement was that Cyphra should be open-source and self-hostable.

The intended deployment model became:

```text
                   Self-hosted Cyphra Server
                              │
                       encrypted sync
                              │
             ┌────────────────┼────────────────┐
             │                │                │
          Linux           Windows          Android
          client            later             later
             │
          browser
             │
          vault /
          passkeys
```

Anyone should eventually be able to deploy the server on:

- VPS
- home server
- NAS
- local infrastructure
- Docker/Compose
- potentially other deployment environments later

The server should not automatically be treated as trusted simply because it is self-hosted.

A core long-term design principle emerged:

> **The server should be treated as untrusted storage rather than as an authority over the user's secrets.**

This became increasingly important after studying recent malicious-server research against cloud password managers.

---

# 5. Linux-First Decision

The project initially considered Linux now and cross-platform later.

This became the preferred approach:

```text
Linux-first
   ↓
secure local vault
   ↓
browser/passkey integration
   ↓
self-hosted synchronization
   ↓
hardware integration
   ↓
crypto-agility / PQC
   ↓
Android + Windows + other clients later
```

The reasoning was:

- Linux is the user's primary security/development environment.
- Linux allows deeper experimentation with D-Bus, system services, TPMs, FIDO2, native messaging and sandboxing.
- Building every client simultaneously would dramatically increase complexity.
- A security-sensitive architecture should be proven on one platform before expanding.

---

# 6. Universal Browser Integration Became a Core Requirement

A key discussion established that Cyphra should not rely on one browser ecosystem.

The explicit requirement became:

> **Universal browser integration is a core Cyphra goal.**

Initial targets:

- Chromium-based browsers
- Firefox

The project should eventually aim for a common credential engine rather than a completely different cryptographic/security architecture per browser.

However, "universal" must be defined technically rather than marketed loosely. Browser standards, extension capabilities, native messaging, operating-system APIs and current WebAuthn implementation limitations all matter.

This requirement became one of the major research dimensions.

---

# 7. The Project Was Named Cyphra

Several names were considered.

The strongest candidates included:

- Kryvex
- Krypta
- KeyMesh
- VaultMesh
- Cyphra
- Zyphra

Between Cyphra and Zyphra, **Cyphra** was selected because it has a strong cryptography/cipher association while remaining broad enough to survive future scope expansion.

The final project identity became:

> **Cyphra — Open-source, self-hostable credential infrastructure for the post-quantum era.**

The project name is deliberately broader than "password manager" or "PQC password manager" so that the technical scope can evolve based on research.

---

# 8. GitHub Repository

The public repository was created as:

**https://github.com/H4ckOpsAI/cyphra**

The repository currently has the description:

> Open-source, self-hostable credential infrastructure for the post-quantum era

The repository is intended to become the persistent source of truth for Cyphra research and eventually the implementation.

An important workflow decision was made:

- Conversation context is useful but temporary.
- GitHub should contain the durable research and project state.
- Research should be committed progressively after review.
- Implementation should happen only after the research and architecture gates are passed.

At the time of the latest repository checks, the GitHub connector could read repository metadata but write operations through the connected integration returned HTTP 403. Therefore Git pushes may need to be performed manually from Kali until connector write access is available.

---

# 9. Working Method for Cyphra

A specific working model was agreed:

> **Cyphra is primarily a collaboration between the user and ChatGPT.**

The local coding agent is not a permanent third participant. It may be used later for implementation work when useful, but research, architecture, analysis, security reasoning and decisions remain with the user and ChatGPT.

Preferred workflow:

```text
User + ChatGPT
    ↓
Research
    ↓
Technical analysis
    ↓
Threat model
    ↓
Gap analysis
    ↓
Architecture
    ↓
Security requirements
    ↓
Coding agent only when implementation begins
    ↓
Testing
    ↓
Security review
    ↓
Git commit/push
    ↓
GitHub becomes persistent project truth
```

Another explicit rule:

> Do not let an implementation agent independently decide what the secure architecture should be.

For security-critical software, implementation should follow research-backed decisions rather than drive them.

---

# 10. Initial Existing-System Research

A major early stage was mapping the current ecosystem.

Systems were separated into layers rather than treated as equivalent products.

## 10.1 Password / credential managers

Examples:

- Bitwarden
- KeePassXC
- Proton Pass
- 1Password
- Google Password Manager

## 10.2 Platform authenticators / OS credential systems

Examples:

- Windows Hello
- Android Credential Manager
- Apple credential/passkey systems

## 10.3 Identity / access management

Examples:

- Keycloak
- Microsoft Entra ecosystem
- other IAM systems

Keycloak was specifically distinguished from a password manager. It is primarily an identity and access-management platform that can integrate WebAuthn/passkeys into application authentication flows.

## 10.4 Hardware authenticators

Examples:

- FIDO2 security keys
- YubiKey
- Nitrokey
- TPM-backed credentials
- phones used as authenticators

This distinction remains important for all future research.

---

# 11. Important Correction: Bitwarden Is Not Simply "Local"

An early mental model described Bitwarden as local because the client stores and decrypts data locally.

That was refined:

Bitwarden is normally a **client + encrypted server vault + synchronization** architecture.

The user-facing clients operate locally, but synchronization normally involves the Bitwarden server or a self-hosted equivalent.

This distinction matters when comparing:

- local-only storage,
- cloud synchronization,
- self-hosted synchronization,
- and true server-untrusted architectures.

---

# 12. Bitwarden Research Findings

Bitwarden became one of the primary reference systems.

Conceptually:

```text
                Bitwarden Server
              ┌──────────────────┐
              │ API              │
              │ database         │
              │ encrypted vault  │
              └────────▲─────────┘
                       │ HTTPS
                       │
                 Bitwarden Client
                       │
             ┌─────────┴─────────┐
             │ KDF / Key system  │
             │ local decryption  │
             │ vault              │
             └─────────▲─────────┘
                       │
                Browser extension
```

The documented key hierarchy uses a password-derived master key and cryptographic expansion, with symmetric encryption and integrity protection for vault data and public-key cryptography for some sharing/organization-related functions.

The exact algorithms must always be verified against current official documentation rather than treated as permanently fixed.

### Bitwarden browser passkeys

A particularly important architectural discovery:

Bitwarden's own engineering documentation explains that browser extensions do not currently have a standard API that allows an extension to simply register as another native passkey provider.

Therefore its browser passkey implementation can intercept/polyfill WebAuthn calls such as:

```text
navigator.credentials.create()
navigator.credentials.get()
```

and route the request through its own implementation, while retaining native browser behaviour as fallback.

This is important because it shows the structural difficulty of implementing third-party passkey providers using only today's browser extension model.

### Bitwarden browser/desktop communication

Bitwarden also has an IPC layer between clients/processes, with encrypted messaging used for the communication path.

This demonstrates that:

> "Encrypt browser-to-desktop communication" is not itself a novel feature.

Cyphra would need to solve something deeper than that.

### Bitwarden sync architecture

The current Bitwarden client performs synchronization through a service that retrieves server state, executes a crypto synchronization handler, then processes:

- profile
- folders
- collections
- ciphers
- sends
- settings
- policies
- organization/provider state

The client also processes server notifications to trigger synchronization.

This established an important research question:

> What can a malicious synchronization server manipulate even when encrypted vault contents remain secret?

---

# 13. KeePassXC Research Findings

KeePassXC became another major reference architecture.

It is:

- open source
- Linux-capable
- local-first
- based around an encrypted KDBX database
- browser-integrated
- capable of passkey operations
- independently security reviewed

The basic browser architecture is approximately:

```text
Browser
   ↓
WebExtension
   ↓
Native Messaging
   ↓
keepassxc-proxy
   ↓
local IPC / socket
   ↓
KeePassXC
   ↓
KDBX vault
```

The KeePassXC browser protocol uses session cryptography, public keys, nonces and explicit operations for password/credential and passkey interactions.

The protocol includes operations such as:

- passkeys-register
- passkeys-get

This demonstrates that explicit browser-to-vault passkey protocols already exist.

### Important KeePassXC lesson

KeePassXC's security advisories and audits demonstrate that secure storage encryption is only one part of security.

Relevant attack classes include:

- browser integration bugs
- malformed input / parser issues
- memory-safety issues
- importer vulnerabilities
- message/response handling problems

Therefore Cyphra's security model must include:

```text
crypto security
+
protocol security
+
parser security
+
IPC security
+
browser security
+
memory security
+
supply-chain security
```

### Current-state correction

An earlier description treated KeePassXC as strictly local-only.

That was later corrected because **KeePassXC 2.8.0-beta1, released in September 2026, added remote database synchronization/import functionality using external tools**.

Therefore old statements about KeePassXC having no synchronization should not be reused.

---

# 14. Proton Pass, Google Password Manager, Windows Hello, Android Credential Manager

These systems established additional reference points.

## Proton Pass

Proton Pass provides:

- Linux support
- Windows/macOS/mobile clients
- browser extensions
- passkeys
- encrypted vaults
- cross-platform synchronization

It is therefore not valid to claim that Linux + passkeys + E2EE is itself a unique opportunity.

## Google Password Manager

Google documents passkey support in Google Password Manager, including Chrome on Linux.

Android and modern credential-provider APIs also make third-party credential providers possible.

## Windows Hello

Windows Hello demonstrates a platform-integrated passkey/user-verification model where the operating system owns the credential/authenticator experience.

## Android Credential Manager

Android Credential Manager is important because it demonstrates a platform API model where the application asks the operating system/credential-provider layer for credentials.

The private key is not simply stored by the relying-party application; the credential provider controls the credential while the server stores the public key.

This provided an important comparison for the Linux research.

---

# 15. Linux Credentials / credentialsd — Major Discovery

This became one of the most important findings in the project.

There is an active open-source **Credentials for Linux** ecosystem whose stated goal is to provide a uniform Linux API for credentials and passkeys.

Important components include:

- credentialsd
- libwebauthn
- oo7 / secret-management infrastructure
- xdg-desktop-portal integration
- D-Bus-based service architecture

The project's goals explicitly include:

- creating/retrieving local credentials,
- supporting passwords, passkeys and security keys,
- supporting remote-device credentials through CTAP2 transports,
- and providing a uniform interface for third-party credential providers such as password managers.

The project explicitly says that creating a full-featured password manager is a **non-goal**. It is trying to create the platform layer that password managers can use.

This changed the Cyphra research direction significantly.

Instead of:

```text
Cyphra = isolated Linux password manager
```

we started investigating:

```text
Linux credential infrastructure
              ↓
          Cyphra provider
              ↓
          local vault
```

---

# 16. credentialsd Architecture

The current documented architecture separates:

- User
- Client
- Trusted Caller
- Gateway
- Flow Controller
- UI Controller
- Authenticator
- Credential Manager

At present, `xdg-desktop-portal` is the trusted caller.

Conceptually:

```text
Client / Browser
       ↓
xdg-desktop-portal
       ↓
   credentialsd
       ↓
Credential Manager
       ↓
Authenticator / provider
```

The project uses separate service boundaries to support least privilege.

The UI is deliberately separated from the credential service, so a UI vulnerability does not automatically expose the credential service's memory.

This was strongly aligned with Cyphra's security goals.

---

# 17. credentialsd Is Still an Evolving System

Important caution:

The Linux Credentials ecosystem is **not a finished universal Linux credential layer**.

Its browser integration is experimental.

The current development approach includes a browser extension that routes WebAuthn calls through the Linux credential service, with support for Firefox and Chromium-class browsers through a common extension codebase.

The current web-extension approach is explicitly intended to be temporary; the long-term goal is to upstream more native support into browsers.

This means Cyphra should not assume that a final Linux provider API already exists.

Instead, we must research whether Cyphra should:

- implement against the emerging API,
- contribute upstream,
- build an abstraction that can survive API changes,
- or eventually operate as a provider behind the standardized layer.

---

# 18. Open Linux Credential Research Issue

A particularly important discovery was an upstream `credentialsd` issue about:

> **Design third-party password management**

The issue concerns how third-party password managers should expose passkeys through the Linux credential-selection UI.

That means the Linux ecosystem itself is still working through exactly the integration space that Cyphra cares about.

This is a **candidate research opportunity**, not automatic proof of novelty.

Another relevant upstream issue concerns WebAuthn's **PRF extension** and its potential usefulness for password managers to derive or protect vault keys.

---

# 19. Passkey / WebAuthn / FIDO2 Research

The project then focused on understanding how passkeys actually communicate.

A simplified registration flow is:

```text
Website / Relying Party
        ↓
WebAuthn API
        ↓
Browser
        ↓
OS / Credential Provider / Authenticator
        ↓
Key generation / credential operation
        ↓
Browser
        ↓
Relying Party
```

Authentication is approximately:

```text
Relying Party
      ↓
challenge
      ↓
Browser
      ↓
Credential Provider / Authenticator
      ↓
sign challenge
      ↓
Browser
      ↓
Relying Party
      ↓
verify public key
```

The important protocol distinction is:

- **WebAuthn** is the web/browser-side API.
- **FIDO2** generally refers to WebAuthn plus CTAP-based authenticator interaction.
- **CTAP2** is the authenticator-side protocol for browser/platform clients to communicate with external authenticators.

This made another rule clear:

> Cyphra must not casually replace or weaken WebAuthn origin/RP-ID semantics.

Passkeys are intentionally scoped to relying parties, and browser/origin enforcement is a critical security boundary.

---

# 20. Universal Browser Integration — Final Requirement

The project explicitly decided:

> **Universal browser integration is a core Cyphra requirement.**

Initial targets:

- Firefox
- Chromium-based browsers

The intended direction is to avoid making the browser extension itself the full cryptographic/credential authority if the operating-system credential layer can provide a cleaner boundary.

Current ecosystem comparison:

```text
Bitwarden
    → browser WebAuthn interception/polyfill

KeePassXC
    → extension + native messaging + desktop vault

credentialsd
    → Linux credential API + experimental browser bridge
```

The research opportunity is therefore not simply "support Chrome and Firefox." It is to investigate whether a **single security architecture** can support both browsers through a standardized Linux credential layer and only minimal browser-specific code.

---

# 21. Self-Hosted Synchronization Research

The next major topic became synchronization.

A generic self-hosted Cyphra model is:

```text
Cyphra Client
       ↓
 encrypted state
       ↓
Self-hosted server
       ↓
 encrypted state
       ↓
Other client
```

The important question is:

> What if the server is malicious?

The project therefore moved beyond a simple "encrypted server database" model.

The server should eventually be treated as potentially able to:

- read all stored ciphertext
- modify stored data
- delete data
- replay old data
- reorder data
- substitute public keys
- modify metadata
- influence device relationships
- attempt crypto downgrade
- give different clients different states

But the server should not automatically be able to learn plaintext secrets that never leave the trusted client boundary.

---

# 22. Major Malicious-Server Research

A major 2026 USENIX Security study analyzed cloud password managers under a malicious-server threat model.

It reported:

- 12 distinct attacks against Bitwarden
- 7 against LastPass
- 6 against Dashlane

The attacks demonstrated that an encrypted vault can still be vulnerable through manipulation of surrounding metadata, key relationships, cryptographic parameters, organization information and other protocol state.

Important root-cause categories included:

- missing or insufficient key authentication
- unauthenticated metadata
- key substitution
- KDF parameter manipulation
- organizational state manipulation
- downgrade paths
- inadequate binding between encrypted data and associated context

This produced one of the strongest Cyphra security principles:

> **Encrypting the vault is not sufficient. Security-critical state around the vault must also have strong authenticity, integrity, freshness and downgrade protections.**

The work is important because it shows that a "zero-knowledge" or "encrypted-server" design is not automatically robust against an actively malicious synchronization server.

---

# 23. Cyphra Server Trust Principle

A long-term Cyphra design direction emerged:

> **The server is storage, not authority.**

This is stronger than:

> "The server cannot decrypt the vault."

The server should ideally not be able to silently control:

- keys
- metadata
- vault versions
- cryptographic mode
- device relationships
- sharing
- recovery
- KDF parameters
- current state

without the client being able to detect and reject the manipulation.

---

# 24. Security Properties Cyphra Should Eventually Target

The following became the working security-property checklist.

## Confidentiality

An attacker controlling the synchronization server cannot recover vault plaintext from stored ciphertext.

## Vault-wide integrity

The server cannot silently modify, insert, delete or swap security-sensitive vault state.

## Authenticity

Cryptographic keys and security relationships are authenticated.

## Freshness

The client can detect stale or replayed state where required.

## Anti-rollback

A malicious server cannot silently restore an older vault state.

## Downgrade resistance

A malicious server cannot silently force obsolete cryptographic algorithms or weaker key parameters.

## Origin correctness

WebAuthn RP-ID/origin guarantees remain intact.

## Least privilege

Browser extension, UI, server, helper and provider processes have only the authority they require.

## Controlled plaintext lifetime

Plaintext secrets exist in memory for as little time as practical, with explicit lock/zeroization strategies where feasible.

## Recovery security

Recovery cannot become a hidden backdoor into the vault.

## Update security

Release and update mechanisms cannot silently replace the cryptographic/security core.

---

# 25. Why Encryption Alone Is Not Enough

A strong principle emerged from the literature and current product designs:

A system can encrypt:

```text
password = encrypted
```

and still be vulnerable if:

```text
key relationship = unauthenticated
metadata = unauthenticated
version = unauthenticated
KDF parameter = unauthenticated
organization membership = unauthenticated
```

This led to the idea of **cryptographic binding**.

Conceptually, authenticated encryption may need to bind security-relevant context, for example:

```text
AEAD(
    plaintext,
    associated_data =
        vault_id
        + item_id
        + context
        + version
        + algorithm_id
)
```

This is not a frozen Cyphra construction. It is a research direction derived from the security literature.

---

# 26. Recovery Became a First-Class Security Problem

Recovery was initially considered just a user feature.

Research changed that view.

A recovery mechanism is another path to the vault:

```text
Normal authentication
        ↓
Vault key

Recovery authentication
        ↓
Alternate key path
        ↓
Vault key
```

If that alternate path is weakly authenticated, recovery becomes a backdoor.

Therefore:

> **Cyphra recovery must be designed as part of the core threat model, not added after the vault works.**

---

# 27. Memory Security Became Important

The research of existing managers also showed that cryptographic strength does not end at disk encryption.

While unlocked, clients may hold:

- vault keys
- decrypted passwords
- passkey credentials
- cryptographic material

in memory.

Cyphra should eventually investigate:

- automatic locking
- minimum plaintext lifetime
- memory zeroization
- memory locking where appropriate
- core-dump restrictions
- swap considerations
- debugger/ptrace considerations
- process isolation

However, no unrealistic claim should be made about perfect erasure in ordinary user-space Linux.

---

# 28. Threat Model — Current Candidate

Cyphra should initially consider these attackers.

## Malicious synchronization server

Can:

- read ciphertext
- modify ciphertext
- delete state
- replay state
- reorder state
- substitute metadata
- attempt key substitution
- attempt algorithm downgrade
- send inconsistent views to different clients

## Malicious website

Should not be able to obtain credentials scoped to another RP ID/origin.

## Compromised browser extension

Should have as little authority over the vault and cryptographic core as practical.

## Malicious local process

Should not be able to arbitrarily request credentials through IPC just because it runs as the same Unix user.

## Compromised UI

Should not automatically gain unrestricted access to credential-service memory.

## Malformed vault/network input

Every parser and serialized object is hostile input.

## Supply-chain attacker

Could attempt dependency compromise, malicious update or CI/release compromise.

### Initial out-of-scope foundations

The primary model does not initially assume the Linux kernel itself is malicious or compromised, nor does it initially cover unrestricted physical hardware compromise or a fully compromised root environment.

These can become extended threat models later.

---

# 29. Academic Research Phase

A separate research phase was carried out to distinguish:

1. implemented research prototypes,
2. experimental/demo implementations,
3. formal/theoretical work,
4. surveys/reviews,
5. security attack/evaluation research.

This classification is now a permanent Cyphra research requirement.

A paper proposing an architecture must **not** be treated the same as a paper that provides working source code, experiments and a reproducible prototype.

---

# 30. Important Research Prototype: QES-Backed Virtual FIDO2 Authenticators

A 2026 paper investigated **QES-backed virtual FIDO2 authenticators**.

The architecture involved:

```text
Browser
   ↓
Virtual FIDO2 Authenticator
   ↓
encrypted credential store
   ↓
hardware-backed PKCS#11 token
```

Encrypted credential data could be synchronized through an untrusted cloud server while preserving ordinary WebAuthn/FIDO2 interaction with the relying party.

The work also demonstrated a **cross-protocol attack** against a deterministic key-derivation approach where an attacker could cause the same hardware signing operation and derive the vault-encryption master key.

An OPRF-hardened design was proposed, but the hardened design was not fully implemented in the same way as the baseline.

### Cyphra relevance

Very high.

But it means Cyphra cannot claim to be the first self-hosted/untrusted-server passkey synchronization concept.

The research gap must be narrower.

---

# 31. FeIDo

FeIDo explored recoverable virtual FIDO2 tokens using electronic IDs and hardware-protected execution.

It included an actual prototype with components such as:

- credential service
- middleware
- browser extension
- database server

The major contribution was secure recoverability of FIDO2 credentials after token loss.

### Cyphra relevance

High for:

- recovery design
- virtual authenticators
- browser integration
- key derivation

It demonstrates that recovery of FIDO credentials has been a research problem for years.

---

# 32. Post-Quantum Password Manager Prototype

A 2022 paper titled roughly *A Password Manager for Post-Quantum Era* implemented a desktop password-management prototype using early PQC algorithms such as Kyber and Dilithium, with proxy/server architecture and client-side encryption.

Its repository/code demonstrated that:

> A PQC-based password manager is not a new idea and has already been prototyped.

The major limitation for Cyphra is that the architecture is much closer to:

```text
password manager
+
PQC transport
```

rather than:

```text
WebAuthn/FIDO2
+
Linux credential provider
+
hostile-server synchronization
+
crypto-agility
```

Also, the early algorithm names predate the final NIST standardized names:

- ML-KEM
- ML-DSA
- SLH-DSA

Therefore this work is useful as historical prior art, not as the final cryptographic baseline.

---

# 33. CASPER

CASPER is a 2025 USENIX Security research framework for detecting compromise of synchronized passkeys on the cloud.

It is primarily an RP-side detection mechanism rather than a credential manager.

It demonstrates that:

> Even if the credential provider is compromised, the relying party may need additional ways to detect suspicious authentication.

It includes a Go prototype and formal/model-checking artifacts.

### Cyphra relevance

High for threat modeling and future security-analysis tooling.

---

# 34. State of Passkeys / PASSKEYS-ATTACKER

A major 2026 USENIX Security study empirically evaluated the security of real-world passkey deployments.

It:

- identified hundreds of passkey-enabled relying parties,
- tested a large subset,
- developed multiple attack categories,
- built a browser-extension-based attacker/testing framework,
- produced reproducible artifacts.

The research demonstrated that real-world WebAuthn/passkey deployments frequently contain serious implementation mistakes even when the underlying cryptographic standard is sound.

This reinforced another major Cyphra principle:

> **Passkey security is not just cryptographic security. Integration, origin handling, state management and protocol implementation matter enormously.**

The project artifacts are publicly available and should eventually be studied in more detail for defensive security testing ideas.

---

# 35. Formal FIDO2 / WebAuthn Research

Important formal work has analyzed:

- FIDO2
- CTAP2
- WebAuthn
- security goals
- unlinkability
- authentication
- rebinding
- parallel sessions
- Client PIN behavior
- post-quantum security
- downgrade resilience

One particularly important 2023 IEEE S&P paper showed how post-quantum security can be obtained in FIDO2/WebAuthn under appropriate conditions and limited protocol extensions.

Another formal-analysis line produced tooling such as FIDO2Verif for protocol verification.

### Cyphra relevance

Critical.

This supports the eventual goal of combining:

```text
implementation tests
+
fuzzing
+
property-based testing
+
formal protocol analysis
```

for the most security-sensitive portions of Cyphra.

---

# 36. Device-Bound vs Synced Credentials

Research comparing device-bound and synchronized passkeys showed that synchronized credentials shift a large amount of trust into the passkey provider.

This is highly relevant to Cyphra because the project is intentionally self-hostable.

The key question becomes:

> If a user controls the provider/server, what trust is still placed in the infrastructure?

This reinforced the idea of explicitly defining the synchronization server as potentially malicious.

---

# 37. Recovery and End-to-End Encryption Research

Systematization/review work on web authentication and recovery in the age of end-to-end encryption reinforces the idea that recovery mechanisms can become alternate trust paths.

Cyphra therefore cannot treat:

```text
recovery
sharing
backup
new-device enrollment
```

as secondary features.

They are all part of the cryptographic trust model.

---

# 38. PQC Research

A dedicated PQC/password-management survey was found and used as a literature discovery source.

The broader conclusion is:

> PQC + password management is already an active research subject.

Therefore:

> "Cyphra uses PQC" is not a sufficient novelty claim.

NIST has standardized:

- **FIPS 203 — ML-KEM**
- **FIPS 204 — ML-DSA**
- **FIPS 205 — SLH-DSA**

The project should eventually also consider the evolving PQC standardization landscape, including additional KEM work such as HQC.

Another important point emerged:

> Cyphra should be crypto-agile rather than hard-coded to one PQC primitive.

A long-lived credential platform may need to migrate algorithms over time.

---

# 39. What Cyphra Is NOT

The research has already rejected several naive product descriptions.

Cyphra is **not** simply:

- the first Linux password manager
- the first Linux passkey manager
- the first self-hosted credential manager
- the first passkey synchronization system
- the first encrypted vault
- the first hardware-backed credential manager
- the first PQC password manager

All of these ideas already have existing products or research prototypes.

---

# 40. Emerging Cyphra Research Gap

The current strongest hypothesis is a combination rather than a single feature.

Candidate direction:

> **A Linux-first, open-source, self-hostable credential provider and vault architecture that integrates with emerging Linux credential infrastructure, minimizes reliance on privileged browser-extension logic, treats the synchronization server as potentially malicious, provides verifiable integrity/freshness/downgrade properties, and supports crypto-agile migration toward post-quantum protection while maintaining standards-compatible WebAuthn/FIDO2 behavior.**

This remains **provisional**.

The project must be willing to narrow or reject this if future evidence shows that existing systems already solve it adequately.

---

# 41. Candidate Cyphra Architecture

A conceptual model currently under investigation is:

```text
                         WEBSITE
                            │
                         WebAuthn
                            │
                            ▼
                         BROWSER
                            │
                standardized credential API
                            │
                            ▼
                 LINUX CREDENTIAL LAYER
                            │
                            ▼
                      CYPHRA PROVIDER
                            │
             ┌──────────────┼──────────────┐
             │              │              │
            VAULT        HARDWARE        CRYPTO
             │           FIDO2/TPM        ENGINE
             │
             │ encrypted synchronization
             ▼
            SELF-HOSTED SERVER
                UNTRUSTED
```

This is a conceptual research target, **not a final architecture**.

---

# 42. Candidate Security Architecture Principles

Future Cyphra design should strongly consider:

### Server as untrusted storage

The server should not automatically be trusted with authority over the vault state.

### Least privilege

Separate:

- browser integration
- credential provider
- vault
- UI
- cryptographic core
- hardware interfaces
- synchronization

where practical.

### Thin browser integration

The browser extension should ideally be a bridge rather than the entire security-critical credential system.

### Strong cryptographic binding

Security-sensitive metadata and context may need cryptographic authentication alongside ciphertext.

### Explicit freshness

Use versions/epochs/nonces/counters or other mechanisms as appropriate to detect stale state.

### Anti-rollback

Older valid ciphertext should not automatically become accepted current state.

### Downgrade resistance

Algorithm migration must be explicit and resistant to server-induced downgrade.

### Recovery as a first-class security path

Recovery should be subject to the same or explicitly documented security assumptions as ordinary access.

### Crypto-agility

Cryptographic mechanisms should be replaceable without silently breaking the security model.

### No custom cryptography

Cyphra should use standardized primitives, audited implementations and well-defined protocols.

---

# 43. Universal Browser Requirement — Finalized

This requirement is **locked** for Cyphra:

> **Universal browser integration is a core project requirement.**

Initial browsers:

- Firefox
- Chromium-based browsers

The technical research must determine the best combination of:

- WebAuthn
- WebExtensions
- Native Messaging
- Linux credential APIs
- xdg portals
- `credentialsd`
- browser-specific integration where unavoidable

The long-term objective is to minimize browser-specific security logic while still supporting major browsers reliably.

---

# 44. Security Checklist for Future Implementation

Before production-quality implementation, the following should be evidence-backed and testable:

```text
[ ] Server cannot decrypt vault
[ ] Server cannot silently alter vault state
[ ] Server cannot inject arbitrary credentials
[ ] Server cannot silently roll back vault state
[ ] Server cannot force cryptographic downgrade
[ ] Public keys and trust relationships are authenticated
[ ] Security-critical metadata is cryptographically bound where needed
[ ] Recovery does not bypass the trust model
[ ] Sharing does not bypass the trust model
[ ] Browser origin/RP-ID protections are preserved
[ ] Extension privileges are minimized
[ ] UI process cannot directly obtain core credential memory
[ ] IPC callers are authenticated/authorized
[ ] Hostile serialized input cannot compromise the core
[ ] Plaintext lifetime is minimized
[ ] Locking and memory cleanup are defined
[ ] Algorithm migration is explicit
[ ] Updates/releases are integrity-protected
[ ] Security properties have negative tests
[ ] Security-critical protocols have formal or model-based analysis where appropriate
```

---

# 45. Research Pipeline Established

The project is now organized into the following major phases:

```text
PHASE 0 — Identity / Scope
    ✅ Complete

PHASE 1 — Existing Ecosystem
    ✅ Major initial research complete

PHASE 2 — Linux Credential Infrastructure
    ✅ Major initial research complete

PHASE 3 — WebAuthn / FIDO2 / Passkey Communication
    ✅ Major initial research complete

PHASE 4 — Security / Threat Model
    ✅ Initial threat model established

PHASE 5 — Academic Research
    ✅ Initial literature map established

PHASE 6 — Evidence-backed Gap Analysis
    ← NEXT

PHASE 7 — Cyphra Security Requirements

PHASE 8 — Threat Model v1.0 / Security Invariants

PHASE 9 — Architecture Specification

PHASE 10 — Cryptographic Design

PHASE 11 — Linux Prototype

PHASE 12 — Universal Browser Integration Prototype

PHASE 13 — Self-hosted Synchronization Prototype

PHASE 14 — Security Testing / Fuzzing / Negative Testing

PHASE 15 — PQC / Hybrid / Crypto-agility Integration

PHASE 16 — Cross-platform Expansion
```

---

# 46. Immediate Next Step

The next task is **not coding**.

The next task is the evidence-backed **Cyphra Gap Analysis**.

For every candidate capability, compare:

```text
Production systems
        vs
Open-source implementation
        vs
Academic prototype
        vs
Formal research
        vs
Known attacks
        vs
Linux standardization
        ↓
Remaining gap
        ↓
Can it be measured?
        ↓
Can Cyphra realistically improve it?
```

The resulting matrix should determine which parts of the current vision survive.

If a proposed feature is already solved adequately by Bitwarden, KeePassXC, Proton Pass, PWDnow, `credentialsd` or an academic prototype, it should not be claimed as Cyphra novelty.

---

# 47. What Could Kill the Project Direction

Cyphra should be willing to reject or significantly narrow its original idea if research shows that:

- an existing open-source system already provides the same security properties,
- the Linux credential ecosystem makes the intended provider architecture redundant,
- PQC provides no meaningful advantage for the relevant threat model,
- browser standards prevent the intended secure integration,
- the remaining differences are primarily UI/product polish rather than a security or systems contribution,
- or a mature existing product already solves the complete proposed problem.

This is an important project principle:

> **The goal is to discover a defensible security contribution, not to force a novelty claim.**

---

# 48. Long-Term Vision

If the research ultimately validates the idea, Cyphra could grow into:

```text
Cyphra
│
├── Cyphra Vault
├── Cyphra Passkeys
├── Cyphra Linux Provider
├── Cyphra Browser Integration
├── Cyphra Server
├── Cyphra CLI
├── Cyphra Crypto Engine
│      ├── Classical
│      ├── Hybrid
│      └── PQC
├── Hardware integration
│      ├── FIDO2
│      ├── TPM
│      └── security keys
└── Future clients
       ├── Android
       └── Windows
```

However, **none of these future modules should be treated as guaranteed scope** until research and implementation constraints justify them.

---

# 49. Core Project Philosophy

Cyphra should follow these principles throughout its life:

1. **Research before implementation.**
2. **Threat model before cryptography selection.**
3. **Security properties before features.**
4. **Standards before custom protocols.**
5. **Audited primitives before novel cryptography.**
6. **Least privilege throughout the system.**
7. **Server treated as untrusted wherever practical.**
8. **Universal browser integration as a core requirement.**
9. **Crypto-agility rather than hard-coded PQC marketing.**
10. **No claims of being "unhackable."**
11. **Distinguish facts, evidence, hypotheses and assumptions.**
12. **Be willing to reject the original idea if the evidence says it is already solved.**

---

# 50. Current Project State — Snapshot

## Identity

**Name:** Cyphra

**Tagline:** Open-source, self-hostable credential infrastructure for the post-quantum era.

**Repository:** https://github.com/H4ckOpsAI/cyphra

## Current status

**Research / pre-implementation**

## Locked decisions

- Cyphra is an independent project, separate from all college projects.
- Linux-first.
- Cross-platform later.
- Open source.
- Self-hostable.
- Universal browser integration is a core requirement.
- Firefox + Chromium are initial browser targets.
- PQC is a major research direction, not a forced feature in every protocol layer.
- No custom cryptographic algorithms.
- Security and threat modeling come before implementation.

## Strongest current research directions

1. Linux-native credential-provider integration.
2. Universal browser integration with minimal browser-side trust.
3. Self-hosted synchronization under a malicious-server threat model.
4. Strong vault-wide integrity/freshness/downgrade guarantees.
5. Recovery and sharing security.
6. Crypto-agility.
7. PQC migration around credential lifecycle rather than simplistic "PQC password manager" branding.

## Current working hypothesis

> Cyphra may be able to provide a stronger, Linux-first, self-hostable credential-provider architecture that integrates cleanly with browser and Linux credential infrastructure, minimizes trust in synchronization servers, and provides a crypto-agile path toward post-quantum protection.

**Confidence:** Not yet sufficient to freeze as the final research problem.

## Next concrete task

**Phase 6 — Evidence-backed Gap Analysis.**

The gap analysis should determine the final product/research problem before implementation begins.

---

# Appendix A — Important External Research References

The following references were identified during the research conversation and should be independently re-verified before becoming normative Cyphra architecture decisions.

### Linux credential infrastructure

- Credentials for Linux: https://github.com/linux-credentials
- credentialsd: https://github.com/linux-credentials/credentialsd
- credentialsd goals: https://github.com/linux-credentials/credentialsd/blob/main/GOALS.md
- credentialsd architecture: https://github.com/linux-credentials/credentialsd/blob/main/ARCHITECTURE.md
- credentialsd security: https://github.com/linux-credentials/credentialsd/blob/main/SECURITY.md
- credentialsd third-party password-manager issue: https://github.com/linux-credentials/credentialsd/issues/26

### Bitwarden

- Architecture: https://contributing.bitwarden.com/architecture/
- Cryptography guide: https://contributing.bitwarden.com/architecture/cryptography/crypto-guide/
- Passkey browser provider: https://contributing.bitwarden.com/architecture/deep-dives/passkeys/implementations/provider/browser-extension/
- IPC: https://contributing.bitwarden.com/architecture/deep-dives/ipc/
- Security FAQ: https://bitwarden.com/help/security-faqs/
- Encryption documentation: https://bitwarden.com/help/what-encryption-is-used/

### KeePassXC

- User guide: https://keepassxc.org/docs/KeePassXC_UserGuide
- Audits: https://keepassxc.org/audits/
- Browser integration: https://github.com/keepassxreboot/keepassxc-browser
- Browser protocol: https://github.com/keepassxreboot/keepassxc-browser/blob/develop/keepassxc-protocol.md
- Security advisories: https://github.com/keepassxreboot/keepassxc/security/advisories
- Changelog: https://github.com/keepassxreboot/keepassxc/blob/develop/CHANGELOG.md

### Passkeys / WebAuthn / FIDO

- W3C WebAuthn: https://www.w3.org/TR/webauthn/
- FIDO specifications: https://fidoalliance.org/specifications/
- Android Credential Manager: https://developer.android.com/identity/passkeys
- Google passkey documentation: https://developers.google.com/identity/passkeys/
- Windows passkeys / Hello: https://learn.microsoft.com/en-us/windows/security/identity-protection/passkeys/

### Academic and security research

- USENIX Security 2026 password-manager malicious-server research: https://www.usenix.org/conference/usenixsecurity26/presentation/scarlata
- USENIX prepublication PDF: https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_scarlata.pdf
- USENIX Security 2026 State of Passkeys: https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_jannett.pdf
- State of Passkeys artifacts: https://github.com/RUB-NDS/state-of-passkeys-artifacts
- QES-backed Virtual FIDO2 Authenticators: https://arxiv.org/html/2601.06554
- FIDO2/CTAP/WebAuthn provable security and PQ instantiation: https://ieeexplore.ieee.org/document/10179454/
- FIDO2Verif: https://github.com/CactiLab/FIDO2Verif
- CASPER: https://www.usenix.org/conference/usenixsecurity25/presentation/islam
- Device-bound vs synced credentials: https://arxiv.org/abs/2501.07380
- PQC password-management survey: https://www.jetir.org/view?paper=JETIR2511349
- FeIDo project: https://github.com/feido-token

### PQC standards

- NIST FIPS 203 / ML-KEM: https://csrc.nist.gov/pubs/fips/203/final
- NIST FIPS 204 / ML-DSA: https://csrc.nist.gov/pubs/fips/204/final
- NIST FIPS 205 / SLH-DSA: https://csrc.nist.gov/pubs/fips/205/final
- NIST PQC program: https://www.nist.gov/pqc

---

# Appendix B — Research Discipline

This document is a consolidated historical/context record. It should not be mistaken for a frozen technical specification.

When future evidence contradicts any statement here:

1. retain the historical statement if it explains how the project evolved,
2. update the current-state documents,
3. record the correction explicitly,
4. avoid carrying obsolete assumptions into architecture or code.

The intended long-term source-of-truth hierarchy is:

```text
Current verified standards / upstream technical evidence
                ↓
Current Cyphra research dossier
                ↓
Cyphra architecture specification
                ↓
Cyphra implementation
                ↓
Conversation context
```

Conversation remains useful for reasoning and decisions, but the repository should ultimately contain the durable project truth.

---

**End of Cyphra Master Context**