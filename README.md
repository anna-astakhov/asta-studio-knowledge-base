# asta-studio-knowledge-base

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: draft

The single source of truth for ASTA Studio: the rules, design standards, platform defaults, procedures and decisions behind every client website and iOS app the studio ships.

## Purpose

ASTA Studio works spec-driven with Claude Code. The work is split across two repositories:

| Repository | Holds | Changes |
|------------|-------|---------|
| `asta-studio-knowledge-base` (this one) | **What**: facts, standards, decisions | Often, as the studio learns |
| [`asta-studio-ai-plugins`](https://github.com/anna-astakhov/asta-studio-ai-plugins) | **How**: skills, agents, OpenSpec schema | Rarely, through versioned releases |

A skill says *how* to do something ("read the release runbook, ship to TestFlight before the App Store, wait for Anna's approval"); this repository says *which* account, checklist and decision apply. Skills never copy facts: they read the relevant page at run time, so a fact corrected here takes effect in the next session without a plugin release. The `asta-studio-core` plugin refreshes the local clone from GitHub at the start of every session.

## What belongs here

- Studio rules and working agreements: principles, conventions, work lanes, glossary (`constitution/`).
- Studio model: services, client lifecycle, portfolio strategy (`studio/`).
- Design standards: taste, hard rules, tokens, pipelines, Figma conventions, references, patterns (`design/`).
- Platform knowledge for web and iOS: default stack, checklists, known pitfalls, account ownership (`platforms/`).
- Procedures that span accounts or repositories (`runbooks/`).
- The project registry: one card per project with status, links and milestones (`projects/`).
- Decisions that affect more than one project (`decisions/`).
- Time-boxed questions and their findings (`investigations/`).
- Concepts Anna knows and at which level, so explanations adapt (`learning/`).
- Portfolio case studies (`portfolio/`) and ideas to improve skills and tooling (`feedback/`).

## What does not belong here

| Content | Where it goes instead |
|---------|-----------------------|
| Code | The project repository |
| Facts owned by one project: brief, specs, ADRs, runbook | The project repository; the project card links to them |
| Procedures for agents | Skills in `asta-studio-ai-plugins` |
| Client deliverables | The client repository, which must be complete on its own for handover |
| Secrets, tokens, credentials, prices, client personal data | Nowhere in git |

## Layout

```
.
├── AGENTS.md            rules for AI agents (CLAUDE.md points here)
├── constitution/        principles, conventions, work lanes, glossary, working agreements, token economy
├── studio/              services, client lifecycle, portfolio strategy
├── design/              taste, rules, tokens, pipelines, Figma conventions, references/, patterns/
├── platforms/
│   ├── web/             web defaults, SEO and GEO, launch checklist
│   ├── ios/             SwiftUI stack, HIG checklist, release checklist
│   └── shared/          accounts and ownership
├── runbooks/            new web client, client handoff, new iOS project, TestFlight release
├── projects/            project registry and one card per project
├── decisions/           studio ADRs (MADR)
├── investigations/      time-boxed questions and findings
├── learning/            concepts and their current level
├── portfolio/           case studies
└── feedback/            skill and tooling backlog
```

Each folder has a `README.md` index. Templates start with `_`.

## How to use it

### Designer (Anna)

- Work through Claude Code; it reads and maintains this repository for you.
- To correct or add a fact, say "онови базу знань" (`asta-studio-core:kb`).
- To save all work and pull the latest skills and knowledge, say "синхронізуй все" (`asta-studio-core:sync`).
- To review what the studio has agreed, start with [`constitution/working-with-anna.md`](constitution/working-with-anna.md), [`constitution/work-lanes.md`](constitution/work-lanes.md) and [`decisions/`](decisions/README.md).
- Pull requests opened by Claude are for your review; merge or comment on GitHub.

### Agents

- Follow [`AGENTS.md`](AGENTS.md): reading order, writing rules, what never to write.
- Read only the pages a task needs; quote facts with their path.
- When a fact is missing, write `Not yet documented` with an open question. Never guess.
- When a page is wrong or stale, fix it in place, or report it when the fix needs a decision.

## Ownership and change rules

- Owner and sole maintainer: **Anna Astakhova**. The repository is private to her GitHub account.
- Agents commit on Anna's behalf under her git identity.

| Change | Route |
|--------|-------|
| Fact fix, stale value, typo, index update | Commit to `main`, push, summarise in one line |
| New page, new project card, constitution change | Pull request; Anna reviews |
| Decision affecting more than one project | New ADR from [`decisions/_template.md`](decisions/_template.md) via pull request |
| Accepted ADR | Never edited; superseded by a new ADR |

- Pull requests use [`.github/pull_request_template.md`](.github/pull_request_template.md) and are merged by Anna or on her instruction.
- `main` is never force-pushed.

## Conventions

- Markdown, English. Concise, no filler; paths in backticks; exact menu paths for UI steps.
- Every page starts with `Owner: Anna Astakhova | Last reviewed: <YYYY-MM-DD> | Status: draft | reviewed | deprecated`. Update `Last reviewed` on every edit.
- Unknown facts are written as `Not yet documented` with an open question. Never guess.
- One fact, one place. Link instead of duplicating; use relative links.
- File and folder names in lowercase kebab-case; templates start with `_`.
- Diagrams in Mermaid.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) with lowercase subjects: `docs(design): add heading fonts`.
- Full conventions: [`constitution/conventions.md`](constitution/conventions.md).
