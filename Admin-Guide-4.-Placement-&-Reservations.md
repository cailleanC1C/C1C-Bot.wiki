# Admin Guide 4. Placement & Reservations

Placement is the system that turns a recruitment decision into sheet state,
thread names, and clan availability math. Reservations are temporary holds on a
clan spot before the ticket is finally closed.

## What This System Owns

* `!reserve` workflows inside ticket threads
* `!reservations` lookup and audit output
* reservation release/extend flows
* auto-release of stale reservations
* before/after clan math in placement logs
* final placement helper commands such as `!finishplacement`
* availability recompute for `AF`, `AH`, and `AI` style derived columns

## Key Modules

| Area | Code owner |
| --- | --- |
| Reservation commands | `modules/placement/reservations.py` |
| Reservation jobs | `modules/placement/reservation_jobs.py` |
| Availability math | `modules/recruitment/availability.py` |
| Welcome close reconciliation | `modules/onboarding/watcher_welcome.py` |
| Promo close reconciliation | `modules/onboarding/watcher_promo.py` |
| Finish placement helper | `modules/onboarding/cmd_finishplacement.py` |
| Reservation sheet adapter | `shared/sheets/reservations.py` |

## Commands

| Command | Purpose |
| --- | --- |
| `!reserve <clan>` | Create a hold for a recruit in the current ticket thread. |
| `!reserve release ...` | Release an active hold and recompute availability. |
| `!reserve extend ...` | Extend an active hold. |
| `!reservations [clan]` | Inspect active holds and reservation state. |
| `!finishplacement ...` | Finalize a placement when the normal close flow needs help. |
| `!ticketbackfill ...` | Admin backfill helper for ticket metadata. |

## Sheet Contract

Reservation state is stored in the configured `RESERVATIONS_TAB`.

Common required fields:

* `thread_id`
* `ticket_user_id`
* `recruiter_id`
* `clan_tag`
* `reserved_until`
* `created_at`
* `status`
* `notes`
* `username_snapshot`

Clan availability comes from the recruitment clan roster. The important idea is:

| Value | Meaning |
| --- | --- |
| manual open spots | Human-maintained capacity. |
| active reservations | Holds currently blocking spots. |
| derived availability | Open spots after active reservations. |
| reservation summary | Human-readable list of who is holding spots. |

Do not bypass the reservation helpers by editing derived availability cells
manually. Manual corrections should use `!setopenspots` or a deliberate sheet
edit followed by recompute/refresh.

## Thread Naming Rules

Thread names are part of the placement contract.

Expected patterns include:

* `W####-username` for normal welcome tickets
* `RES-W####-username-TAG` or similar reserved state while a hold is active
* `Closed-W####-username-TAG` after final placement
* `Closed-W####-username-NONE` if no clan is assigned

Promo tickets follow the promo code prefix rules described in
[[Admin Guide 2. Promo, Move & Leadership System]].

## Healthy Behavior

* Creating a reservation updates the ledger and recomputes availability
  immediately.
* Releasing or expiring a reservation restores availability.
* Closing a ticket consumes or releases the hold depending on final clan.
* The placement log shows before/after values so staff can audit the math.
* Auto-release jobs rename stale reserved welcome threads back to neutral ticket
  names.

## Debugging Checklist

If `!reserve` fails:

* Confirm the command is run in a supported ticket/control channel.
* Confirm the user has recruiter/staff access.
* Confirm `placement_reservations` or `feature_reservations` is enabled.
* Confirm the clan tag exists in the clan roster.
* Check bot permissions for thread rename and posting.

If sheet math is wrong:

* Inspect the reservation row status.
* Recompute availability for the affected clan.
* Check whether manual open spots were edited outside the helper.
* Confirm active holds are not duplicated.

If final placement fails:

* Check the thread name pattern.
* Check whether the close flow had both tags available.
* `NONE` should be accepted for no-clan outcomes.
* Use `!finishplacement` only as a controlled repair path.
