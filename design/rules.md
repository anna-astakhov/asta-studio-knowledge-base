# Design rules

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: reviewed

Anna's hard rules for everything visual: Figma mockups and any UI built in code (web or iOS). Taste and per-project choices are in [`taste.md`](taste.md); these rules apply to every project.

Each rule says what to do when a check finds a problem: **auto-fix** (Claude fixes it and lists the fix) or **report** (Claude proposes a fix and Anna decides). When building, follow every rule from the start.

## 1. Numbers

- Every px/pt value is an integer.
- Non-integer → **auto-fix**: round to the nearest **even** number.
- Integer but odd → **report** only.
- Applies to all px/pt values; not to opacity, letter spacing or line height in %.
- Exception: derived nested radii (rule 2) may be odd.

## 2. Nested container radii

- **Share the centre**: the inner corner's arc has the same centre as the outer corner's arc.
- **Count the border**: the distance `d` between the edges is padding + the outer container's border width (padding 15 + border 1 → d = 16).
- Inner R depends on `d`:

  | Distance `d` | Inner R |
  |---|---|
  | d ≤ Outer R / 2 | Outer R − d (concentric) |
  | Outer R / 2 < d ≤ Outer R | Outer R / 2 (floor: never sharper than half the outer radius) |
  | Outer R < d < 2 × Outer R | Grows linearly from Outer R / 2 to the inner element's own radius |
  | d ≥ 2 × Outer R | The inner element's own radius: it no longer reads as nested |

  The rule is proportional: the thresholds are fractions of the outer radius, so it works for any R. Illustration only, outer R 12 and button's own R 12: d 4 → 8; d 8 → 6; d 18 → 9; d 24 or more → 12.
- Deep nesting: the first nested level subtracts the full padding, every deeper level subtracts padding / 2. Example: radius 24, padding 8 → 16 → 12 → 8. Inner layers never end with sharp 0 corners.
- Only the outermost radius must be even. Minimum radius: 2.
- Mismatch → **auto-fix**.

## 3. Spacing

- **Internal ≤ external**: spacing inside a block never exceeds the spacing to its neighbours. → **auto-fix**.
- **Minimum spacing 6** everywhere, including gaps of 0. → **auto-fix**.
- **Scale**: 8-point with 4-point half-steps (4, 8, 12, 16, 24, 32, 40, 48…); 6 allowed as the minimum. Off-scale → **report** with the nearest value.
- **Screen margins**: iOS 16 on iPhone-width screens, 20 on wider ones. Web: one consistent page margin per breakpoint.

## 4. Align to the content, not the container

The text column is the main alignment line. Containers with a visible background (cards, filled sections, buttons, chips) align by their **content**; the background hangs outside the line by its own padding.

- A card's text sits on the same line as the screen's titles; the card background starts further out.
- A button's label/icon aligns to the text line. A button inside a card aligns to the card's content edge.
- Figma: card frame x = text-column x − card padding.
- Code: `margin-inline: calc(var(--card-pad) * -1); padding-inline: var(--card-pad);`.
- Mismatch → **auto-fix** in code Claude builds; **report** in Anna's Figma files with the exact x offset.

## 5. Typography

- **No all caps** (no typed capitals, no `text-transform: uppercase`, no Figma Text case: Upper). Case styling → **auto-fix**; typed capitals → **report**.
- **No small labels above headings** (eyebrow, kicker, overline), including outlined pill labels. → **report**.
- **No middle-dot separators** (`Design · Branding · 2026`). Use separate elements, line breaks or spacing. → **report**.
- Minimum text size 11; mobile body text 17. Support text scaling (relative units, Dynamic Type).

## 6. Identical elements are identical

Elements of one kind (cards in a list, primary buttons, list rows, icons of one role, section headers) share size, padding, radius, gap, type, colours, stroke, shadow and icon size.

- Figma: components and instances; drifted detached copies are a violation.
- Code: one shared component/class/token per element type, no one-off overrides.
- Deviations → **report**, grouped by element type, with the majority value as the fix.

## 7. Icons

- One icon pack per project. Identify it and stick to it.
- Never draw, trace or improvise an icon. If the pack has none that fits, say so and suggest the closest ones from the same pack.
- Icons of one role share size and stroke weight.
- Other packs or hand-drawn vectors → **report**.

## 8. Accessibility (Apple HIG baseline, also for web)

- Hit area at least **44 × 44**. The visible control may be up to 30% smaller (at least **32 × 32**); extend the hit area invisibly (padding, `::before`, hit-slop; in Figma a 44 × 44 frame with no fill).
- Contrast at least **4.5:1** for body text, **3:1** for large text (≥ 18 regular or ≥ 14 bold) and meaningful UI (icons, input borders, focus rings).
- State is never shown by colour alone.
- At least **8** between adjacent tap targets.
- Code: semantic elements, visible focus, labels on icon-only buttons, respect reduced motion.
- Hit areas → **auto-fix** in code, **report** in Figma. Contrast and colour-only state → **report** with a compliant alternative.

## Checklist before delivering

1. All px/pt integers; non-integers rounded to even.
2. Nested radii follow the formula.
3. Internal ≤ external spacing; nothing below 6; values on the scale.
4. Card and button content on the text column; backgrounds hang outside.
5. No caps, no eyebrow labels, no ` · ` separators; text ≥ 11.
6. Same-type elements identical.
7. All icons from one pack; none hand-drawn.
8. Hit areas ≥ 44 (visible ≥ 32), contrast passes, state not colour-only.

## Adding a rule

Anna adds rules one at a time. Wait for her full description, then add it to the right section with its scope, exceptions and action (auto-fix or report).

Source: Anna's personal skill "Anna design rules" (claude.ai), moved here during onboarding on 2026-11-28.
