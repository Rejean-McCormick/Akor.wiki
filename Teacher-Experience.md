# Teacher Experience

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** It flags missing mandatory role tasks, roles without a preparation step, a selected course not directly referenced by a step, and the need to review private fragments. It does not infer ability, scores, permissions or assignments. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


Akor supports the teacher as **designer, facilitator, moderator and pedagogical reviewer**, not as a passive viewer of automated scores.

## Before a mission

A teacher should be able to:

1. Select a **reviewed** mission and its WorldRelease.
2. Inspect the learning objectives and the difference between the original scenario and local adaptations.
3. Review roles, partial information, dependencies, required collaboration and expected artifacts.
4. Choose solo, pair, group or teacher-facilitated delivery where the mission supports it.
5. Review accessibility supports, partner absence fallback and classroom safety constraints.
6. Approve and launch under authenticated permissions; no publication by merely opening a preview.

## During a mission

The target console should display the mission state, groups, role assignments, pending contributions, help requests, checkpoints, disconnections and approved intervention options—**without treating participation count as a grade**.

Suggested interventions: facilitate a hand-off, issue approved help, pause a mission, arrange a substitute, revise group participation where authorized, and stop an unsafe interaction. Each intervention requires a trusted actor and traceable record in the owner system.

## After a mission

A teacher reviews: each learner's actual reasoning and work, supports used, key exchanges and collaboration reflections. Operational success should be reported separately from curricular attainment.

## What exists today

Ekole v4 provides a protected teacher workspace and B1–B8 review assets. The `Ekole_Pont_Missions_v4_1` bundle generates a **local teacher review HTML page** from synthetic sources. It does **not** provide the authenticated console above, nor does it launch live sessions in Orgo.

Akor should integrate with the newer Ekole teacher surface without overwriting its unrelated image editor, Kristal/Spek publication workflow, or local content policies.

See [Learning Evidence](Learning-Evidence), [Mission Lifecycle](Mission-Lifecycle) and [Project Status](Project-Status).

## Référence propriétaire — snapshot du 7 décembre 2026

P3 authority request, not approval or dispatch.

### Tandem Éducation P3 — Akor (demande non fiable)

- `akor.tandem-authority-request/1.0` est une **demande**, jamais une autorisation.
- Le producteur `src/akor/tandem_authority_request.py` valide les champs P2 en liste blanche, les UUID, les empreintes, la non-duplication des tâches et le fait que TOUS les indicateurs d'autorité sont `false`.
- La demande contient le SHA-256 des octets bruts de l'intention P2 (pas une signature). Elle ne transporte ni personne, ni rôle scolaire reconnu, ni indice caché.
- Akor n'a pas le droit de créer un actor Orgo, une session, un token d'enseignant ou une WorldRelease.
- Une demande P3 valide ne constitue pas un droit de lancer une mission : son statut est `AWAITING_SERVER_VERIFICATION`.
- Le service destinataire doit vérifier l'identité Orgo lui-même, consulter les données courantes du World et de l'approbation enseignante, et produire la décision dans une transaction idempotente (pas implémenté en P3).
- Aucun HTTP, aucune base, aucun VPS ni aucun enfant n'est impliqué dans cet ajout.

Source du dépôt : `docs/TANDEM_EDUCATION_P3_AUTHORITY_REQUEST.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
