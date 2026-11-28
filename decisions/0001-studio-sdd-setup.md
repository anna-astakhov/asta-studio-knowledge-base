# 0001: Studio knowledge base + plugin marketplace + OpenSpec

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: accepted

Date: 2026-11-28

## Context

Anna designs and builds client websites and her own iOS apps with Claude. Problems before this decision:

- Context had to be re-explained in every new chat.
- UI work went through many unrecorded iterations; liked and rejected ideas were lost between sessions.
- Setup and release steps were rediscovered each time.
- Studio rules ("reply in Ukrainian, never Russian", "plan first") and agents lived inside the web kit, copied into every client repo, with no way to update existing copies and no reach into iOS projects.
- Anna works on a Claude Pro plan, so wasted tokens matter.

## Options considered

1. **Keep everything inside each project repo** (the web kit's current approach): simple, but rules and agents drift between copies and do not reach other platforms.
2. **One folder of personal skills plus docs**: quick, but facts inside skills go stale unnoticed, nothing is versioned, and only one machine has it.
3. **Two repos, two kinds of knowledge**: a knowledge base (facts: the "what") and a plugin marketplace (procedures: the "how"), plus OpenSpec for specs inside project repos.
4. **GitHub Spec Kit instead of OpenSpec**: thorough, but heavier phase gates and a Python toolchain; more ceremony than a one-person studio needs.

## Decision

Option 3, with OpenSpec.

- `asta-studio-knowledge-base`: studio facts, Markdown in git, readable by people and any AI tool.
- `asta-studio-ai-plugins`: Claude Code plugins `asta-studio-core`, `asta-studio-web`, `asta-studio-ios`, versioned and auto-updated from the marketplace.
- OpenSpec with a studio schema `asta-studio` (proposal → direction → specs → design → tasks) in iOS apps and in the web kit itself.
- Web client copies keep the kit's own spec mechanism: brief, setup and approvals in the review module. OpenSpec is not added there.
- Ideas borrowed from Spec Kit: a constitution, up to five clarifying questions before planning, checklists, a go / clarify / stop decision for fuzzy ideas.

## Consequences

- Good: one fix in a KB page updates every skill and session; plugins have versions; iOS gets the same rules as web; `direction.md` and change history become case-study material.
- Bad: more moving parts. Plugin versions must be bumped for updates to arrive; the KB must be kept current (`asta-studio-core:kb` audits it). If nobody maintains the KB, skills point at stale facts again.
- Follow-ups: move the kit's generic subagents and its "Working with Anna" rules to the plugins and this KB during onboarding; review the kit's engineering foundation ([investigation](../investigations/2026-11-web-kit-engineering-review.md)).
