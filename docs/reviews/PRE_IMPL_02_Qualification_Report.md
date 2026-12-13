# PRE-IMPL-02 — Baseline qualification report
Date: 2026-12-13 | Rev 0.1 | PARTIAL QUALIFICATION; not a baseline lock.

## Authorization and scope
Maintainer responded "Ok do it" to the proposed consolidated review and bounded technical experiment. Interpreted narrowly as approval to perform qualification and prepare the next gate, not as acceptance of ADR-002/003, final license, M1 product coding, merge or production release. No product code created. Experiments used synthetic data and a disposable Python probe outside the GitHub application tree.

## Inputs reviewed
Current PROJECT_STATUS, AGENTS, P10.1, P10.2, ADR-003 and M1 specification reopened from main. Earlier P6–P9 remain draft inputs; selected evidence was previously checked. Not an exhaustive full-text literature review, independent audit or source review of every dependency.

## Environment and blockers
Debian 13.3, Linux 6.18.64 x86_64, glibc 2.41, Python 3.13.5, OpenSSL 3.5.5, 5 reported CPUs, /mnt/data overlay filesystem. rustc/cargo/age/rage absent; Go 1.23.2 present but not used for age qualification. DNS requests to static.rust-lang.org and index.crates.io failed; no downloads installed. Exact Rust age release cannot be compiled here, no ext4/power-loss test. Commands: uname -a; cat /etc/os-release; command -v rustc cargo age rage go; findmnt -T /mnt/data -o FSTYPE,SOURCE -n; go version; bounded curl requests to the two download hosts.

## Observed results (not M1 acceptance tests)
OpenSSL-backed hashlib.scrypt: synthetic passphrase, salt prefix age-encryption.org/v1/scrypt plus 16 fixture bytes, N=131072, r=8, p=1, dklen=32, maxmem=256 MiB. A separate preliminary cold call took 2.650184 s. Repeat script: one warmup excluded; five measured calls in seconds: 1.612749048, 1.194254103, 0.930105792, 0.979621792, 1.500361101. Median 1.194254103, max 1.612749048, process peak RSS 226928 KiB (~221.61 MiB). This is a KDF-only proxy, not age or Rust unlock, save, p95, or 4 MiB end-to-end benchmark. No change to work factor justified; high variance and extra library/calibration cost must be measured.
Python OS probes with temporary synthetic opaque bytes on overlay:
- PASS normal same-directory replace + file/directory fsync and readback.
- PASS exclusive create refuses existing name.
- PASS O_NOFOLLOW refuses final symlink (errno 40).
- PASS independent second process cannot acquire held flock on stable sidecar.
- PASS PTY select timeout ~0.2 s and readiness after synthetic input.
These do not test actual Rust adapter, parent-component symlink race, hardlinks, non-clobber rename, cancellation/echo restoration, power loss or real ext4 behavior. Full M1 acceptance tests executed: 0.

## Source review
C2SP age v1.1.0 indexed spec confirms scrypt stanza grammar, parameters, canonical salt and wrapped key; direct pinned page inaccessible this pass. docs.rs latest indexed API results mix 0.12.1 and 0.13.0; direct 0.11.3 source/API pages inaccessible. Version listing records age 0.11.3; latest release page indicates 0.13.0. Do not infer exact methods or compile compatibility from latest docs. Upstream RustSec RUSTSEC-2024-0433 explicitly lists >=0.11.1 patched for plugin path vulnerability; this is not blanket clearance. Disable optional plugin/SSH/armor/external identity paths and confirm resolved features. Sources: https://c2sp.org/age@v1.1.0 ; https://docs.rs/crate/age/latest ; https://docs.rs/age/latest/age/scrypt/struct.Recipient.html ; https://docs.rs/age/latest/age/scrypt/struct.Identity.html ; https://rustsec.org/advisories/RUSTSEC-2024-0433.html .

## Review findings and release gate
Q01 exact version/toolchain/source/checksums/features/MSRV and advisory/license graph: BLOCKED. Review candidate 0.11.3 and maintained newer release; propose one exact pin, no automatic fallback.
Q02 strict header policy and EOF/trailing bytes/oversized payload enforcement: UNTESTED. Validate same immutable bytes, full read including final authentication and EOF, not only a successful first chunk. Standard age interop test is necessary but not sufficient for restricted profile.
Q03 explicit cost and calibration behavior: PARTIAL proxy only. Confirm recipient/identity constructors and setter timing do not perform unexpected expensive auto-calibration; full 20-run 4 MiB benchmark required.
Q04 filesystem durability and path/locking: PARTIAL overlay smoke probes; local ext4, safe path walk/no-clobber and failure/kill tests required.
Q05 terminal inactivity/echo/cancellation: PARTIAL PTY primitive probe; actual Rust timed input and fake-clock/PTY tests needed.
Q06 requirements semantics: clarify offline/no network runtime vs build provisioning; restore new path only; age profile engineering-only. Re-entering passphrase and whole snapshot per edit creates potential rework and latency; no production architecture promise. Any alternative key hierarchy requires separate reviewed ADR.
Q07 license: AGPL-3.0 candidate only; compatibility of actual dependency tree, source redistribution and copyright attribution need decision before product implementation/distribution. Public repo and branch policy not independently verified; no secrets.
Q08 baseline lock: NOT PASSED. Required qualification results + owner approval of explicit exact commit and first authorized slice remain outstanding. No M1 acceptance gates passed. M0 qualification spec is next; keep product development blocked.
