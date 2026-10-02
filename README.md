# Ranked Daily News

Power Automate flows that collect the last 24 hours of ABC News headlines, have an LLM rank them by importance, and deliver the result as a formatted daily report. There is **no code to run**: this repo holds exported flow packages that you import into Power Automate.

## How it works

1. **Collect.** Reads the [ABC News RSS feed](https://www.abc.net.au/news/feed/51120/rss.xml) and keeps only the items published in the last 24 hours.
2. **Rank.** Joins the headlines and sends them to the OpenAI Chat Completions API (`gpt-4o-mini`), which ranks and summarises them.
3. **Deliver.**
   - **Email flow**: runs every day at **12:00 (AEST)** and emails the ranked report.
   - **App flow**: is triggered from **Power Apps** and returns the ranked report to the app as the response.

## What's included

| Folder / file | Purpose |
|---|---|
| `DailyRankedNewsReport-Email/` | Exported flow package for the scheduled email report |
| `DailyRankedNewsReport-App/` | Exported flow package for the Power Apps–triggered version |
| `Daily Ranked News Report.docx` | Example of a generated report |

## Setup

1. Zip the **contents** of `DailyRankedNewsReport-Email/` or `DailyRankedNewsReport-App/`, so that `manifest.json` sits at the root of the zip.
2. In [Power Automate](https://make.powerautomate.com), go to **My flows → Import → Import Package (Legacy)** and upload the zip.
3. Reconnect the RSS and Outlook connectors when prompted.
4. **Add your OpenAI API key.** The key was removed from both flows. Open the **HTTP1** action and set the `Authorization` header to `Bearer <your-key>`.
5. For the email flow, set the recipient in the **Send an email (V2)** actions.

## Notes

- The flows are built entirely in Power Automate, so their behaviour is defined in the exported `definition.json` files rather than in source code.
- The two flows are independent. Import either one, or both.
- To use a different news source, change the feed URL in the **List all RSS feed items** action.
