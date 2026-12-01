# Decisions (ADRs)

Owner: Anna Astakhova | Last reviewed: 2026-12-01 | Status: draft

Architecture decision records for choices that affect more than one project. A decision inside one project lives in that project's repo. One file per decision: `NNNN-short-title.md` (zero-padded, sequential), from [`_template.md`](_template.md). Accepted ADRs are never edited; supersede them with a new one.

## Index

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-studio-sdd-setup.md) | Studio knowledge base + plugin marketplace + OpenSpec | accepted (web-client part superseded by 0002) | 2026-11-28 |
| [0002](0002-retire-web-kit.md) | Retire the web kit; Astro + Cloudflare; review panel as its own tool | accepted | 2026-11-28 |
| [0003](0003-ios-minimum-version.md) | iOS apps target iOS 26 as the minimum version | accepted | 2026-11-28 |
| [0004](0004-ios-app-architecture.md) | iOS app architecture: SwiftUI with @Observable models, logic in a local Swift package | accepted | 2026-11-28 |
| [0005](0005-ios-persistence.md) | iOS persistence: SwiftData with a CloudKit-compatible schema, local first | accepted | 2026-11-28 |
| [0006](0006-allow-ai-training-bots.md) | Client sites allow AI training bots by default | accepted | 2026-11-30 |
| [0007](0007-ios-library-and-mechanics.md) | iOS apps in development: a stable library and changeable mechanics | accepted | 2026-12-01 |
| [0008](0008-ios-ci-self-hosted.md) | iOS checks run on Anna's Mac as a self-hosted GitHub runner | accepted | 2026-12-01 |
