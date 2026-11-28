# Client project lifecycle (web)

Owner: Anna | Last reviewed: 2026-11-28 | Status: draft

How a client website moves from first message to handoff. The web kit implements the review and approval parts; this page is the studio view of the whole path. Kit-specific steps live in the kit's runbook (`docs/new-project.md` in each client repo).

```mermaid
flowchart LR
    A[Lead] --> B[Brief + setup]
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
| Brief + setup | Brief, site configuration, design pipeline | Anna approves | `apps/site/project/{brief,setup,approval}.json` |
| Moodboard | Visual direction (up to 4 boards) | Yes | Review module, approval snapshot |
| Wireframe | Page structure from the block library | Yes | Review module → `src/content/structure/*.json` |
| Design | Brand tokens and per-section design | Anna decides; client sees the preview | `design/` folder in the client repo |
| Build | The site on the preview URL | Client reviews the preview | Pull requests |
| Release | Production on the client's domain | Anna | Release tag `v1.0.0` |
| Launch check | Checklist passed | Anna | [`../platforms/web/launch-checklist.md`](../platforms/web/launch-checklist.md) |
| Handoff | Accounts, written instructions, records | Client receives | [`../runbooks/client-handoff.md`](../runbooks/client-handoff.md) |

## Rules

- **An approval is a contract snapshot.** After a stage is approved, a change is a new revision that needs a new approval, and may be an add-on outside the package. The `asta-studio-web:client-change` skill handles this.
- Communication with clients happens in Telegram, WhatsApp, Instagram DM, email and calls. Decisions and approvals must end up in the review module or the repo, never only in chat.
- Pain points to design against: a fuzzy brief (ask early, mark `toConfirm`), endless small edits after approval (revisions and add-ons).
- Commercial terms (warranty period, payment milestones, support) are agreed per client. Record them in the project card, not here. Claude does not propose or ask about them; focus on the technical and design side.
