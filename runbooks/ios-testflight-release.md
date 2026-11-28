# iOS TestFlight and App Store release

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

When to use: sending a build to testers or to App Review. Skill: `asta-studio-ios:ios-release`. Checklist: [`../platforms/ios/release-checklist.md`](../platforms/ios/release-checklist.md).

Status: not yet run end to end in the studio. Steps are verified on the first real release and this note is removed then.

## 1. Prepare (Claude)

- Run the release checklist; list what is missing.
- Bump the build number (and the marketing version for a new release).
- Build and run the tests: `xcodebuild test` for the app scheme.

## 2. Archive and upload (Anna, 5 minutes)

Xcode → select **Any iOS Device** → **Product** → **Archive** → in the Organizer: **Distribute App** → **App Store Connect** → **Upload**.

Why Anna does this: signing with her account and the upload dialog need her Apple ID.

## 3. TestFlight (Anna)

App Store Connect → the app → **TestFlight** → wait for processing → add testers (internal first).

## 4. Submit for review (Anna + Claude)

- Claude drafts the listing text, review notes and the "What's New" text.
- Anna: App Store Connect → the app → the new version → attach the build → **Add for Review** → **Submit**.

## 5. After the decision

- Approved: record version, date and link on the project card; save visuals for the case study.
- Rejected: copy the reason into the release checklist's open questions, fix, and resubmit.
