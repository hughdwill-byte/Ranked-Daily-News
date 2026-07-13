# Ranked Daily News

Power Automate flows that fetch the day's news, rank the stories, and deliver a formatted daily report — either as an email or via the app flow. **No code required**; this repo contains exported flow packages you import into Power Automate.

## What's included

| Folder / file | Purpose |
|---|---|
| `DailyRankedNewsReport-Email/` | Exported flow package — sends the ranked report by email |
| `DailyRankedNewsReport-App/` | Exported flow package — app-based variant of the report |
| `Daily Ranked News Report.docx` | Example of the generated report |

## Setup

1. In [Power Automate](https://make.powerautomate.com), go to **My flows → Import → Import Package (Legacy)**.
2. Zip and upload the `DailyRankedNewsReport-Email` (or `-App`) folder contents as the package.
3. Reconnect the connectors when prompted (they're mapped in `connectionsMap.json`).
4. **Add your API key** — the news API key has been removed and replaced with `PLACEHOLDER` in both flows. Open the flow's HTTP action and paste in your own key before running.

## Notes

- Built entirely in Power Automate (Microsoft Flow), so behaviour is defined in the exported `definition.json` files rather than source code.
- The email and app flows are independent — import whichever delivery method you want (or both).
