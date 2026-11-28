# Portfolio strategy

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

## Goal

Show hiring managers and clients that Anna works as a **product design engineer**: she frames a problem, explores, decides, designs and ships the real product.

## What every iOS pet project must produce

| Output | Why it matters | Where it lives |
|--------|----------------|----------------|
| **Released app** on the App Store | Proof it ships | App Store; link on the project card |
| **Case study** | The story: problem, exploration, decisions, result | [`../portfolio/`](../portfolio/README.md) |
| **Visuals** | Mockups, short videos of key interactions | Project repo `docs/portfolio/`, exported to the portfolio site |
| **Public code** | Proof of engineering skill | Public GitHub repo (or a public mirror) |

## Capture as you go, not at the end

The studio workflow produces most of the case-study material automatically:

- `direction.md` in each OpenSpec change: references, options explored, the chosen direction and why.
- Specs and the archive of changes: what was built, in which order.
- Screenshots from `asta-studio-ios:ios-preview` at each checkpoint: before and after.
- Decisions (ADRs) with their reasons.

`asta-studio-core:case-study` turns these into a draft.

## Open questions

- Where the portfolio is published (own site, Behance, Read.cv, other): Not yet documented.
- Whether client web projects may be shown (client permission): Not yet documented.
