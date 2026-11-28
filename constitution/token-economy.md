# Token economy

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

Anna works on a Claude Pro plan. These habits keep sessions fast and within limits without lowering quality.

## Context lives in files, not in chat

- Project context is in the repo (`AGENTS.md`, specs, `direction.md`) and studio context is in this KB. A new session reads them; nobody re-explains.
- Start a fresh session (`/clear`) between unrelated tasks. A long chat costs more on every message.
- Skills read only the KB pages they need.

## Decide before generating

- Explore in low fidelity first: describe 3–4 contrasting directions, or show them side by side in one quick mock, before building any of them in code.
- Write down what was liked and rejected in `direction.md`, so the next round starts from there instead of from zero.
- Change one thing per iteration and say which one.

## Let Claude see the result itself

- Claude takes the screenshots (simulator or browser) instead of Anna describing what she sees.
- Visual checks run at fixed sizes (iOS: one device, light and dark, largest Dynamic Type; web: 1440 / 768 / 390 px).

## Use the right model for the job

- Planning, decisions and talking with Anna: the main session.
- Well-specified, checkable work (running checks, writing tests, reviewing a diff, scouting the repo): subagents on Sonnet.
- Critics run at gates (after a spec, before finishing), not after every edit.

## Stop loops early

- If the same fix fails twice, stop, explain what is known, and propose a different approach.
- If the work grows beyond the spec, stop and update the spec first.
