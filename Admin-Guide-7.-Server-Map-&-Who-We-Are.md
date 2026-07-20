# Admin Guide 7. Server Map & Who-We-Are

This page covers the Discord visibility/admin surfaces that explain the server:
the server map, Who We Are role map, guide help index, permissions UI, and role
audit helpers.

## What This System Owns

* Server map post: `!servermap refresh`
* Who We Are role map: `!whoweare`
* Guides help index: `!guideshelpindex refresh`
* Permissions UI: `!perm`
* role/visitor/Realmwalker style audits
* map runtime state stored in sheet Config

## Key Modules

| Area | Code owner |
| --- | --- |
| Server map command | `cogs/app_admin.py`, `modules/ops/server_map.py` |
| Server map state | `modules/ops/server_map_state.py` |
| Who We Are role map | `cogs/app_admin.py`, `modules/ops/cluster_role_map.py` |
| Guides help index | `modules/housekeeping/guides_help_index.py` |
| Permissions UI | `modules/ops/permissions_ui.py` |
| Role audit helpers | `modules/housekeeping/role_audit.py`, `cogs/housekeeping_realmwalker.py` |

## Commands

| Command | Purpose |
| --- | --- |
| `!servermap refresh` | Rebuilds server map messages from live Discord channels/categories. |
| `!whoweare` | Posts the Who We Are role map from the configured sheet tab. |
| `!guideshelpindex refresh` | Rebuilds the guides help index from forum posts. |
| `!perm` | Opens the admin-only permission overwrite UI. |
| `!audit realmwalker` | Runs the Realmwalker role/config audit. |
| `!roleaudit` | Posts role audit/reporting output. |

## Config and Sheets

Server map:

* Feature Toggle: `SERVER_MAP`
* ENV: `SERVER_MAP_CHANNEL_ID`
* ENV: `SERVER_MAP_CATEGORY_BLACKLIST`
* ENV: `SERVER_MAP_CHANNEL_BLACKLIST`
* Runtime state Config keys: `SERVER_MAP_MESSAGE_ID_*`,
  `SERVER_MAP_LAST_RUN_AT`

Who We Are:

* Feature Toggle: `ClusterRoleMap`
* ENV: `WHO_WE_ARE_CHANNEL_ID`
* Config key: `ROLEMAP_TAB`
* Required row concepts: category, role ID, role name, role description/usage

Guides help index:

* Feature Toggle: `GUIDES_HELP_INDEX_ENABLED`
* Config keys: `GUIDES_HELP_INDEX_SOURCE_CATEGORY_ID`,
  `GUIDES_HELP_INDEX_TARGET_CHANNEL_ID`, `GUIDES_HELP_INDEX_REFRESH_DAYS`,
  blacklist keys

Permissions UI:

* ENV: `PERMS_BLACKLIST_CHANNEL_IDS`
* ENV: `PERMS_BLACKLIST_CATEGORY_IDS`

## Healthy Behavior

* Server map edits existing map messages when possible.
* Who We Are deletes/rebuilds old generated posts instead of duplicating the map.
* The role map uses live Discord role membership and sheet-provided descriptions.
* Guides help index updates the target post only when the source forums changed.
* Permissions UI excludes blacklisted channels/categories.

## Debugging Checklist

If `!servermap refresh` fails:

* Confirm `SERVER_MAP` is enabled.
* Confirm `SERVER_MAP_CHANNEL_ID`.
* Check bot can read channels/categories and send embeds.
* Check runtime Config message IDs if edits fail.

If `!whoweare` looks wrong:

* Check `ROLEMAP_TAB`.
* Confirm role IDs still exist on the server.
* Check category ordering and usage text in the sheet.
* Confirm `WHO_WE_ARE_CHANNEL_ID` can be a channel or thread target.

If `!perm` shows too much:

* Check blacklist ENV values.
* Confirm category blacklist includes child channels.
* Use a small test category before broad permission edits.
