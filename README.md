# YouTube Insights by Porter Metrics

Know which videos grow your channel, and publish the next one from the same chat. Claude reads your channel and handles uploads, titles, thumbnails, playlists and comments.

## What you can ask

- "Which videos bring subscribers?"
- "Upload this video as private."
- "Improve the title and description of my last video."
- "Which comments should I answer?"
- "Make a playlist with my five best tutorials."
- "Connect my YouTube channel."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `top-videos` and `upload-video`.
- **Skills:** youtube reporting, youtube audit and youtube video management, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `youtube-script-writer`, `youtube-transcript-scraper`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official YouTube APIs with the access you grant when you sign in. Through it, Claude can:

- **Read** the channel, videos, playlists, comments and analytics.
- **Create** videos, playlists and comment replies.
- **Change** titles, descriptions, tags, privacy, thumbnails and comment moderation.
- **Delete** videos. Deleting cannot be undone.
- **Publish** to YouTube, where people see it, the videos and replies you approve.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-youtube --marketplace portermetrics/claude-porter-youtube-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the YouTube channel you want to use.

Support: support@portermetrics.com
