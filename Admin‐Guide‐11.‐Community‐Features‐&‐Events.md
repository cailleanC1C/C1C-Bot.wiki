# Admin Guide 11. Community Features & Events

This page groups the community systems that are not pure recruitment ticket
flows: Fusion/Titan events, reset reminders, progress guides, achievements,
leagues, and other scheduled community posts.

## Systems

| System | Commands / trigger | Main owner |
| --- | --- | --- |
| Fusion/Titan tracker | `!fusion publish`, `!fusion refresh-announcement`, `!titan publish` | `modules/community/fusion/` |
| Reset reminders | automatic scheduler | `modules/community/reset_reminders/` |
| Progress guides | `!progressguides publish`, `!progressguides refresh` | `modules/community/progress_guides/` |
| Achievements images | `!achievements publish`, `!achievements refresh` | `modules/housekeeping/achievements.py` |
| Achievement Collector | `!achievementcollector preview/publish/rank` plus scheduler | `modules/housekeeping/achievement_collector.py` |
| C1C Leagues | `!leagues post` plus Monday/Wednesday scheduler | `modules/community/leagues/` |
| C1C recruitment ad | `!c1cad` plus scheduler | `modules/housekeeping/c1c_ad.py` |
| Mirralith overview | `!mirralith refresh` plus scheduler | `modules/housekeeping/mirralith_overview.py` |

## Fusion/Titan Tracker

Uses `MILESTONES_SHEET_ID` and Milestones Config.

Important Config keys include:

* `FUSION_TAB`
* `FUSION_EVENT_TAB`
* `FUSION_REMINDER_TAB`
* `FUSION_USER_EVENT_PROGRESS_TAB`
* `FUSION_TRADITIONAL_USER_PROGRESS_TAB`
* `FUSION_REMINDER_SETTINGS_TAB`

Healthy behavior:

* `!fusion publish` posts the configured announcement embed.
* Users opt in/out with buttons, not commands.
* Reminders dedupe through the reminder tab.
* Announcements refresh status as events move from upcoming to live to ended.
* The opt-in role is cleaned up after the fusion ends.

## Reset Reminders

Uses a configured reset reminder tab.

Core columns:

* `reset_id`
* `label`
* `status`
* `reference_date_utc`
* `cycle_days`
* `lead_minutes`
* `role_id`
* `channel_id`
* `thread_id`
* `embed_title`
* `embed_description`
* `embed_footer`
* `button_label_opt_in`
* `button_label_opt_out`
* `last_sent_for_reset_utc`
* `next_scheduled_post_utc`
* `last_message_id`
* `emoji_name_or_id`

Healthy behavior:

* The scheduler posts before the configured reset time.
* Old reminder messages are deleted/replaced when appropriate.
* Buttons add/remove the configured opt-in role.
* `next_scheduled_post_utc` reflects the next actual reminder post.

## Progress Guides

Uses `MILESTONES_SHEET_ID` and Milestones Config. Current guide families include
ARB, RAM, MAR, FW_N, and FW_H.

Important Config keys include:

* `PROGRESS_FORUM_POSTS_TAB`
* `PROGRESS_GUIDES_TAB`
* `PROGRESS_FAQ_TAB`
* `PROGRESS_ASSETS_TAB`
* `PROGRESS_CATEGORIES_TAB`
* `PROGRESS_USER_STATE_TAB`
* Faction Wars tabs such as `PROGRESS_FW_FACTIONS_TAB`,
  `PROGRESS_FW_CHAMPION_GUIDES_TAB`, and hard-mode condition tabs

Healthy behavior:

* Visible guide text comes from Sheets.
* Publish creates missing guide/help posts.
* Refresh edits existing guide/help posts.
* FW Normal and FW Hard track stars by faction.
* FW Hard shows Conditions; normal FW does not.

## Achievements

`!achievements publish` exports configured sheet ranges as images and posts them
to the configured channel. `!achievements refresh` edits the existing messages.

Important Config keys:

* `achievement_tab`
* `achievement_post_channel_id`
* `achievement_range_count`
* `achievement_range_1`, `achievement_range_2`, ...
* `achievement_post_message_id_1`, `achievement_post_message_id_2`, ...

Achievement Collector is separate: it counts active achievement roles and posts
a leaderboard. It also depends on `ACHIEVEMENTS_SHEET_ID` for role definitions.

## C1C Leagues

Leagues uses `LEAGUES_SHEET_ID` and `LEAGUES_CONFIG_TAB`.

Healthy behavior:

* Monday reminder asks admins to update the sheet.
* Wednesday approval reminder waits for the configured admin reaction.
* `!leagues post` manually posts league boards and announcement.
* Image submissions in the configured channel grant the league role.

## Debugging Checklist

For any community feature:

* Check the workbook ID first.
* Check the feature toggle if one exists.
* Check the Config tab key for the target tab/channel/thread.
* Check required headers before changing code.
* Check whether the feature stores message IDs and whether those IDs are stale.
* Run the manual publish/refresh command only after confirming the destination.
