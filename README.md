# Assembly Instruction Tracker

Birlea's Assembly Instruction (AI) rollout tracker — a single-page app backed by Supabase.

**Live:** https://buyingteambirlea.github.io/Assembly-Instruction-Tracker/

## Notes
- `index.html` is the whole app. Edit it and push to `main`; GitHub Pages redeploys in about a minute.
- Data lives in Supabase (`suppliers`, `ais`, `ai_timeline`, `ai_files`, `ai_checklist`).
- Files are saved to the SharePoint **AI Hub** folder (Compliance › PRODUCTS › QC › AI › AI Hub) via Chrome's folder access. The first time you open the new link on each PC, click **AI Hub** in the top bar and pick the folder again.

## Workflow
| Files on the item card | Status |
|---|---|
| none yet | Awaiting Nth Draft |
| Supplier draft uploaded → `[Title] - Draft N` | Pending Review |
| LS amendment uploaded → `[Title] - Draft N - LS Amendment` | Send Amendment |
| Amendment ticked as sent | Awaiting (N+1)th Draft |
| Mark Complete → chosen draft becomes `[Title] - Draft N - FINAL` | Completed (folder moves to Complete) |

File labels in Supabase: `dN` draft, `aN` amendment not sent, `aNs` amendment sent, `final`.
