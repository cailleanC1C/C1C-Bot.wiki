# Admin Guide 3. Recruitment Tools

Recruitment tools help staff compare recruits against live clan availability,
post welcome copy, and send recruiter summaries. They sit between the ticket
flows and the placement/reservation system.

## What This System Owns

* Recruiter-facing clan match panel: `!clanmatch`
* Member-facing clan search panel: `!clansearch`
* Legacy welcome embeds: `!welcome <clan> [@member] [note]`
* Welcome template cache refresh: `!welcome-refresh`
* Daily Recruiter Update: scheduled report plus `!report recruiters`
* Manual open spot correction: `!setopenspots`
* Shared recruitment sheet cache: clans, templates, clan tags, reports

## Key Modules

| Area | Code owner |
| --- | --- |
| Recruiter panel | `cogs/recruitment_recruiter.py`, `modules/recruitment/views/` |
| Member clan search | `cogs/recruitment_member.py`, `modules/recruitment/views/` |
| Welcome templates | `cogs/recruitment_welcome.py`, `modules/recruitment/welcome.py` |
| Open spot correction | `cogs/recruitment_open_spots.py`, `modules/recruitment/availability.py` |
| Daily Recruiter Update | `cogs/recruitment_reporting.py`, `modules/recruitment/reporting/` |
| Sheet access | `shared/sheets/recruitment.py`, `shared/sheets/async_facade.py` |

## Admin Commands

| Command | Who uses it | Purpose |
| --- | --- | --- |
| `!clanmatch` | Recruiter/staff | Opens the recruiter matching panel. |
| `!clansearch` | Member/user | Opens the member clan search panel. |
| `!welcome <clan> [@member] [note]` | Recruiter/staff | Posts configured welcome copy for an accepted player. |
| `!welcome-refresh` | Admin | Reloads welcome template data after sheet edits. |
| `!report recruiters` | Admin | Manually posts the Daily Recruiter Update. |
| `!setopenspots <clan> <count>` | Ops/admin | Corrects manual open spots and recomputes derived availability. |
| `!refresh clansinfo` / `!ops refresh clansinfo` | Staff/admin | Refreshes clan roster cache after sheet edits. |

## Sheet Contract

Recruitment data comes from `RECRUITMENT_SHEET_ID`. The exact tab names should
come from the Recruitment Config tab.

Important Config keys:

* `CLANS_TAB`
* `WELCOME_TEMPLATES_TAB`
* `FEATURE_TOGGLES_TAB`
* `REPORTS_TAB`
* `RESERVATIONS_TAB`
* `ROLEMAP_TAB`

The clan roster tab is the core source for clan tags, bracket, open spots, clan
description, and search criteria. Reservation-aware availability writes derived
values back to the same row, so manual seat corrections and reservations must
use the existing helpers instead of editing random cells.

## Feature Toggles

Common toggles checked by recruitment flows:

| Toggle | Effect |
| --- | --- |
| `recruiter_panel` | Enables `!clanmatch`. |
| `member_panel` | Enables `!clansearch`. |
| `recruitment_welcome` | Enables welcome template posting. |
| `recruitment_reports` | Enables scheduled/manual recruiter reports. |
| `placement_reservations` / `feature_reservations` | Enables reservation-aware placement paths. |

## Healthy Behavior

* `!clanmatch` and `!clansearch` edit existing panel messages instead of
  spamming new messages.
* Filter changes update the result embed in place.
* Empty results show a calm "no matching clans" state.
* `!welcome` reads the active welcome template row and posts an embed.
* Daily Recruiter Update posts to the configured destination and logs the result.
* Open spot corrections recompute derived availability immediately.

## Debugging Checklist

If `!clanmatch` or `!clansearch` fails:

* Confirm the feature toggle is enabled.
* Confirm the invoking user has the required role.
* Run `!refresh clansinfo` after sheet edits.
* Check that the clan roster headers still match the expected names.
* Check that the panel channel/thread allows embeds and component interactions.

If `!welcome` fails:

* Run `!welcome-refresh`.
* Check `WELCOME_TEMPLATES_TAB`.
* Confirm the clan tag exists and the template row is active.
* Check target channel permissions if the template routes to another channel.

If reports fail:

* Check `REPORTS_TAB`.
* Check `REPORT_RECRUITERS_DEST_ID`.
* Confirm `recruitment_reports` is enabled.
* Look for structured `[report] recruiters` log output.
