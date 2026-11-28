# AGENTS.md

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

Rules for AI agents reading or editing this knowledge base. Humans: see `README.md`.

## Rules

- This repo holds facts, not code. `README.md` has the layout and conventions.
- It is the source of truth for studio rules, design taste, platform defaults and the project registry. If a doc is wrong, say so and fix it; never silently contradict it.
- Studio terms (moodboard, wireframe and others) mean exactly what [`constitution/glossary.md`](constitution/glossary.md) says. If Anna uses a term in another sense, ask and update the glossary with her.
- Never guess. Write `Not yet documented` and add an open question.
- One fact, one place. Project-specific facts live in the project repo; link to them.
- No secrets, tokens, passwords or client personal data.
- Keep each doc header (owner, last reviewed, status) current when you touch a doc.
- Documentation is in English. Talk to Anna in the language she writes in (Ukrainian or English), never Russian. See [`constitution/working-with-anna.md`](constitution/working-with-anna.md).

## Reading order for a task

Read only what the task needs, in this order:

1. [`constitution/working-with-anna.md`](constitution/working-with-anna.md) and [`constitution/work-lanes.md`](constitution/work-lanes.md)
2. The project card in [`projects/`](projects/README.md)
3. The platform page: [`platforms/web/`](platforms/web/README.md) or [`platforms/ios/`](platforms/ios/README.md)
4. [`design/`](design/README.md) for anything visual
5. The matching runbook in [`runbooks/`](runbooks/README.md)
6. [`decisions/`](decisions/README.md) when a choice seems already made
7. [`learning/concepts.md`](learning/concepts.md) before explaining something to Anna

## Writing to this repo

- Small fact fixes: edit, show Anna a one-line summary, commit to `main` with a Conventional Commit, push.
- New docs, decisions or anything Anna should review: open a pull request and give Anna the link.
- New decision affecting more than one project: add an ADR from [`decisions/_template.md`](decisions/_template.md).
- After a project milestone: update its card in `projects/` and, if something was learned, `learning/concepts.md` or `feedback/`.
