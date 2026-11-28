# Design tokens

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

Tokens are the single source of truth for colour, spacing, radii, type and motion. The model is the same on every platform; the file formats differ. The former web kit's setup (Figma Variables → DTCG files → CSS, in its `docs/tokens.md` and `packages/tokens/`) is the reference for web.

## Three layers

| Layer | Purpose | Example | Who may use it |
|-------|---------|---------|----------------|
| **Primitive** | Raw values | `color.brand.600`, `space.4`, `radius.md` | Only semantic tokens |
| **Semantic** | Meaning | `color.surface.default`, `color.text.muted`, `space.section.md` | Components, screens, pages |
| **Component** (optional) | One component's knobs | `button.bg.primary` | That component only |

Components never reference primitives, raw hex values or raw sizes. A rebrand changes primitives, rarely the semantic mapping, never component code.

## Modes

Light and dark on every platform.

## Per platform

| Platform | Source | Output |
|----------|--------|--------|
| Web | Figma Variables, DTCG 2025.10 JSON (as in the former kit) | CSS custom properties |
| iOS | Not yet documented | Asset catalog colours with light/dark variants, a `Color`/`Font` extension per semantic token |

## Rules

- Contrast is checked on semantic pairs (text on surface). A failing pair is fixed by changing the mapping, never by lowering the bar.
- Generated token files are never edited by hand.

## Open questions

- iOS token source: DTCG JSON shared with web, or Swift code first? Decide in the first iOS pilot (ADR).
