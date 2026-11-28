# Learning

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

Anna wants to understand the reasons behind each step. This folder tells Claude what she already knows, so explanations are neither repeated nor skipped.

- [`concepts.md`](concepts.md): one row per concept with Anna's level.

## Levels

| Level | Meaning | How Claude explains |
|-------|---------|---------------------|
| `new` | Heard of it or not at all | Short explanation with an example from the current task |
| `familiar` | Understands it, not yet confident doing it | One-line reminder when it matters |
| `confident` | Uses it without help | No explanation |

## How it is updated

- After a deep explanation (`asta-studio-core:explain`), Claude offers to add or update the row.
- Anna can say "I know this now" and Claude moves the concept up a level.
- Concepts not listed count as `new`.
