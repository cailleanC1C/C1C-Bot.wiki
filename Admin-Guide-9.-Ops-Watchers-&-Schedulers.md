# Admin Guide 9. Ops Watchers & Schedulers

Watchers react to Discord events. Schedulers run jobs in the background. When a
feature "does nothing", this is often the page to check before changing code.

## Watchers

| Watcher | Owner | Trigger |
| --- | --- | --- |
| Welcome watcher | `modules/onboarding/watcher_welcome.py` | Ticket Tool creates/updates welcome ticket threads. |
| Promo watcher | `modules/onboarding/watcher_promo.py` | Ticket Tool creates/updates promo/move/leadership threads. |
| Reaction fallback | `modules/onboarding/reaction_fallback.py` | Scoped reactions for onboarding/promo fallback paths. |
| Clan profile reactions | `cogs/recruitment_clan_profile.py` | Profile card reaction flips. |
| Leagues submission listener | `modules/community/leagues/cog.py` | Image uploads in the league submission channel. |

## Schedulers

| Job | Owner | Purpose |
| --- | --- | --- |
| Core cache refresh | `modules/common/runtime.py` | Refreshes sheet-backed buckets. |
| Watchdog | `modules/common/runtime.py` | Detects stalled runtime/Discord heartbeat. |
| Daily Recruiter Update | `modules/recruitment/reporting/` | Posts recruiter status report. |
| Reservation reminders | `modules/placement/reservation_jobs.py` | Warns staff about expiring holds. |
| Reservation auto-release | `modules/placement/reservation_jobs.py` | Expires stale reservations and recomputes availability. |
| Server map refresh | `modules/ops/server_map.py` | Keeps server map current. |
| Housekeeping cleanup | `modules/housekeeping/cleanup.py` | Deletes configured stale messages. |
| Housekeeping keepalive | `modules/housekeeping/keepalive.py` | Keeps configured threads alive. |
| Fusion reconcile | `modules/community/fusion/scheduler.py` | Refreshes announcements, reminders, role cleanup. |
| Reset reminders | `modules/community/reset_reminders/scheduler.py` | Posts rotating reset reminder messages. |
| Shard reminders | `modules/community/shard_tracker/scheduler.py` | Sends weekly shard reminder prompts. |
| Clan ads | `modules/recruitment/clan_ads.py` | Posts qualifying clan ads. |
| C1C ad | `modules/housekeeping/c1c_ad.py` | Renders/posts recruitment ad image. |
| C1C Leagues | `modules/community/leagues/scheduler.py` | Monday/Wednesday reminder and posting flow. |
| Achievement Collector | `modules/housekeeping/achievement_collector.py` | Scheduled badge leaderboard. |
| Mirralith overview | `modules/housekeeping/mirralith_overview.py` | Scheduled clan overview images. |

## Config Pattern

Most schedulers are controlled by three things:

1. feature toggle
2. Config tab row(s)
3. channel/thread permissions

If any one of those is wrong, the job should fail closed or skip safely.

## Important Housekeeping Config Keys

Cleanup:

* `HOUSEKEEPING_CLEANUP_ENABLED`
* `HOUSEKEEPING_CLEANUP_TAB`
* `HOUSEKEEPING_CLEANUP_RUN_EVERY_HOURS`
* `HOUSEKEEPING_CLEANUP_DRY_RUN`
* optional batch/pause/bot-role keys

Keepalive:

* `HOUSEKEEPING_KEEPALIVE_ENABLED`
* `HOUSEKEEPING_KEEPALIVE_TAB`
* `HOUSEKEEPING_KEEPALIVE_DEFAULT_MESSAGE`
* `HOUSEKEEPING_KEEPALIVE_STALE_AFTER_HOURS`
* `HOUSEKEEPING_KEEPALIVE_RUN_EVERY_HOURS`

## Healthy Behavior

* Startup logs show watchers loaded and scheduler jobs registered.
* Disabled toggles skip cleanly and explain why.
* Failed jobs log a concise warning/error without crashing the whole bot.
* Durable jobs write message IDs or last-run timestamps back to Config/state
  rows when needed.
* Re-running a publish/refresh command edits or replaces old bot output instead
  of duplicating endlessly.

## Debugging Checklist

If a watcher does not trigger:

* Confirm parent channel/thread ID.
* Confirm Ticket Tool bot ID if the trigger depends on Ticket Tool.
* Confirm feature toggles.
* Confirm thread name or marker pattern.
* Confirm the bot can view the channel and read message history.

If a scheduler does not run:

* Check `!health` and `!digest`.
* Check startup logs for registration.
* Check feature toggle status with `!cfg <KEY>`.
* Check Config tab values and required rows.
* Check destination permissions.

If a scheduler runs too often:

* Check durable state fields such as last sent, last message ID, or last run.
* Check timezone/UTC assumptions.
* Check whether the state write failed after posting.
