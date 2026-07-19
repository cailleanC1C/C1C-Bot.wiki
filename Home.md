# C1C Woadkeeper Wiki

This wiki is the admin-facing map for **The Woadkeeper**, the C1C Discord bot.
It is meant for the person operating the bot when something has to be changed,
checked, deployed, or debugged.

The repo contains deeper engineering docs under `docs/`. The wiki is the
practical layer: what each subsystem does, what admins touch, which commands
matter, and where to look first when the bot behaves oddly.

## Start Here

If you are trying to understand the bot, read in this order:

1. [[Admin Guide Overview]]
2. [[Admin Guide 10. Config (ENV & Sheets)]]
3. [[Admin Guide 8. CoreOps (Admin Commands)]]
4. The subsystem page for the thing that is broken
5. [[Admin Guide Troubleshooting Table]]

## Admin Rules That Matter

These are the rules that prevent most accidental breakage:

* **Do not casually rename sheet tabs or headers.** Most feature code resolves
  tabs through a Config tab and resolves columns by expected headers.
* **Do not hard-code sheet schema in new PRs.** New tab names, public text, and
  header mappings belong in sheet Config or existing schema helpers.
* **After sheet/config changes, reload before testing.** Use `!reload`,
  `!refresh all`, or the narrower refresh command listed on the subsystem page.
* **Keep Discord permissions boring.** Missing `Send Messages`, `Embed Links`,
  `Manage Threads`, `Read Message History`, or interaction permissions can look
  like code bugs.
* **Treat GitHub PRs and sheet edits as separate work.** Code changes go through
  PRs. Sheet/config/data changes are operator work and should be checked
  directly.

## Main Systems

| Area | Wiki page |
| --- | --- |
| Runtime and architecture | [[Admin Guide Overview]] |
| Welcome tickets | [[Admin Guide 1. Welcome & Onboarding System]] |
| Promo, move, leadership tickets | [[Admin Guide 2. Promo, Move & Leadership System]] |
| Recruiter tools and reports | [[Admin Guide 3. Recruitment Tools]] |
| Reservations and final placement | [[Admin Guide 4. Placement & Reservations]] |
| Clan search, profiles, and ads | [[Admin Guide 5. Clan Search & Profiles]] |
| Shard and mercy tracker | [[Admin Guide 6. Shard System]] |
| Server map, roles, guide index | [[Admin Guide 7. Server Map & Who-We-Are]] |
| CoreOps commands | [[Admin Guide 8. CoreOps (Admin Commands)]] |
| Watchers and schedulers | [[Admin Guide 9. Ops Watchers & Schedulers]] |
| Config, ENV, Sheets | [[Admin Guide 10. Config (ENV & Sheets)]] |
| Community events and guide systems | [[Admin Guide 11. Community Features & Events]] |
| Symptom lookup | [[Admin Guide Troubleshooting Table]] |

## Day-to-Day Admin Loop

1. Confirm the bot is alive with `!health` or `!ops health`.
2. If data changed in Sheets, run the relevant refresh or `!refresh all`.
3. If Config changed, run `!reload` and check `!cfg <KEY>`.
4. If a watcher should have reacted and did not, check channel ID, feature
   toggle, thread naming, and bot permissions before changing code.
5. If CI or guardrails fail on a PR, fix the failure in a follow-up PR instead
   of weakening the guardrail unless the rule is truly wrong.
