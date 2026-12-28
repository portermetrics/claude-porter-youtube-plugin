---
name: youtube-porter-setup
description: Set up and run Porter for YouTube Insights - connect a YouTube channel, see who is signed in and on which plan, save blends, export data to Google Sheets or BigQuery on a schedule, and create, share or email reports. Use when the user is new, has no accounts, asks about their Porter account or plan, or wants a dashboard, a spreadsheet or a recurring report.
---

# Porter for YouTube Insights

## A new user

1. `whoami` shows the person, the company and the plan.
2. `connect_account()` returns an `authorization_url`. Give the user the link and wait: they sign in with Google in the browser.
3. When they confirm, `list_accounts()` shows the accounts. Offer one first question about their own data.

If the account they expect is missing, read the `hint` that list_accounts returns, and check that they signed in with the user who has access to it.

Accounts marked `available` have not been used in Porter yet. Querying one takes a place in the user's plan, so say it and ask first.

Porter cannot disconnect a YouTube channel from the chat. The user does it in the Porter app, at app.portermetrics.com.

## Which one do they need

| The user wants | Use |
|---|---|
| A number or a table now | `query_data`, nothing to save |
| The same data again, in reports or exports | A blend |
| The data in Google Sheets or BigQuery | A blend plus an export |
| Something to open or send to a client | A report |

## Blend and export

1. Ask where the data will go before creating the blend: `destination_type` is `google_sheets` or `bigquery` and cannot be changed later.
2. `create_blend` with a name and the accounts. It takes no metrics or dimensions.
3. `query_blend` with the full field ids, such as `youtube_views`, to check the numbers.
4. Find the destination. If there is none, connect it and wait for the user.
5. Show what will be written, where, whether it replaces what is there, and when. Create the export after the user agrees.

`list_destinations` finds it, `connect_destination` connects it and `schedule_export` creates the export.

- `date_range` uses `type`: `{"type": "last_30_days"}`.
- `write_mode`: OVERWRITE, APPEND, UPDATE or UNIQUE in BigQuery; OVERWRITE or INSERT_ROWS in Sheets. OVERWRITE replaces what the table or tab holds.
- With `cron_expression`, also pass `frequency` in capitals. Cron is in UTC: convert the user's hour and tell them.

## Reports

1. `draft_report_spec` with the user's words, the accounts and one line per section they asked for.
2. `publish_report_spec` with the `draft_id`. It returns the link.
3. A new report is private. Ask before opening it to anyone with the link or emailing it with `share_report`.
4. For a recurring email, agree on recipients, day, hour and timezone. Only email is available: there is no Slack or SMS delivery.

## Plans and account questions

`whoami` answers which plan is active, when a trial ends and how much of the free plan is used. For prices, invoices, team members, passwords or changing the email, search `get_knowledge` and answer from what it returns.
