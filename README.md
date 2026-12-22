# Sidelight for Claude

Sidelight runs custom Discord bots for fan communities. This plugin lets you ask Claude about the bots you can see in Sidelight Dashboard, and post messages through them.

You need a [Sidelight Dashboard](https://dashboard.sidelight.dev) account with access to at least one bot. When Claude asks you to connect, sign in with the Discord account you use for the Dashboard.

## What you can ask

- "Are my bots working?"
- "How is our bot set up? Flag anything that looks wrong."
- "Summarise the tickets opened on our server in the last 7 days."
- "Schedule this for Friday at 18:00 in our announcements channel."

## Posting

Posting is off unless you tick "Allow posting" when you connect. You need to be a Workspace Admin, with Discord's Manage Messages permission in the channel. Claude is told to show you the message and channel, and to wait for your yes, before it posts.

Claude can also edit or cancel posts that are still scheduled. It can't change bot settings, or messages that are already in Discord.

## What Claude can see

- You see only the bots you've been given access to, and only the data from each bot's own Discord server.
- Workspace Admins can also see member names and messages. Moderation records and the bot's audit log also need the matching Discord permission, such as Ban Members or View Audit Log. Viewers can't see any of these.
- To check those permissions, Sidelight asks Discord for your server list when you connect.
- Access is checked on every request. If your Dashboard access is removed, the plugin stops working for you.
- The data Claude reads to answer you is sent to Anthropic, which runs Claude.

The plugin contains instructions for Claude and the address of Sidelight's server, `https://mcp.sidelight.dev/mcp`. It has no scripts and runs no code on your computer.

## Help

Read the [documentation](https://docs.sidelight.dev/claude/) or email [hello@sidelight.dev](mailto:hello@sidelight.dev). See the [privacy notice](https://sidelight.dev/privacy/) and [terms](https://sidelight.dev/terms/).
