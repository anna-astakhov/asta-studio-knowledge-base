# iOS design checklist

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

Checks for every new or changed screen, based on Apple's Human Interface Guidelines. Used by the `design-critic` agent and by `asta-studio-ios:ios-preview`. When in doubt, the current HIG on developer.apple.com wins over this list.

## Layout

- [ ] Content respects safe areas; nothing hides under the notch, Dynamic Island or home indicator.
- [ ] Works on the smallest supported iPhone and on the largest; no truncated key text.
- [ ] Standard navigation: `NavigationStack` with titles, tab bar for top-level sections, sheets for focused tasks.

## Type and Dynamic Type

- [ ] Text uses text styles (`.body`, `.headline` …) or scales with Dynamic Type.
- [ ] Screen is usable at the largest accessibility text size: text wraps, layouts switch from horizontal to vertical where needed.

## Colour and dark mode

- [ ] Every colour comes from the app's tokens or system colours, with light and dark variants.
- [ ] Contrast is sufficient in both modes, including on images.

## Interaction

- [ ] Tap targets are at least 44 × 44 pt.
- [ ] Destructive actions are clearly marked and confirmable or undoable.
- [ ] Haptics are used sparingly and match the system meaning.

## Accessibility

- [ ] Every control and meaningful image has a VoiceOver label; decorative images are hidden.
- [ ] Focus order makes sense with VoiceOver.
- [ ] Information is never shown by colour alone.

## States

- [ ] Empty, loading, error and success states exist and are designed, not default.
- [ ] Offline and "permission denied" states exist where the screen needs network or a permission.

## System integration

- [ ] Permission prompts appear only when needed, with a clear purpose string.
- [ ] SF Symbols are used for standard actions.
