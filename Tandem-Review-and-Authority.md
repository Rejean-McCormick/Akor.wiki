# Tandem Review and Authority

Akor 0.1.0 is a read-only review and design boundary. The three local phases have different outputs and none admits runtime.

| Phase | Input / validation | Output |
|---|---|---|
| P1 | Closed Kontexte preview; invoke the actual Kompose and Ékole validators, verify expected scope and source mission/step fidelity | `akor.tandem-handoff-check/1.0`, `synthetic_preview_checked` |
| P2 | P1 proof, re-read preview and compare SHA-256; unique task references | `akor.tandem-execution-intent/1.0` with task and role references only |
| P3 | Strict UTF-8 JSON ≤262144 bytes, duplicate keys refused; exact P2 fields, canonical versioned UUIDs, lowercase reference syntax, lowercase SHA-256 and 1–50 unique tasks | `akor.tandem-authority-request/1.0`, `AWAITING_SERVER_VERIFICATION`, raw intent SHA-256 and task count |

The P2/P3 outputs explicitly retain six false flags: `runtime_admitted`, `teacher_authorized`, `permissions_verified`, `world_release_verified`, `dispatch_allowed`, `may_publish_to_child`. A SHA-256 binds bytes, not an authenticated actor, signature or decision. P1 display references can be broader than P3 lowercase slug references; validate at the receiving boundary rather than treating successful rendering as eligibility.

## Offline checks and limits

The P2.2 Windows chain checker takes explicit `--akor`, `--worlds`, `--orgo` paths; its pinned sibling manifests and identical P2 fixture must be present. The supplied 30 snapshots do not include Orgo_Worlds. The actual three-repo checker therefore remains unqualified here; do not replace it with a fabricated PASS.

On 2026-12-08 a separate offline harness using the actual owner modules validated seven of 17 Kontexte designs through Akor P1, P2 and P3 (63 steps). The same intents were accepted by Orgo's P2 review planner using an explicitly simulated Worlds scope report, with all six flags false and no workflow publication, database or network call reported. Ten older designs failed at Kontexte's explicit safety gate. The 11 negative checks across P1/P3/P2 Orgo refused wrong state, forbidden fields, wrong scope/role/order, forged flags, duplicate tasks and stale digest.

The main Akor test directory passed 35 tests and four subtests; seven skipped. The unscoped collection hit duplicate names in installer payload tests. The scoped result is not a qualification of those installers. Orgo must independently authenticate, validate current World/release, check teacher approval and participant grants, and own any future transaction. Akor cannot create these authorities.

**Sources:** `src/akor/tandem_gate.py`, `src/akor/tandem_intent.py`, `src/akor/tandem_authority_request.py`, `tools/tandem_education_p21/cross_repo_check.py`, `README_AKOR_TANDEM_P22_CHAIN_WINDOWS.md`; owner modules in Kontexte, Kompose, Ékole and Orgo. See [Integration Contracts](Integration-Contracts) and [Testing and Acceptance](Testing-and-Acceptance).
