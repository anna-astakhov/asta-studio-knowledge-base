# Client project lifecycle (web)

Owner: Anna Astakhova | Last reviewed: 2026-11-30 | Status: draft

How a client website moves from first message to handoff. Step-by-step: [`../runbooks/new-web-client-project.md`](../runbooks/new-web-client-project.md). Defaults: [`../platforms/web/README.md`](../platforms/web/README.md).

```mermaid
flowchart LR
    A[Lead] --> B[Brief]
    B -->|approval| C[Moodboard]
    C -->|approval| D[Wireframe]
    D -->|approval| E[Design]
    E --> F[Build]
    F --> G[Release]
    G --> H[Launch check]
    H --> I[Handoff]
    I --> J[Warranty / care]
```

| Stage | Output | Client signs off? | Where it is recorded |
|-------|--------|-------------------|----------------------|
| Lead | Who, what, deadline, budget, which package | No | Project card in [`../projects/`](../projects/README.md) |
| Brief | Brief, scope, open `toConfirm` items | Anna approves | `docs/brief.md` in the client repo |
| Moodboard | One approved visual direction ([glossary](../constitution/glossary.md#moodboard)) | Yes, in the [review hub](../projects/asta-review.md) | Hub approval history; `direction.md` of the OpenSpec change |
| Wireframe | Pages, blocks, their order and near-final text ([glossary](../constitution/glossary.md#wireframe)) | Yes, in the review hub | Hub approval history; exported `wireframe.json` and `approval.md` committed to the client repo; the change's specs |
| Design | Brand tokens and per-section design | Anna decides; client sees the preview | `design/` folder in the client repo |
| Build | The site on the preview URL | Client reviews the preview | Pull requests |
| Release | Production on the client's domain | Anna | Release tag `v1.0.0` |
| Launch check | Checklist passed | Anna | [`../platforms/web/launch-checklist.md`](../platforms/web/launch-checklist.md) |
| Handoff | Accounts, written instructions, records | Client receives | [`../runbooks/client-handoff.md`](../runbooks/client-handoff.md) |

## Rules

- **Where approvals live.** Moodboard and wireframe are approved in the review hub [`asta-review`](../projects/asta-review.md) through the client's secret link; the hub keeps a frozen snapshot of every approved version. After the wireframe approval, Anna exports `wireframe.json` and `approval.md` from the hub and Claude commits them to the client repo. Later stages (design preview, built site) are approved on a preview link in any channel and Claude records them in the repo: what was approved, when, by whom, the preview link and the commit. Format: `docs/approvals.md`, one entry per approval.
- **An approval is a contract snapshot.** After a stage is approved, a change is a new revision that needs a new approval, and may be an add-on outside the package. The `asta-studio-web:client-change` skill handles this.
- Communication with clients happens in Telegram, WhatsApp, Instagram DM, email and calls. Decisions and approvals must end up in the repo, never only in chat.
- Pain points to design against: a fuzzy brief (ask early, mark `toConfirm`), endless small edits after approval (revisions and add-ons).
- Commercial terms (warranty period, payment milestones, support) are agreed per client. Record them in the project card, not here. Claude does not propose or ask about them; focus on the technical and design side.
