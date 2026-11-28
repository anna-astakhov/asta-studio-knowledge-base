# Web kit engineering review

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: closed

Time box: not needed (closed by ADR 0002).

## Question

Anna built `template-site-builder` before she had a structured way of working with AI, and considers its engineering foundation weak. Which parts should be kept, simplified, or rebuilt before the kit grows into the `business` and `shopify` presets?

## Observations (from a read-only pass on 2026-11-28)

Facts, not verdicts. Each needs checking against the live repository.

1. **Update path for client copies.** ADR-0007 (accepted) chooses Copier for generating projects and pushing template updates into them, but `docs/status.md` and the runbook create copies with GitHub **Use this template**, a one-off copy. Existing client copies therefore have no update path yet.
2. **Agents and rules are copied per repo.** `.claude/agents/` (8 subagents) and the "Working with Anna" rules in `docs/status.md` are copied into every client repo and cannot be updated there. They also do not reach iOS projects.
3. **ADR status drift.** 11 of 18 ADRs are accepted; 7 are proposed or deferred, several of which describe code that is already built (e.g. 0015, 0016).
4. **Complexity front-loaded.** A pnpm monorepo with three presets, a reserved `packages/review`, and Copier templating planned, while only the `landing` preset works end to end (ADR-0010 chose this deliberately).
5. **`status.md` carries several jobs.** It is session memory, studio rules, a changelog and an environment-gotchas list at once.
6. **Cloud-session constraints shaped the design.** Several choices work around limits of cloud sessions (REST-only `gh`, no access to Cloudflare from the sandbox, the repository as the only handoff point). Anna is happy to work locally, which removes some of these limits.
7. **Large custom module.** The built-in review module (editor, auth, storage) is, by its own ADR, the largest module and Cloudflare-only.

## Method

- Run as the first OpenSpec change in the kit (`asta-studio-core:explore`, then `asta-studio-core:spec`).
- For each observation: confirm or reject it, estimate the cost of leaving it, propose the simplest fix.
- Keep what works for clients today; no rewrite without a concrete benefit.

## Findings

Not run in full. During onboarding Anna decided the kit is no longer needed, which made a detailed review moot.

## Recommendation

Retire the kit; keep the review panel as a standalone tool and the studio defaults (form, consent, legal, SEO) in the KB.

## Outcome

[ADR 0002](../decisions/0002-retire-web-kit.md), 2026-11-28.
