# Agent instructions — Kryptavel

Read PROJECT_STATUS.md, MASTER_BLUEPRINT.md, ROADMAP.md, docs/decisions/ADR-001-Product-Direction.md and docs/development/DEVELOPMENT_WORKFLOW.md before making changes.

Current state: PRE-IMPLEMENTATION. Do not create application source, independently choose a stack, initialize dependencies or implement crypto until the owner explicitly approves the initial baseline and first milestone. Planning/review may propose stack and architecture choices for owner approval in Phase 9–10. Do not treat proposed requirements as approved. Research drafts are not specifications.

Once authorized: use the approved base SHA and milestone-specific review branch. Respect scope, contracts and security invariants. Propose deviations as ADRs for approval. No custom crypto, real credentials, secret material, production deployment, force-push or unapproved merge. Use synthetic fixtures, record exact validation commands/results, limitations, commit and remaining risks. Return for independent review. Only the owner can approve lock or merge. Never fabricate tests.

Kryptavel is a Linux-first credential manager, not a PQC assessment platform. Windows and mobile are later targets; LatticeVault excluded.

Draft design inputs: docs/requirements/P7_01_Requirements.md and docs/security/P8_01_Threat_Model_and_Invariants.md. Do not treat these as locked. Security prerequisites for synchronization must pass before its release.

Use P7_01_Requirements.md as canonical candidate IDs; alternate P7_Functional_and_Security_Requirements.md is historical. P9_01_System_Architecture.md, P9_02_Technology_Evaluation.md and ADR-002 are proposals only. No scaffold, manifest or dependency installation until owner-approved lock/M1 authorization.

Phase 10 candidate inputs: P10_01_Cryptographic_Contract.md, P10_02_Data_and_Persistence_Contract.md, ADR-003 and docs/development/M1_Implementation_Spec.md. These are drafts. No fallback to custom vault crypto, no unsupported dependency/API assumptions, no product scaffold or qualification code without separate explicit authorization. Record all test evidence honestly. M1 requires exact approved baseline and scope.

## Narrow qualification exception (M0)
The maintainer's approval of the bounded qualification step permits only the experiment described in docs/development/M0_Qualification_Spec.md, on review/m0-qualification, with synthetic fixtures and changes restricted to the paths listed there. No root application scaffold or M1 code; no merge or baseline lock. Report blockers, actual commands/results and exact dependency evidence. This exception does not authorize other implementation.
