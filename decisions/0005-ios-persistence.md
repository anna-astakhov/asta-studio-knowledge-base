# 0005: iOS persistence: SwiftData with a CloudKit-compatible schema, local first

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: accepted

Date: 2026-11-28

## Context

[`platforms/ios/README.md`](../platforms/ios/README.md) says to decide persistence per app and prefer the simplest that works. The first pilot, [Lehit](../projects/lehit.md), stores user data in SwiftData and keeps large reference data (a dictionary) as a read-only SQLite file in the app bundle. Sync between devices is planned through CloudKit, which needs the paid Apple Developer Program; Anna is not enrolled yet. A SwiftData schema used with CloudKit can only be extended after release, never changed.

## Options considered

1. **SwiftData, schema CloudKit-compatible from day one, local store until sync is needed**: Apple-native, no server, sync can be switched on later without a migration. CloudKit rules limit the schema (see below).
2. **SwiftData without CloudKit rules**: freer schema, but adding sync later may need a migration of users' data.
3. **Files (JSON) or UserDefaults**: simplest for tiny data, no queries or relations.
4. **A backend (Supabase, Firebase)**: accounts and cross-platform sync, but a server, costs and privacy work. Only when an app truly needs it.

## Decision

Studio default for user data: **Option 1**.

- SwiftData; every stored property optional or with a default, no `@Attribute(.unique)`, relationships optional, so CloudKit can be enabled later.
- Local store first; CloudKit private database once the app needs sync and the paid membership exists.
- Settings in `UserDefaults` (an App Group suite when extensions need them).
- Large read-only reference data: a bundled SQLite file, not SwiftData.
- Tiny apps with a few values may use `UserDefaults` or files instead, with a reason in the repo.
- A backend only when an app needs accounts or non-Apple platforms; that is a new ADR.

## Consequences

- Good: no server; sync is a switch, not a rewrite.
- Bad: CloudKit rules restrict the schema; after release the schema can only grow, so model changes need care before the first release.
- Update the Persistence row in `platforms/ios/README.md`.
