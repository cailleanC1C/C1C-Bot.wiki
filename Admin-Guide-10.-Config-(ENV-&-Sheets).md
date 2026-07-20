# Admin Guide 10. Config (ENV & Sheets)

Config is the highest-risk part of Woadkeeper. Most features depend on a mix of
environment variables, sheet Config rows, Feature Toggles, and strict worksheet
headers.

## Golden Rule

Do not hard-code tab names, public copy, or sheet headers in feature code unless
there is already an established local constant for that exact schema. The normal
pattern is:

1. ENV points to the workbook.
2. Config tab points to feature tabs and channel/thread IDs.
3. Feature Toggles enable or disable the feature.
4. Code resolves columns by header names or existing aliases.

## Config Sources

| Source | Used for |
| --- | --- |
| ENV variables | Secrets, workbook IDs, role/channel IDs that must exist before Sheets are available. |
| Recruitment Config tab | Recruitment, reports, role maps, housekeeping, many community feature settings. |
| Onboarding Config tab | Welcome/promo tabs, question schemas, ticket logging. |
| Milestones Config tab | Shards, fusion/titan, reset reminders, progress guides. |
| Leagues Config tab | League ranges, approval state tab, posting configuration. |
| Feature Toggles tab | Runtime gates for watchers, panels, reports, schedulers. |

## Required Startup ENV

| Key | Purpose |
| --- | --- |
| `DISCORD_TOKEN` | Discord bot token. |
| `GSPREAD_CREDENTIALS` | Google service account JSON. |
| `RECRUITMENT_SHEET_ID` | Main recruitment workbook. |

Other important workbook IDs:

* `ONBOARDING_SHEET_ID`
* `MILESTONES_SHEET_ID`
* `LEAGUES_SHEET_ID`
* `ACHIEVEMENTS_SHEET_ID`

## Common Role and Channel ENV

| Key | Purpose |
| --- | --- |
| `ADMIN_ROLE_IDS` | Admin command access. |
| `STAFF_ROLE_IDS` | Staff command access. |
| `RECRUITER_ROLE_IDS` | Recruiter tools. |
| `WELCOME_CHANNEL_ID` | Welcome ticket parent channel. |
| `PROMO_CHANNEL_ID` | Promo ticket parent channel. |
| `TICKET_TOOL_BOT_ID` | Ticket Tool author validation. |
| `RECRUITERS_CHANNEL_ID` / `RECRUITERS_THREAD_ID` | Recruitment notifications. |
| `LOG_CHANNEL_ID` / `LOGGING_CHANNEL_ID` | Runtime/logging destinations. |
| `WHO_WE_ARE_CHANNEL_ID` | Who We Are role map destination. |
| `SERVER_MAP_CHANNEL_ID` | Server map destination. |

## Sheet Config Rules

* Config tabs must have `Key` and `Value` columns.
* Tab names should be values in Config, not code literals.
* Header names must stay stable unless code is updated to understand aliases.
* Avoid merged cells in any bot-read or bot-written tab.
* Bot-written ID/status columns must not be manually cleared unless the related
  message/state is intentionally being reset.

## After Changing Config

| Change type | Action |
| --- | --- |
| Feature Toggle | Run `!reload`, then check `!cfg <toggle>`. |
| Sheet data row | Run the feature-specific refresh or `!refresh all`. |
| Tab name Config value | Run `!reload`, then run `!checksheet`. |
| ENV variable | Redeploy/restart, then check `!env`. |
| Discord role/channel permissions | Test with the smallest affected command first. |

## What Not To Delegate To Codex

Code PRs may add support for new Config keys or headers, but Codex should not be
asked to directly edit live Google Sheets. Sheet changes should be done by the
operator with the bot/repo instructions open.

## Debugging Checklist

If a feature suddenly stops:

* Check whether a tab/header was renamed.
* Check whether the Feature Toggle row is missing, misspelled, or disabled.
* Check whether ENV points at the expected workbook.
* Run `!cfg <KEY>` for the suspected key.
* Run `!checksheet --debug` if a sheet adapter complains.
* Check Google Sheets quota/rate-limit logs if several features fail together.
