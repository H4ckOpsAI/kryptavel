# Kryptavel — Development and review workflow
Date: 2026-12-13 | Rev 0.1 | Owner-directed process; detailed conventions proposed.
Owner confirmed planning/research/specification here, coding through Codex cloud or local CLI after initial baseline is completed and locked. Follow milestone/review approach used in Linvest.

## Source of truth and gate
MASTER_BLUEPRINT.md = approved direction and contract index. PROJECT_STATUS.md = current state, approved decisions, exact commit, validation evidence, blockers and next objective. ROADMAP.md = ordering. ADRs record decisions; docs/research is evidence not authority. No coding until owner approves initial Phase 6–10 baseline and first bounded implementation milestone. Freeze via explicit approval and record immutable commit/tag; do not mark drafts locked without approval.

## Per-milestone procedure
1. Prepare milestone spec, acceptance/negative tests, dependencies, allowed files/scope, security invariants, excluded work and evidence expectations; owner approves before implementation.
2. Start from current accepted main SHA; create review/<milestone-slug> branch. Codex reads relevant docs and implements only that milestone. No architecture changes without proposed ADR and owner approval.
3. Use synthetic fixtures only; run documented tests, lint/build and regression checks. Record exact commands, results, environment, known limitations, commit/diff and updated milestone docs. Never fabricate results.
4. Push branch, review independently here using actual GitHub diff and evidence; corrections on same branch, re-run required tests. No auto-merge or force-push.
5. Owner approves; fast-forward only when main has not diverged. If diverged, reconcile and re-review. Push accepted main, preserve review branches/history and verify remote state. Update status and establish next objective.

## Codex portability
Same repository and approved base SHA in cloud or CLI. Cloud suitable for isolated reproducible unit tests; native Linux browser, packaging and hardware/device integration require suitable local lab. Test environment limitations explicit. Do not commit credentials, personal data, local tokens, private keys or real vaults. No deployment or publication without owner approval.
