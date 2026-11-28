# Principles

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

## 1. Agree before building

Visible work starts from an agreed spec: a client approval in the review flow (web client projects) or an OpenSpec change (iOS apps, the web kit itself). Small fixes are the exception; see [`work-lanes.md`](work-lanes.md).

## 2. Simplicity first

- Prefer the smallest change that delivers the outcome. Add structure only when a real, current need asks for it.
- Every proposal names its **simplest version**. If the plan is bigger, it says why in one sentence.
- Name overengineering out loud: speculative options, premature abstraction, a framework for a one-off.
- New runtime dependencies need a reason recorded in a decision.

## 3. One fact, one place

Facts live in exactly one doc; everything else links to it. Project facts live in the project repo; studio facts live in this KB.

## 4. Never guess

Unknown facts are written as `Not yet documented` with an open question. Client facts that cannot be verified (prices, numbers, testimonials) are marked `toConfirm`, never invented.

## 5. Accessibility is part of done

- iOS: Dynamic Type up to the largest accessibility size, VoiceOver labels, 44 × 44 pt tap targets, sufficient contrast in light and dark mode.
- Web: keyboard use, visible focus, semantic headings, alt text, contrast via tokens, tap targets ≥ 44 px.

## 6. Privacy and the EU

The studio works under EU rules. Analytics and tracking load only after consent. Legal pages (privacy, imprint) are part of every public site. Client personal data never goes into a repository.

## 7. The client owns the client's things

Domain, analytics, email inbox, store and developer accounts belong to the client wherever possible, from the start. See [`../platforms/shared/accounts-and-ownership.md`](../platforms/shared/accounts-and-ownership.md).

## 8. Explain the why

Decisions are recorded with their reasons (ADRs, `direction.md`, spec proposals). This keeps future sessions consistent and becomes case-study material.

## 9. Excluded

- Russian-origin tools, services, frameworks and sources.
