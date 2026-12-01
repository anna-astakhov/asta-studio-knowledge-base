# Skill backlog

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

| # | Date | Idea | Why (evidence) | Plugin | Status |
|---|------|------|----------------|--------|--------|
| 1 | 2026-11-28 | Move the web kit's generic subagents into `asta-studio-core` and remove the copies from the kit | Copies cannot be updated in client repos | core | done in plugins 0.1.0; kit retired instead of cleaned up (ADR 0002) |
| 2 | 2026-11-28 | Figma MCP for pipeline A | Pipeline A is the most common for web design | web | open |
| 3 | 2026-11-28 | Evals for the most used skills (`spec`, `explore`, `ios-preview`) | Measure whether skills help, not just add steps | core | open |
| 4 | 2026-11-28 | Automatic typeface origin check (Шрифторіз) whenever a font is proposed | Anna checks every typeface by hand; Russian foundries are banned (`design/taste.md`) | core | open: it is a [Chrome extension](https://chromewebstore.google.com/detail/feendpladlpdnnkpckjngpmbankmepda); it weighs author, history and political stance, so there is no simple list to check against. An MCP exists (`https://shryftoriz.online/api/mcp`), but only on a paid Premium plan; Anna declined on 2026-12-01, so the check stays manual |
| 5 | 2026-11-29 | `asta-studio-core:migrate`: a programme for moving an existing repo onto the studio structure (audit, decisions, baseline specs, one migration branch, change per module, merge, record) | `onboard` part D moves only rules and agents; Lehit needs a full rebuild ([investigation](../investigations/2026-11-lehit-studio-migration.md)) | core | done in core 0.4.0 |
| 6 | 2026-11-29 | `ios-preview` uses the project's own screenshot command when `AGENTS.md` names one | Lehit's `tools/screens.sh` opens 79 states with launch arguments; the generic script only shows the first screen | ios | done in ios 0.1.2 |
| 7 | 2026-11-29 | `ios-setup` scaffolds the target repo layout and a CI workflow for a self-hosted runner | Decided for Lehit on 2026-11-29; becomes a default once the pilot merge proves it (ADR 0006, 0007) | ios | planned |
| 8 | 2026-11-29 | Move Lehit's `swift-implementer` agent into `asta-studio-ios` | Generic Swift implementation agent; every iOS app needs it | ios | planned |

Statuses: `open`, `planned`, `done`, `dropped`.
