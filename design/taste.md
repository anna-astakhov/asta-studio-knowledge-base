# Taste

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

Anna's design preferences, so explorations start close to what she likes and do not repeat rejected ideas. Filled during onboarding (`asta-studio-core:onboard`) and updated after each `direction.md` that reveals a preference.

## How Anna works

- Explores a lot; often has no final picture at the start. Makes several versions and combines the best parts into one.
- Gives references as screenshots, links, Figma frames and descriptions in words.
- Reference sources she uses: Mobbin, Land-book, Behance, Dribbble, Awwwards. She does not keep a list of favourite designs on purpose, so that projects do not end up looking alike.
- Designs desktop first for the web; Claude adapts tablet and mobile.

Taste is **per project**, not a fixed personal style. Every project should look unique: do not carry a style from one project into another. The rules below are the defaults and hard limits; each project's `direction.md` decides the rest. Hard geometry, spacing, type and accessibility rules are in [`rules.md`](rules.md).

## Typography

- Default for work with Claude: **Inter Tight** on the web, the **Apple system font (SF Pro)** on iOS. If nothing else is chosen, use Inter Tight.
- Classic typefaces (for example Helvetica) are welcome.
- Creative or display typefaces: Anna picks them in Figma and sends Claude concrete options. Claude does not choose them on its own.
- **Never use typefaces from Russian foundries.** Anna checks each typeface with the [Шрифторіз Chrome extension](https://chromewebstore.google.com/detail/feendpladlpdnnkpckjngpmbankmepda) (manual for now; see open questions).
- **Red zone:** dated typefaces such as Comic Sans and Montserrat. Never propose them.

## Colour

- No personal palette. Colour is chosen per project from: the client's brand colour and brand book (if any), colour psychology, and what colours mean in the client's region and culture.
- **Avoid:** very pale yellowish off-whites that look like stained, aged paper, and muddy warm browns. Every other hue is allowed when it fits the task.

## Layout and density

- Default: **more air**. Spacious sections, fewer elements per screen. A project may be denser when the task needs it; spacing values follow [`rules.md`](rules.md#3-spacing).

## Motion, sound and haptics

- Anna loves motion in interfaces, as long as it is beautiful and purposeful. Example gallery: [transitions.dev](https://transitions.dev/).
- She loves sound in interfaces. Example library: [bencho.dev/sounds](https://bencho.dev/sounds).
- On iOS she loves haptics (vibration feedback).
- Always respect reduced motion (see [`rules.md`](rules.md#8-accessibility-apple-hig-baseline-also-for-web)).

## Copy tone

- Per project, from the brief and the client's brand. No default tone.

## Avoid

The generic "AI-generated" UI look. In particular:

- All caps, small labels above headings (also in outlined pills) and middle-dot separators: banned, see [`rules.md`](rules.md#5-typography).
- Outlines/borders and badges on everything.
- Putting all information into cards.

## Open questions

- Шрифторіз weighs a lot of context (the author, their history, their political stance), not one simple list, so for now the check stays with Anna. An official MCP exists but needs a paid plan, which Anna declined (2026-12-01). See `feedback/skill-backlog.md` #4.
