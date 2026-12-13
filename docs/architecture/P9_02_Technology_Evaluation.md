# Phase 9 — Technology evaluation and candidate decisions
Date: 2026-12-13 | Rev 0.1 | PROPOSED, owner approval pending
Qualitative engineering assessment against FR-01–14, SR-01–18 and INV-01–14. Documentation checked, no benchmarks, dependency audits or prototype builds. No version pin selected yet.

## Language
Rust preferred for M1: compiler-checked ownership without tracing GC, native binaries and cross-platform library targets, Cargo workspace and lockfile. Safe Rust reduces memory-safety classes, does not guarantee secrecy or correct crypto; unsafe/FFI/dependencies/copies/swap remain. Go alternative: simpler development, mature crypto/networking, GC makes controlling memory lifetime harder; C++ alternative: native integration, manual memory safety burden; Python useful for test/tooling, not proposed trusted core due to runtime/copy/packaging control. Learning cost Rust moderate/high; favor small API and reviewed crates over performance claims. C#/.NET and other platforms not exhaustively benchmarked. No claim Rust uniquely secure.

## Persistence
| Option | Strength | Cost / disposition |
|---|---|---|
| Bounded authenticated encrypted snapshot | Small single-user state, simple backup, no plaintext SQL/journals, whole-state validation | Full read/write cost, atomic durability/locking burden, custom format risk. Preferred M1 storage shape, not cryptographic design approval |
| Established KDBX 4.1 via maintained reviewed library | Documented format, compatibility, existing security design | Exact library support, parser bounds, record/passkey evolution and nonce/key semantics need review. P10 compare before choosing native format |
| SQLCipher | Mature SQLite transactions, encrypted pages/HMAC | Native build/FFI, journaling/sidecars, page integrity not global freshness, key management and migration; viable if snapshot constraints fail |
| Plain SQLite with per-field encryption | Query/index convenience | Metadata and journal leakage, record-set integrity complexity; not M1 default |

No custom vault crypto simply because a snapshot is chosen. P10 must select existing reviewed format/library or explicitly justify a minimal reviewed envelope and require independent review prior to production. Prefer reusing a suitable established format to inventing one. Snapshot size/performance limit a gate; no database needed for M1 if bounded. SQLCipher/KDBX are alternatives, not rejected forever.

## UI and integration
M1 Rust CLI interactive only: small TCB and cloud-compatible tests. M2 Tauri 2 + React/TypeScript candidate vs GTK4/Qt: portable UI, reusable web skills, Rust integration; additional WebView/IPC attack surface and Linux packaging. GTK good Linux-native, cross-platform/mobile trade-offs; Qt mature, licensing/distribution review required. Tauri capabilities are not proof of safety; local assets, narrow commands, CSP, no remote privileged content. Validate accessibility, packaging and native consent UI before selection.
M2 Firefox/Chromium TypeScript WebExtensions and native host in Rust: documented native messaging, not native authenticator API. Native Unix socket candidate; D-Bus alternative, experimental Credential portal optional only. M3 passkey protocol library evaluation after browser feasibility; no dependency selected.
M4 Rust/Axum + PostgreSQL candidate for shared language and transactional server metadata; Go or other backend/SQLite viable at small scale. No server code or schema yet; choose after sync threat/protocol and deployment requirements. Docker packaging candidate later; not required for local use.

## Tooling and dependency policy
Propose stable Rust edition 2024 if supported by chosen library MSRV, pin exact stable compiler in rust-toolchain.toml and commit Cargo.lock; no floating git dependencies by default, review license/transitive deps and unsafe/FFI. Use minimal crates; candidate secret wrappers zeroize/secrecy, RNG OS CSPRNG, serde only with bounded decoding and explicit schema; crypto library choices P10. No dependency approval by this document. CI GitHub Actions with pinned action SHAs and least permissions, advisory scanning/SBOM and reproducible evidence. Exact versions, license compatibility, workflow protection and release signing remain open. User must decide license before release/adopting conflicting dependencies.

## Source register (consulted 2026-12-13)
https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html
https://go.dev/doc/gc-guide
https://doc.rust-lang.org/cargo/reference/workspaces.html
https://docs.rs/zeroize/latest/zeroize/
https://keepass.info/help/kb/kdbx.html
https://www.sqlite.org/atomiccommit.html
https://www.zetetic.net/sqlcipher/design/
https://man7.org/linux/man-pages/man2/fsync.2.html
https://v2.tauri.app/security/
https://v2.tauri.app/security/capabilities/
https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_manifests
https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging

## Disposition
Recommend Rust + Cargo workspace + foreground CLI + bounded encrypted snapshot storage for M1, subject to P10 review and owner lock. Tauri, TypeScript extension, Unix socket, Rust backend and PostgreSQL later candidates only. No build initialized, no benchmarks or audit performed.
