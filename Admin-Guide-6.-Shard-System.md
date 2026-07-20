# Admin Guide 6. Shard System

The Shard & Mercy tracker lets members track RAID shard counts, mercy counters,
last pulls, and clan sharing/reminders inside a dedicated Discord channel.

## What This System Owns

* `!shards [type]`
* `!shards set <type> <count>`
* per-user private shard threads
* stash counts and mercy counters
* Primal Legendary and Primal Mythical mercy split
* Remnant Mythical summon tracking
* weekly shard reminders and optional clan sharing

## Key Modules

| Area | Code owner |
| --- | --- |
| Discord command and routing | `modules/community/shard_tracker/cog.py` |
| Buttons and modals | `modules/community/shard_tracker/views.py` |
| Sheet adapter and schema | `modules/community/shard_tracker/data.py` |
| Mercy math | `modules/community/shard_tracker/mercy.py` |
| Reminder scheduler | `modules/community/shard_tracker/scheduler.py` |

## Commands

| Command | Purpose |
| --- | --- |
| `!shards [type]` | Opens or refreshes the user's shard tracker panel. |
| `!shards set <type> <count>` | Force-sets one stash count. |
| `!shards reminder-debug` | Admin/debug helper for shard reminder state. |

Shard commands are restricted to the configured shard channel. If a user runs
the command in the parent channel, the bot creates or reuses their private
thread and points them to it.

## Sheet Contract

The tracker uses `MILESTONES_SHEET_ID` and the Milestones Config tab.

Important Config keys:

* `SHARD_MERCY_TAB`
* `SHARD_MERCY_CHANNEL_ID`
* `SHARD_CLANS_TAB`
* `SHARD_REMINDER_TAB`

Emoji keys may come from environment/config:

* `SHARD_PANEL_OVERVIEW_EMOJI`
* `SHARD_EMOJI_ANCIENT`
* `SHARD_EMOJI_VOID`
* `SHARD_EMOJI_SACRED`
* `SHARD_EMOJI_PRIMAL`
* `SHARD_EMOJI_MYSTERY`
* `SHARD_EMOJI_REMNANT`

The main shard tab has a strict header schema. Do not reorder, rename, or merge
headers casually.

## Mercy Reference

| Type | Mercy threshold | Increment after threshold |
| --- | --- | --- |
| Ancient Legendary | after 200 shards | +5% per shard |
| Void Legendary | after 200 shards | +5% per shard |
| Sacred Legendary | after 12 shards | +2% per shard |
| Primal Legendary | after 75 shards | +1% per shard |
| Primal Mythical | after 200 shards | +10% per shard |
| Remnant Mythical | after 24 summons | +1% per summon |

Primal Mythical and Legendary counters are separate. Mystery shards have no
mercy. Remnant tracking uses summons, not raw currency, for mercy depth.

## Healthy Behavior

* Each user has one private shard thread.
* Buttons only work for the thread owner.
* Stash/pull/result buttons write to Sheets immediately.
* The message edits in place after each update.
* The parent channel stays clean except for short pointer messages.

## Debugging Checklist

If the tracker will not open:

* Check `SHARD_MERCY_CHANNEL_ID`.
* Check `MILESTONES_SHEET_ID`.
* Check `SHARD_MERCY_TAB`.
* Confirm row 1 headers match the expected schema.
* Check that the bot can create private threads.

If buttons fail:

* Confirm the user is the thread owner.
* Check whether the panel message is old or expired.
* Run the command again to summon a fresh panel.
* Check logs for sheet write failures or header mismatch errors.
