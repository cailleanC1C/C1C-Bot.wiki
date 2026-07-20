# Admin Guide 8. CoreOps (Admin Commands)

CoreOps is the operational command layer. Use it to confirm the bot is alive,
inspect config, refresh caches, reload settings, and diagnose sheet/runtime
state without touching code.

## What This System Owns

* health and watchdog diagnostics
* cache refresh commands
* config snapshots
* environment overview embeds
* sheet checks
* dynamic help metadata
* command aliases and RBAC display

## Key Modules

| Area | Code owner |
| --- | --- |
| CoreOps package | `packages/c1c-coreops/src/c1c_coreops/` |
| Runtime loader/scheduler | `modules/common/runtime.py` |
| Config registry | `shared/config.py`, `modules/coreops/cmd_cfg.py` |
| Help rendering | `packages/c1c-coreops/src/c1c_coreops/help.py` |
| Reload helper | `packages/c1c-coreops/src/c1c_coreops/commands/reload.py` |

## Commands

| Command | Purpose |
| --- | --- |
| `!health` / `!ops health` | Shows runtime, Discord, Sheets, and watchdog health. |
| `!digest` / `!ops digest` | Posts ops digest with cache age, next run, retries, actor. |
| `!config` / `!ops config` | Shows live config snapshot. |
| `!cfg [KEY]` | Shows one merged config key and source context. |
| `!env` | Four-page env/config overview. |
| `!checksheet [--debug]` | Validates sheet tabs, ranges, headers, and sample rows. |
| `!reload [--reboot]` | Reloads config/caches and optionally restarts the runtime. |
| `!refresh [bucket]` | Refreshes one cache bucket. |
| `!refresh all` | Refreshes all registered cache buckets. |
| `!helpseed` | Seeds or checks help metadata. |
| `@Bot help` | User-facing dynamic help route. |
| `@Bot ping` / `!ping` | Basic liveness check. |

## Reload vs Refresh

| Action | Use when |
| --- | --- |
| `!refresh <bucket>` | Data rows changed but tab/config names did not. |
| `!refresh all` | Several sheet-backed datasets changed. |
| `!reload` | Config values, feature toggles, or sheet routing changed. |
| `!reload --reboot` | Runtime needs to re-register views/listeners or recover after a bad state. |

## Command Alias Policy

CoreOps supports both `!ops ...` commands and a limited set of direct bang
aliases. Admin-only bare aliases are intentionally controlled so user/staff help
does not show commands they cannot run.

Important rule: when the help output looks wrong, check command metadata and
RBAC first before changing the help renderer.

## Healthy Behavior

* `!health` shows ready runtime, Discord connected, Sheets available.
* `!digest` shows recent cache refreshes and retry counts.
* `!env` groups channels, roles, sheets, and warnings.
* `!cfg KEY` shows whether a value came from ENV, Recruitment Config,
  Onboarding Config, or Milestones Config.
* `!checksheet --debug` gives enough context to find a broken tab/header without
  exposing secrets.

## Debugging Checklist

If CoreOps commands do not load:

* Check startup/import errors.
* Check `packages/c1c-coreops` packaging.
* Check command metadata guardrails.
* Check RBAC role IDs.

If refreshes fail:

* Check `GSPREAD_CREDENTIALS`.
* Check the relevant `*_SHEET_ID`.
* Check Config tab names.
* Check Google Sheets quota/rate-limit logs.

If help output is wrong:

* Check command metadata.
* Check role tiers and function groups.
* Confirm only Woadkeeper is responding to `!help`.
