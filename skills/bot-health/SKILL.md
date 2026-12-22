---
name: bot-health
description: Check which of the person's Sidelight Discord bots are working and which need attention. Use for "are my bots up", "is our bot down" or a morning check of the bots.
---

Report the health of all the person's bots, or only those named. Use the sidelight connector and follow the sidelight-data skill.

1. Call `list_bots`.
2. List bots with `expected_offline` set to 1, or a `lifecycle_state` other than `ACTIVE`, separately as deliberately offline.
3. Any other bot needs attention if one of these is true:
   - `heartbeat_at` is empty or more than 3 minutes old. Compare it with the current UTC time.
   - `discord_connected` is 0.
   - `process_health` is not `healthy`, or `host_status` is not `running`.
   - `open_problems` is not empty. It gives each problem's type and start time.

Start with the answer, such as "Both bots are working" or "1 of 3 bots needs attention". For each problem, give the bot, what is wrong and since when. Say when a cause is a guess. Don't list healthy bots one by one unless asked.

If a bot is running but something isn't posting, `get_bot_report` shows missing Discord permissions and storage problems. It is only there if the person allowed changes.

If a check fails, say which one. Never report a bot as healthy because its data could not be read.

If a bot is down, direct the person to its page in Sidelight Dashboard, or to Sidelight support.
