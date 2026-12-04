# Separate Source / Target setup

Run commands from the bot owner's linked WhatsApp account, in private chat or any group:

1. Register each source: `!af source add <SOURCE_JID>`
2. Add a target to a source: `!af target add <SOURCE_JID> <TARGET_JID>`
3. Add more targets by repeating step 2 with the same source JID.
4. List targets: `!af target list <SOURCE_JID>`
5. Enable/disable: `!af source on <SOURCE_JID>` / `!af source off <SOURCE_JID>`
6. Check status: `!af source status <SOURCE_JID>`
7. Clear/remove source configuration: `!af source remove <SOURCE_JID>`

Use `!gjids` to obtain group JIDs. The bot must be a member of every source and target group. Use real group JIDs, not the examples. Settings are stored through the existing MongoDB group-settings functions.
