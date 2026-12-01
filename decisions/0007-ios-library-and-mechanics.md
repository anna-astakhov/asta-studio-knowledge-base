# 0007: iOS apps in development: a stable library and changeable mechanics

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: accepted

Date: 2026-12-01

## Context

[ADR 0004](0004-ios-app-architecture.md) puts logic in a local Swift package, but says nothing about how to split it. In the first pilot, [Lehit](../projects/lehit.md), almost everything was still going to change (packs, decks, learning rules, onboarding), while the person's own data (their words and their answer history) had to survive every change. With one store and one app model, the mechanics held relationships to the words, so any change to a mechanic risked the words. The [studio migration](../investigations/2026-11-lehit-studio-migration.md) rebuilt Lehit around this split between 2026-11-29 and 2026-12-01, and it landed without data loss on Anna's phone.

## Options considered

1. **A stable library plus changeable mechanics.** The library is the user's data and the code that builds it. Mechanics are the game around it. They sit in separate modules and separate stores, and mechanics refer to library records by ID. A mechanic can be redone or reset without touching the library. The cost is more modules, and lookups by ID instead of relationships.
2. **One module and one store, with care.** This is simplest at the start. Each mechanic change then needs a data migration, and a mistake can lose the user's data.
3. **Rebuild from scratch when the mechanics settle.** This keeps the early code simple, but throws work away and still needs a move of the user's data later.

## Decision

Option 1 is the studio default for apps whose mechanics are still changing:

- **Library (stable, precious):** the user's own records and the append-only log of what they did, plus the code that creates them (capture, building, reference data). The rule is that it always survives, and its schema only grows.
- **Mechanics (changeable):** everything that turns the library into an experience, such as collections, games, learning rules, onboarding and custom objects. The rule is that a mechanic may reset.
- **Code:** one Swift package with one module for the library core, one per mechanic, and one that builds the stores. Dependencies point down only (core ← mechanics ← store). Members shared inside the package are `package`; only what the app uses is `public`.
- **Data:** two SwiftData stores in one container, `library.store` and `play.store`. Mechanics refer to library records by ID, never by relationship. A store from an older layout moves once by copy, through a work folder with its completeness marker moved last, and the original is kept as a backup.
- **App:** one small shared model for stores, settings and messages, plus one model per mechanic beside its screens.
- Inside one app, an app-level answer log stays the source of truth, and any state computed from it is a cache.

An app with settled mechanics, or a tiny one, may keep one store and one module, with the reason written in its repo.

## Consequences

- Good: mechanics can be explored freely, and the user's data and progress survive. Each module is tested at its edge.
- Bad: lookups by ID cost fetches. Lehit's per-card lookups slowed screens until they were batched, and reading every word's log on each redraw cost about 1.6 s with 300 words. Plan batch reads and per-change caches from the start.
- Follow-ups:
  - The iOS platform table and [`runbooks/new-ios-project.md`](../runbooks/new-ios-project.md) point here.
  - `asta-studio-ios:ios-setup` scaffolds the split when an app's mechanics are still open.
