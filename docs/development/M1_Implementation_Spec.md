# M1 — Local password vault engineering milestone
2026-12-13 | Rev 0.1 | DRAFT — not authorized
Requires owner-approved initial lock; ADR-002/003 and canonical P7/P8/P9/P10 contracts. No coding until approved. Synthetic data only.

## Qualification gate before M1 product code
Proposed Rust 1.100.1 (official release notes dated 2026-11-27), edition 2024, Linux x86_64. Candidate age=0.11.3, exact feature graph, package/tag provenance, API for fixed work factor and max, strict parser/EOF semantics, independent Go age interoperability and upstream vectors, advisory/license scan with pinned tool versions, terminal timed input, local ext4 durability/lock feasibility. Need maintainer approval of license policy for selected dependencies. Record exact distro/kernel/FS, CPU/RAM, toolchain, commands and versions; proposed reference Debian 13 or Ubuntu 24.04 LTS and local Kali separately; actual images/digests not verified. If qualification needs a small non-product spike, authorize separately on disposable review branch; do not bypass initial lock or scaffold product. Unresolved API/pin/benchmark results block unconditional M1 authorization.

## Scope
Four crates core/vault/storage/cli; root Cargo.toml/lock/toolchain, synthetic fixtures, tests, minimal CI, milestone evidence doc. No daemon/IPC, GUI, extensions, passkeys, sync, account, backend, PQC, import/export plaintext, password rotation or hardware support. No new dependencies outside approved list without review. No real secrets, release, merge or deployment. Implement in substeps M1A domain/session/generator; M1B format/codec; M1C secure persistence; M1D CLI/backup and integration. Each substep review, all integrated gates before M1 merge.

## Acceptance matrix (planned, not executed)
| ID | Requirement / invariant | Required evidence |
|---|---|---|
| M1-AT01 | FR01 INV01 | network-disabled fresh create/unlock/add/restart |
| M1-AT02 | FR02/03 INV02/05 | lock/wrong secret, stable IDs, CRUD/duplicate titles, no reveal while locked |
| M1-AT03 | FR04 SR03 | generator bounds, class policy, production RNG review; invalid policy fails |
| M1-AT04 | SR01/02/03/06 INV02/03 | upstream age fixtures + Go interoperability; strict scrypt policy, header/tag/truncation/tail/tamper rejection; fresh encryptions differ; no partial plaintext released |
| M1-AT05 | SR04/16 INV04 | temp write/file sync/rename/dir sync injected faults; old/new complete snapshot; COMMIT_UNCERTAIN handling, no-clobber and unsafe path rejection |
| M1-AT06 | SR05 INV05 | fake-clock idle lock, explicit lock, pending prompts/EOF/Ctrl-C; no default stdout, argv/env/log secrets; disclose residual memory limits |
| M1-AT07 | FR05 SR10/16 INV08 | backup byte equality, validate and restore to new path, wrong secret/corrupt/unsafe destination, preserve source; old snapshot warning |
| M1-AT08 | SR06/18 INV14 | malformed/oversize/depth/unknown/duplicate schema and exact limit tests, fuzz target or bounded property tests; reject unsupported profiles |
| M1-AT09 | SR15/17 FR14 | Cargo dependency boundaries, no network runtime, pinned dependency advisory/license/secret scan, lockfile |
| M1-AT10 | FR12 SR04/05 | typed redacted errors, no success until durable; changed snapshot invalidates session |
| M1-AT11 | SR02/04 | unlock and mutation benchmarks: proposed p95 <=2s unlock and <=5s reauth+commit on recorded reference hardware at 4 MiB; peak RSS <=350 MiB, 20 warm runs after 3 warmups; report machine and samples; no auto weaken if fails; targets subject to qualification |
| M1-AT12 | SR04 | two process exclusive writer, stable sidecar, process termination at boundaries; local ext4 lab, CI fault tests separate |

## Evidence and commands
After authorization and exact tool pins: cargo fmt --all -- --check; cargo clippy --workspace --all-targets --locked -- -D warnings; cargo test --workspace --locked; cargo build --workspace --locked; cargo test --workspace --locked --offline (after dependencies provisioned; offline cargo alone not runtime isolation); pinned cargo audit / cargo deny and secret scanner; separate network-disabled execution and ext4 fault/TTY test. Specify actual test names and run commands in review evidence; all applicable tests pass or stop and report. No fabricated benchmarks. CI cannot prove power-loss durability; distinguish injected failure, kill test and real crash evidence. No production security claim.

## Handoff
Start from approved base SHA, review/m1a-domain (then separate reviewed substeps per owner), no force push or auto merge. Read AGENTS and canonical spec; record exact diff, tests, limitations, dependency licenses and unresolved risks. Owner reviews before integration. This document does not authorize Codex.
