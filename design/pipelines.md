# Design pipelines

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

Two ways a design reaches code. Both produce the same output, so everything after them is shared. Source: the web kit's ADR-0013 (status: proposed; the pipelines are not automated yet).

## A — Figma round-trip

The approved structure goes to Figma, Anna designs there, the design comes back into code. Anna has a paid Figma plan (team libraries, several variable modes).

## B — References

Anna sets colours, typography and the general style, then sends screenshots of blocks or links; Claude recreates the layouts with the project's content, colours and type. Never copy another brand's assets or text.

## Shared output contract

1. **Brand = tokens.** Project tokens replace the defaults; components use semantic tokens only. See [`tokens.md`](tokens.md).
2. **A decision per section or screen:** reuse a library component as is, add a variant, or build a custom one.
3. **Promotion:** after a project, generic variants move back into the kit or the shared library, so the next project starts with more. Track candidates in [`../feedback/kit-backlog.md`](../feedback/kit-backlog.md).

## Rules Anna set

- Web: Anna designs **desktop only**; Claude adapts tablet and mobile and always shows mobile screenshots.
- If text changed in Figma, Claude **asks** whether it was intentional before it reaches the content.
- Visual check: screenshots at fixed sizes next to the Figma frame or reference.

## iOS

Same contract. Design happens mostly in code with Claude (many quick iterations), Figma for quick experiments. Explorations and decisions are recorded in each change's `direction.md`.

## Open questions

- Should the brand generator (tokens from 1–3 colours and fonts) be shared between web and iOS? Not yet documented.
