# Source review — 23 December 2026

**Akor — 0.1.0 (local review tool)**

The December source includes a teacher-only review of compiled educational plans; runtime admission remains outside Akor.

## Scope

Documentary reconciliation of the 23 December 2026 SmartDump. Historical results retain their dates; source presence does not imply a test run, admission or activation.

## Source observations

- The function review_education_plan accepts koa.education-plan/1 and returns akor.education-review/1, with review_only=true and runtime_authority=false.
- It flags missing mandatory role tasks, roles without a preparation step, a selected course not directly referenced by a step, and the need to review private fragments. It does not infer ability, scores, permissions or assignments.
- The local preflight remains an auditable, non-mutating bridge. Its teacher review HTML has a separate local Wormhole navigation link; that link is not an authorization or operational handoff.
- Tandem P2/P3 historical evidence remains applicable only to the corresponding synthetic snapshots; the new review is not classroom qualification.

## Owner repository sources

| Repository-relative file | SHA-256 of captured source |
|---|---|
| `pyproject.toml` | `9e884c85c75c06cff29c3b248f5409a33311393e4b6c671cd0e30cae03569dc8` |
| `src/akor/education_review.py` | `e7e0f052611993456cf629315731b8d179f5eeefd9a1058a99beda546c35ff71` |
| `src/akor/preflight.py` | `54c3f7463f255ad5910bc86f87a995c4fd0206cfa8bd49f005d3617c2e54ca41` |
| `README.md` | `6c4c6dc063ecc42f1d35aed60ac8302f73f36bf48717a60c0589d2ff89af400c` |

## Wiki navigation

- [Home](Home)
- [Project Status](Project-Status)
- [Teacher Experience](Teacher-Experience)
- [Integration Contracts](Integration-Contracts)

## Limits of this update

This page reflects supplied snapshots, not live GitHub. The 32 wiki pages excluded from the SmartDump by its security policy are not reconstructed. No product test, build, database access, publication, contract change or index mutation was performed for this page.
