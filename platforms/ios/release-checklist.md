# iOS release checklist

Owner: Anna Astakhova | Last reviewed: 2026-11-28 | Status: draft

Checks before TestFlight and before App Store submission. Apple's requirements change; before each submission, confirm the current rules in App Store Connect Help and the App Review Guidelines on developer.apple.com, and update this list when something differs.

## Before the first TestFlight build

- [ ] Apple Developer Program membership active; Anna knows who the Account Holder is.
- [ ] Bundle identifier final (it cannot be changed after release).
- [ ] App record created in App Store Connect with the same bundle identifier.
- [ ] Signing: automatic signing with Anna's team in Xcode.
- [ ] App icon in all required sizes (single 1024 px source in the asset catalog).
- [ ] Marketing version and build number set; build number increases with every upload.

## Privacy

- [ ] Privacy manifest (`PrivacyInfo.xcprivacy`) present if the app or its SDKs use APIs that require declared reasons.
- [ ] App privacy details ("nutrition label") in App Store Connect match what the app and its SDKs really collect.
- [ ] Every permission has a clear purpose string.
- [ ] Privacy policy URL ready (required for the App Store listing).

## Before App Store submission

- [ ] Screenshots for the required device sizes; no placeholder content.
- [ ] Name, subtitle, description, keywords, support URL.
- [ ] Age rating questionnaire completed.
- [ ] If the app has accounts: account deletion is possible from inside the app, and review notes include a demo account.
- [ ] In-app purchases or subscriptions (if any) configured and tested in the sandbox.
- [ ] Every screen passes [`hig-checklist.md`](hig-checklist.md).
- [ ] Crash-free on a real device for the main flows.

## After release

- [ ] App Store link, version and date recorded on the project card.
- [ ] Screenshots and a short screen recording saved for the case study.

## Open questions

- Common rejection reasons seen in studio apps: Not yet documented (add after each review).
