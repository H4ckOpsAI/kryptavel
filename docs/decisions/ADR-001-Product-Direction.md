# ADR-001 — Credential manager product direction

Date: 2026-12-13
Status: Accepted (product direction only)

## Context
Earlier research emphasized hostile-server synchronization, PQC and cryptographic migration. The owner clarified that Kryptavel is first a credential manager comparable in product category to Bitwarden and Google Password Manager, not an enterprise cryptographic assessment framework.

## Decision
Linux-first, not Linux-only. Passwords and passkeys, browser integration (Firefox and Chromium), local-first operation and optional self-hosted synchronization are central goals. Windows and mobile expansion later. A portable credential core with platform-specific integration is a design objective. Exact MVP and expansion order remain open. Crypto-agility and PQC are internal security capabilities justified by the threat model. Credential import/export and safe internal upgrades remain relevant; enterprise PQC assessment, migration planning and benchmarking dashboards are excluded. LatticeVault is excluded as a prototype or design reference; its historical review remains for traceability.

## Consequences
Rebalance Phase 6 around actual user workflows, interoperability, platform constraints and security evidence. Preserve earlier research as history, not approved architecture. No implementation or stack selection authorized by this decision. No security equivalence to existing products claimed.
