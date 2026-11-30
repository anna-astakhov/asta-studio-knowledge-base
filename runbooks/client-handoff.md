# Client handoff

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: draft

When to use: a client site is live and passed the launch check. Agree with the client **before the release** what they keep and what Anna keeps (hosting and care by Anna, or a full transfer).

## 1. Accounts the client owns (Anna + client)

- [ ] Domain registrar.
- [ ] Analytics property: client added as Administrator.
- [ ] Search Console and Bing Webmaster Tools: client added as owner; Google Business Profile is the client's.
- [ ] Lead inbox or sheet shared with the client.
- [ ] Shopify: the store is the client's; Anna's collaborator access removed or kept by agreement.

## 2. What the client gets in writing (Claude drafts, Anna sends)

- [ ] Live URL.
- [ ] Where leads arrive and how to change the recipients.
- [ ] How to request changes and how a change is shipped.
- [ ] What is not included in the package (copy changes after launch, new sections, extra languages) and that these are add-ons.
- [ ] How long review links stay available.

Skill: `asta-studio-web:handoff` drafts this note in the client's language.

## 3. If the project is transferred (Anna)

- [ ] Secrets the client will need are recreated in the client's own accounts (never sent in chat).
- [ ] GitHub → **Settings** → **General** → **Danger Zone** → **Transfer ownership**.
- [ ] Hosting moved by redeploying from the client's account with the client's own token.

## 4. Anna's records

- [ ] Release tag, date and approved setup revision on the project card: this is the contract snapshot.
- [ ] Review links and comment history kept until the warranty period ends, then preview resources deleted.

## 5. Close the loop

- [ ] Anything that broke during the project, or a piece worth reusing: noted via `asta-studio-core:reflect`.
- [ ] Short reflection: `asta-studio-core:reflect`.
