# Roadmap

The roadmap favors a **single vertical mission** before broad platform integration. These are proposed milestones, not releases already shipped.

## Phase 0 — Establish Akor's boundaries

- Create the `akor` repository with this wiki and a versioned integration contract register.
- Pin tested versions/hashes of all six source repositories.
- Decide deployment shape (server-side adapter, sidecar or service), threat model and rollback.
- Re-run dry-run validation from the existing prequalification bridge.

**Exit:** owner matrix approved; read-only review reproducible; no writes to production.

## Phase 1 — Reviewed solo mission

- Resolve the `qc-pri-ma-006` vs `qc-pri-ma-008` mapping with pedagogical review; preserve the original source.
- Produce a versioned, approved bakery variant and WorldRelease in a test world.
- Qualify Orgo workflow for a **solo** journey and its authorized actions.
- Implement Akor server-side session mapping, learner-safe projection and teacher start/pause/close.
- Connect an Ekole learner screen and store the appropriate learning artifact separately.
- Exercise revisions, replay, outages and teacher interruption using synthetic identities.

**Exit:** a fictional child account can finish a persistent solo mission through real Orgo state, with full technical evidence and no privacy leaks.

## Phase 2 — Genuine interaction between children

- Add pair/group membership and role-specific access decisions.
- Implement Orgo-enforced fragment release and join checkpoints.
- Support classroom communication/hand-offs with age-appropriate moderation or teacher facilitation.
- Handle absent partners, slow participants, reconnects, reassignment, duplicates and concurrent updates.
- Provide meaningful roles for every child and avoid contribution/popularity rankings.

**Exit:** two or more fictional learner sessions must **need one another's contributions** to advance, without exposing private material or deadlocking.

## Phase 3 — Teacher learning evidence and curriculum review

- Link individual work and supports used to Ekole objectives and teacher review.
- Make operational success and academic achievement visibly distinct.
- Add traceable provenance, audit and revocation, along with data retention controls.
- Extend mission designs only after review of each subject and difficulty level.

**Exit:** an authorized teacher can explain *who demonstrated what, with what help*, without overclaiming official curricular coverage.

## Phase 4 — School pilot readiness

- Security, privacy, incident response, consent, accessibility and retention review.
- Usability sessions with educators and suitable child safeguards.
- Backup/restore, operational monitoring, rollbacks and degradation testing.
- Controlled deployment plan and teacher training.

**Exit:** institutional sign-off and full risk acceptance—not merely a passing simulator.

## Out of scope for initial Akor

A new public social platform, unmoderated chat, automated grading or diagnosis, duplicating Orgo's workflow engine, replacing Ekole, or automatically publishing Kontexte drafts.

## Référence propriétaire — snapshot du 7 décembre 2026

Repository-reported status; future work remains conditional.

### Implementation status

**Implemented in this repository:** read-only preflight of a **synthetic** Kontexte mission against the exact sister-repository source contracts; kompose planning and role-safe previews; Orgo's `validate` and `plan` commands; Orgo_Worlds' architecture check; static teacher review; automated unit and optional integration tests.

**Additional source implementation (Tandem Education, synthetic only):** P2 review-intent generation (`src/akor/tandem_intent.py`; `tests/test_tandem_intent.py`) and P3 untrusted authority-request envelope (`src/akor/tandem_authority_request.py`; `tests/test_tandem_authority_request.py`) are present. P3 returns `AWAITING_SERVER_VERIFICATION` with authorization flags `false`. See P2 (`TANDEM_EDUCATION_P2_REVIEW_ONLY.md`) and P3 (`TANDEM_EDUCATION_P3_AUTHORITY_REQUEST.md`). Their existence is not proof of an admitted workflow or completed cross-repository qualification.

**Not implemented:** live Orgo Case/Task/Signal creation, teacher approval workflow, validated bakery WorldRelease, student identity, role-based fragment release, authenticated collaborative learner interface, classroom synchronization, assessed learning evidence, or integration into Ekole's live student/teacher UI.

**Safety boundaries:** The Akor preflight never calls `inject --apply`, never creates real learner sessions, never enables publishing, and never assigns grades. The preview is **not authorization**. Orgo remains the only canonical operational state manager. No output may be written inside a source repository.

**Historical source baseline for the initial preflight:** the six sister repositories supplied on 2026-10-17: `ekole`, `ekole-quebec`, `Kontexte`, `kompose`, `Orgo`, and `Orgo_Worlds`. Akor does not vendor their source trees.

See Roadmap (`wiki/Roadmap.md`) and Integration Contracts (`wiki/Integration-Contracts.md`).

Source du dépôt : `docs/STATUS.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
