# asta-studio-knowledge-base

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

Studio knowledge base for ASTA Studio: the facts, rules and decisions that apply across all of Anna's work — client websites and iOS apps.

## Purpose

This repo is the "what" of the studio's spec-driven workflow. A separate repo, [`asta-studio-ai-plugins`](https://github.com/anna-astakhov/asta-studio-ai-plugins), holds the "how": skills, agents and the OpenSpec schema. A skill says *how* to do something ("read the release runbook, do TestFlight before App Store, wait for Anna's approval"); this repo says *which* account, which checklist and which decision applies. Skills stay stable while the facts here change.

## What belongs here

- Rules for working with Anna and studio principles (`constitution/`).
- What the studio sells, how a client project runs, the portfolio strategy (`studio/`).
- Design taste, design pipelines, token model, references, patterns (`design/`).
- Platform knowledge for web and iOS: stack, checklists, known pitfalls (`platforms/`).
- Step-by-step procedures that touch accounts or several repos (`runbooks/`).
- A registry of every project with a one-page card (`projects/`).
- Decisions that affect more than one project (`decisions/`).
- Time-boxed questions and their findings (`investigations/`).
- What Anna has learned, so explanations adapt (`learning/`).
- Case studies for the product portfolio (`portfolio/`).
- Ideas to improve skills and tools (`feedback/`).

## What does not belong here

- Code. It lives in the project repos.
- Facts owned by one project: its brief, specs, ADRs, runbook. They live in that project's repo; link to them.
- Secrets, tokens, passwords, client personal data. Never.
- Client deliverables. A client project repo must be complete on its own, because it may be handed over.

## Layout

```
.
├── README.md
├── AGENTS.md                 rules for AI agents (CLAUDE.md points here)
├── constitution/             working with Anna, glossary, principles, conventions, work lanes, token economy
├── studio/                   services, client lifecycle, portfolio strategy
├── design/                   taste, pipelines, tokens, references/, patterns/
├── platforms/
│   ├── web/                  web defaults, launch checklist
│   ├── ios/                  SwiftUI stack, HIG checklist, release checklist
│   └── shared/               accounts and ownership
├── runbooks/                 new web client project, client handoff, new iOS project, TestFlight
├── projects/                 project registry, one card per project
├── decisions/                studio ADRs
├── investigations/           time-boxed questions and findings
├── learning/                 concepts Anna knows, at which level
├── portfolio/                case studies
└── feedback/                 skill backlog, closed web kit backlog
```

## How to use it

**Anna**
- Start with [`constitution/working-with-anna.md`](constitution/working-with-anna.md) and [`constitution/work-lanes.md`](constitution/work-lanes.md).
- Something here is wrong or missing? Tell Claude "онови базу знань": the `asta-studio-core:kb` skill edits it and commits.
- To save everything and get the latest skills, say "синхронізуй все" (`asta-studio-core:sync`). You do not need to run git yourself.

**Agents**
- Follow [`AGENTS.md`](AGENTS.md). Read only the pages the task needs.

## Conventions

- Markdown only, English only. Concise, no filler.
- Every doc starts with `Owner: Anna Astakhova | Last reviewed: <YYYY-MM-DD> | Status: draft | reviewed | deprecated`.
- Unknown facts: write `Not yet documented` and add an open question. Never guess.
- One fact, one place. Link rather than duplicate. Use relative links.
- File and folder names: lowercase kebab-case. Templates start with `_`.
- Diagrams use Mermaid.
- Commits: Conventional Commits with lowercase subjects (`docs: add hig checklist`).
