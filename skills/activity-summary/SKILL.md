---
name: activity-summary
description: Summarise activity on a Sidelight bot's Discord server over a period, such as tickets, giveaways and games. Use for "what happened on our server this week" or figures for a report.
---

Use the sidelight connector and follow the sidelight-data skill.

1. Settle the bot and the period. If no period is given, use the last 7 days and say so.
2. Call `list_tables` for the bot, because features differ between bots.
3. Use `summarise_rows` with date filters wherever a total is enough. Useful tables, where the bot has them:
   - `tickets` (`created_at_utc`, `closed_at_utc`), grouped by `type` or `status`
   - `giveaways` (`start_time`, `end_time`), with `entry_count`
   - tables ending in `_rounds` for games
   - `finish_lyric_answers` (`date_utc`), grouped by `is_correct`
   - `starboard_posts` (`last_updated_at`)
   - for Workspace Admins, `temp_bans` (`created_at_utc`), and `audit_events` (`created_at_epoch`) grouped by `event_type`
4. Before filtering a date column, read one row to see its format. Some are ISO text in UTC and others are Unix seconds or milliseconds.

Lead with the main figures, then anything unusual. Give the exact dates covered. If a feature has no data for the period, say so, but don't treat that as proof that nothing happened. It may be switched off, or its older records may have been deleted.

Use totals, not names. Name individual members only if the person asks for that.
