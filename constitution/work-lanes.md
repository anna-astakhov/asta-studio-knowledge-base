# Work lanes

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

Pick the lightest lane that fits. When in doubt, ask one question instead of starting a heavy process. The `asta-studio-core:start` skill applies this table.

| Lane | Use when | What gets written | Skill |
|------|----------|-------------------|-------|
| **Quick fix** | A typo, a colour, a bug with an obvious cause; under ~30 minutes; no new behaviour | A commit message | none, or `asta-studio-core:save` |
| **Explore** | No clear picture yet; "let's try a few versions"; references to sort through | `direction.md` notes (moved into a change later) | `asta-studio-core:explore` |
| **Change** | New behaviour, a new screen or flow, a refactor worth reviewing, in an iOS app or a client site | An OpenSpec change: proposal, direction, specs, design, tasks | `asta-studio-core:spec` → `build` → `finish` |
| **Client stage** | A web client project moving through brief → moodboard → wireframe → design → build → release | Client approval on a preview link, recorded in the client repo | `asta-studio-web:*` skills |
| **Investigation** | A question must be answered before deciding (which backend, which hosting) | `investigations/<date>-<name>.md` in this KB | `asta-studio-core:explore` + KB |

## Signals that a lane is too heavy

- The spec is longer than the code it describes.
- Nobody will read the artifact again.
- The same answer would come out without the process.

Drop to the lighter lane and say so.

## Signals that a lane is too light

- The second "small fix" in the same area in one day.
- A client-visible change after approval: that is a new revision, not a quick fix.
- A decision that another project will copy: record it as an ADR.
