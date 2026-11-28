# Figma conventions

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: reviewed

How components and libraries are structured in Anna's Figma files. The step-by-step build and the verified Plugin API recipes are in the `asta-studio-core:figma-components` skill.

## A finished component

A component is finished when a designer can configure it **entirely from the instance's properties panel**: no entering the instance, no detaching, no digging through layers. The panel is the component's API, so the API is written down (and agreed) before any layers are built.

```
Button
  Variants:  Type = Primary | Secondary | Ghost
             Size = Small | Medium | Large
  Boolean:   Show icon (default true)
  Swap:      Icon -> default arrow-right, preferred: plus, check
  Text:      Label (default "Button")
```

## Which mechanism for which need

| Need | Mechanism |
|------|-----------|
| Mutually exclusive visual styles (type, size, emphasis, state) | Variant |
| An element is present or absent | Boolean |
| Editable copy (label, title, helper text) | Text |
| A known child swapped for another (icon, avatar, badge) | Instance swap |
| Arbitrary, variable-count content dropped in by the consumer | Slot |
| A nested component's own properties shown on the parent | Exposed instance |

- Never encode **content** as variants (`Icon=Arrow / Icon=Plus` is one instance swap).
- Never encode **presence** as variants (`WithIcon=True/False` is a boolean).
- Keep a variant set under ~40 members; more means an axis is content, not style.
- Swap = one known child from a known set. Slot = arbitrary, variable-count content.
- Colour, radius, spacing and type are bound to variables or styles **before** adding properties and variants. Tokens follow [`tokens.md`](tokens.md); geometry follows [`rules.md`](rules.md).
- Auto layout everywhere; buttons and rows hug both axes so longer text resizes instead of clipping.

## Naming

- Every layer a property touches is named after the property (`Label`, `Icon`). No `Frame 427`.
- Property names are human and Title Case: `Show icon`, `Trailing icon`, `Label`. Never `Property 1`.
- Booleans describe the visible state: `Show icon`, never `Icon hidden`.
- Variant axis names and values are identical across a set and its siblings: `Size` everywhere, resting value `Default` everywhere.
- Component names group with `/`: `Button/Primary`, `Icon/24/arrow-right`.
- Panel order: variants, then text, then toggles, then swaps.

## Icon sets

- One frame size across the set (e.g. 24 × 24), content centred, no stray padding.
- One flattened vector per icon, fill bound to a colour variable so the parent's colour reaches it.
- The same inner layer name (`icon`) in every icon, so overrides survive a swap.
- One icon pack per project ([`rules.md`](rules.md#7-icons)).

Source: Anna's personal skill "Figma component architecture" (claude.ai), split during onboarding on 2026-11-28.
