# Admin Guide Troubleshooting Table

Use this page as a first-pass symptom lookup. It is not a replacement for logs,
but it should point you at the right owner quickly.

| Symptom | Likely owner | First checks | Next action |
| --- | --- | --- | --- |
| Bot is offline | Runtime/CoreOps | Render logs, `/health`, `/ready`, `DISCORD_TOKEN` | Restart deploy, then check import/startup errors. |
| `!health` fails | CoreOps | Runtime logs, bot permissions, command load errors | Check `packages/c1c-coreops` import errors and RBAC. |
| Commands missing from help | CoreOps help | command metadata, access tier, role IDs | Run help diagnostics or inspect command metadata export. |
| Welcome panel missing | Welcome watcher | `WELCOME_CHANNEL_ID`, Ticket Tool ID, feature toggles, permissions | Check watcher logs and thread parent channel. |
| Welcome questions missing | Onboarding sheet | `ONBOARDING_SHEET_ID`, Config tab, question tab headers | Run `!reload`, then test in one ticket. |
| Promo panel missing | Promo watcher | `PROMO_CHANNEL_ID`, trigger marker, R/M/L thread code, toggles | Check `promo_enabled` and `enable_promo_hook`. |
| Promo summary missing fields | Promo controller/sheet | promo question schema, leadership tab, answer IDs | Compare sheet question IDs to summary fields. |
| Ticket does not finalize | Welcome/Promo close flow | thread name, tags, bot thread permissions | Use `!finishplacement` only after checking close logs. |
| `!reserve` rejected | Placement | role access, ticket/channel scope, feature toggle, clan tag | Check `RESERVATIONS_TAB` and clan row. |
| Availability math wrong | Placement/Recruitment | active reservation rows, manual open spots, derived columns | Recompute via helper or rerun controlled correction. |
| `!clanmatch` empty | Recruitment panel | `recruiter_panel`, clan cache, filters, roster rows | Run `!refresh clansinfo`. |
| `!clansearch` empty | Member panel | `member_panel`, cache, filter values | Refresh clan data and simplify filters. |
| `!clan <tag>` fails | Clan profile | clan tag row, crest/emoji data, embed permissions | Refresh clan cache and test another tag. |
| Clan ads do not post | Clan ads | `clan_ads`, ad Config keys, rules tab, open spots | Inspect last status/error columns. |
| `!shards` wrong channel | Shard tracker | `SHARD_MERCY_CHANNEL_ID` | Run in configured channel or fix Config. |
| Shard buttons fail | Shard tracker | owner check, stale panel, strict headers | Re-run `!shards`; check sheet schema. |
| Fusion reminder duplicates | Fusion scheduler | reminder tab, dedupe rows, settings tab | Check state writes after posting. |
| Fusion announcement stale | Fusion announcement refresh | message ID, status hash, event date fields | Run `!fusion refresh-announcement`. |
| Reset reminder wrong time | Reset scheduler | `reference_date_utc`, `cycle_days`, `lead_minutes`, `next_scheduled_post_utc` | Fix sheet values, then reload/reconcile. |
| Progress guide post missing | Progress guides | Config tabs, forum post row, destination IDs | Run `!progressguides publish`. |
| Progress guide text wrong | Progress guides sheet | visible copy fields in Sheets | Fix sheet text, then refresh. |
| Achievements image not updating | Achievements | range keys, message ID keys, channel ID | Run `!achievements refresh` after checking Config. |
| Who We Are role wrong | Role map | `ROLEMAP_TAB`, role IDs, sheet category/order | Run `!whoweare` after correcting sheet. |
| Server map stale | Server map | `SERVER_MAP`, channel ID, state message IDs | Run `!servermap refresh`. |
| Cleanup/keepalive noisy | Housekeeping | dry-run, target rows, cadence keys | Check Config before enabling destructive cleanup. |
| Sheets quota errors | Sheets layer | repeated refreshes, scheduler loops, retry logs | Wait/back off and avoid repeated manual refreshes. |
| CI stuck or too slow | GitHub Actions | shard logs, timeout settings, latest failed job | Inspect artifacts/logs before changing tests. |

## Fast Triage Order

1. Check whether the feature is enabled.
2. Check the target channel/thread ID.
3. Check bot permissions in that channel/thread.
4. Check the relevant workbook ID and Config tab.
5. Check required headers.
6. Run reload/refresh.
7. Only then consider code changes.
