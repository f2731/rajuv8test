# WASI MD V7 - Heroku optimized build

## What changed
- Auto-forward now allows only image, video, document and media-album message types. Text, audio/voice, stickers and unknown types are blocked even if an old mapping asks for them.
- Multiple target groups are delivered with bounded concurrency (default 3, configurable from 1 to 5) instead of waiting for each target sequentially.
- Duplicate target JIDs are removed. Failed deliveries get one short retry and are logged.
- WhatsApp reconnect uses capped exponential backoff and resets after a successful connection.
- MongoDB is required at startup so Heroku does not silently run with a non-persistent local session.
- Node heap is capped at 384 MB to leave memory for native modules and media buffers on a small dyno.
- The uploaded archive contained a yt-dlp cookies.json with browser-session credentials; that file has been excluded from this release for account security. Add your own cookies file only if you personally need authenticated YouTube downloads.

## Heroku settings
Create a Heroku app and deploy this project. Use one `web` dyno. Set these Config Vars:

- `SESSION_ID`: a unique name, e.g. `wasi_md_v8`
- `MONGODB_URI`: MongoDB Atlas connection URI (required)
- `ADVANCED_MAPPING`: source-to-target rules (format below)
- `FORWARD_CONCURRENCY`: `3` recommended; allowed range is 1-5
- `PHONE_NUMBER`: optional international-format number if you use pairing-code login

Heroku provides `PORT` automatically. Do not hard-code it.

## Multiple source groups to multiple target groups
Use `!gjid` in each group to get its JID. Configure `ADVANCED_MAPPING` with one source-target rule per mapping, separated by semicolons:

```text
SOURCE_GROUP_JID_1:TARGET_GROUP_JID_1:document,image,video,album;SOURCE_GROUP_JID_1:TARGET_GROUP_JID_2:document,image,video,album;SOURCE_GROUP_JID_2:TARGET_GROUP_JID_3:document,image,video,album
```

Use real group JIDs ending in `@g.us`. The type names are singular and lowercase: `document,image,video,album`. If the type list is omitted, those media types are used by default. Text, audio/voice and stickers remain blocked.

After setting Config Vars, deploy/restart the app, pair WhatsApp once, and confirm the logs show MongoDB connected and WhatsApp connected. Keep the bot account in all source and destination groups.

## Speed and reliability notes
Concurrency 3 means up to three destination sends are in flight at once. Increase only gradually (4 or 5) if logs remain clean. High concurrency can trigger WhatsApp rate limits or temporary restrictions; this build deliberately caps it at 5. Very large media files, weak network, WhatsApp limits, MongoDB outages and Heroku maintenance can still delay delivery or cause downtime. A paid dyno helps keep the process running but cannot guarantee uninterrupted 24/7 service.

## Important
- Do not commit `.env`, WhatsApp auth data, MongoDB credentials or personal cookies to GitHub.
- This build was syntax-checked; it has not been connected to your WhatsApp account or live Heroku app, so real-world forwarding still needs a controlled test.

## Configure Auto-Forward directly from WhatsApp (no Heroku edits)

The bot owner can configure per-source-group routes from WhatsApp. Run the commands below from the SOURCE group using the linked bot account:

- `!af` — show help
- `!af add <TARGET_GROUP_JID>` — add a target group
- `!af remove <TARGET_GROUP_JID>` — remove a target
- `!af list` — show this source group's status and targets
- `!af on` / `!af off` — enable or disable forwarding for this source group
- `!af clear` — remove all targets and disable this source

To get a target group's JID, open that target group and send `!jid` (or use `!gjid` to list groups). Then return to the source group and run `!af add <JID>`. Settings are saved in MongoDB, so they remain after Heroku restarts and do not require a redeploy. Keep the global master switch enabled with `!autoforward on`.

Only messages sent from the bot owner's linked WhatsApp account can change these settings. The bot must be a member of each target group. The existing media-only routing allows images, videos, documents and albums; text, audio and stickers remain blocked.
