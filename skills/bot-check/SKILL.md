---
name: bot-check
description: Review one Sidelight bot's settings in plain English and flag anything missing or odd. Use for "how is our bot set up", "check the bot's settings" or comparing the settings of two bots.
---

Use the sidelight connector and follow the sidelight-data skill.

1. Find the bot with `list_bots`. If more than one could be meant, ask which.
2. Call `get_bot_settings`.
3. Some features keep settings in their own tables. Call `list_tables`, then read the tables ending in `_settings`, and `ticket_panels`, that matter to the question.

Group the answer by feature, saying what is on, what is off and where it posts. Show channels as `<#ID>` and roles as `<@&ID>`, because their names may not be available. Then list anything that looks wrong, such as a feature that is on with no channel. Describe these as things to check, because a gap can be deliberate. Give the time of the last settings change, and who made it if that is shown.

When comparing bots, show only the differences.

To change Starboard, Levels, Finish The Lyric or Drop The Track settings, follow the manage-features skill. For any other setting, direct the person to the bot's page on https://dashboard.sidelight.dev.
