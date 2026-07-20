# Admin Guide 5. Clan Search & Profiles

Clan search and profile tools are the public/recruiter surfaces for showing
which clans fit a player, what each clan requires, and which clans should be
advertised when spots are open.

## What This System Owns

* Public clan card command: `!clan <tag>`
* Member search command: `!clansearch`
* Recruiter match command: `!clanmatch`
* Clan profile pages and criteria cards
* Clan ad scheduler and `!clanads post ...`
* "View Clan Card" button on clan ads

## Key Modules

| Area | Code owner |
| --- | --- |
| Clan profile command | `cogs/recruitment_clan_profile.py` |
| Recruiter panel | `cogs/recruitment_recruiter.py` |
| Member search panel | `cogs/recruitment_member.py` |
| Clan ads command | `cogs/recruitment_clan_ads.py` |
| Clan ads service | `modules/recruitment/clan_ads.py` |
| Card rendering | `modules/recruitment/cards.py` |
| Search logic | `modules/recruitment/search.py`, `modules/recruitment/views/` |

## Commands

| Command | Purpose |
| --- | --- |
| `!clan <tag>` | Posts a public clan profile card. |
| `!clansearch` | Opens the member search panel. |
| `!clanmatch` | Opens the recruiter search/match panel. |
| `!clanads post all` | Deletes existing clan ads in the ad channel and posts all qualifying ads. |
| `!clanads post <tag>` | Reposts one clan ad after deleting the prior ad for that clan. |

## Clan Ads Contract

Clan ads are sheet-driven and gated by the `clan_ads` Feature Toggle.

Important Config keys:

* `clan_ad_messages_tab`
* `clan_ad_rules_tab`
* `clan_ad_channel_id`
* `clan_ad_raid_role_id`
* `clan_ad_notification_message`
* `clan_ad_post_interval_hours`
* `clan_ad_last_posted_at_utc`

The messages tab controls per-clan ad copy and durable message IDs. The rules
tab controls which brackets qualify and how many open spots are required. When
an ad is posted, the bot writes post status and last-message metadata back to
the messages tab.

## Expected Behavior

* `!clan <tag>` renders the profile from sheet-backed clan data.
* The profile card can flip between overview and entry criteria.
* `!clansearch` and `!clanmatch` keep results in-place and avoid channel spam.
* `!clanads post all` clears existing ads before posting the current qualified
  set.
* Every clan ad includes a persistent "View Clan Card" button.
* Clan ad buttons answer ephemerally and should defer quickly to avoid Discord
  interaction timeouts.

## Debugging Checklist

If profile cards fail:

* Confirm the clan tag exists in the clan roster.
* Run `!refresh clansinfo`.
* Check crest/emoji fields if images are missing.
* Check `Embed Links` and attachment permissions.

If search results look wrong:

* Confirm recent sheet edits were refreshed.
* Check filter values against actual clan roster values.
* Check reservation-derived availability if open spots are surprising.

If clan ads fail:

* Confirm `clan_ads` is enabled.
* Check `clan_ad_channel_id`.
* Check messages/rules tab names in Config.
* Confirm required clan fields exist: `clan_tag`, `clan_name`, `bracket`,
  `open_spots`.
* Check the last status/error columns in the clan ad messages tab.
