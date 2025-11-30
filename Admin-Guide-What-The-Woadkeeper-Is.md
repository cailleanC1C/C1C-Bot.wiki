## **What The Woadkeeper Is**
**The Woadkeeper** is the unified Discord bot that powers the entire member-handling ecosystem of the C1C cluster.
It combines everything that used to live in separate bots — welcome flows, matchmaker logic, recruitment utilities, clan placement tools, shard tracking, and operational utilities — into one coherent system.
This is not just “a bot.”
It’s the operational backbone of your whole community.
Based on the full technical audit, The Woadkeeper consists of five major functional domains:
## **1. Welcome & Onboarding System**
Handles:
* Automated ticket recognition from Ticket Tool
* Welcome/questions dialog
* Rolling question UI (buttons, selects, modals)
* Summary embeds
* Reminders & auto-close
* Welcome ticket logging
* Reservation integration for clan seats
Everything in this system is flow-based, feature-flag controlled, and driven by the onboarding sheet’s questions and schema.
## **2. Promo / Move / Leadership Ticket System**
Covers:
* Clan move requests
* Promotions
* Leadership-initiated transfers
* Returning players (R-flow)
* Clan selection logic
* Summary embed handling
* Promo ticket sheet logging
* Thread closure & renaming rules
This system mirrors the onboarding pipeline but uses a dedicated watcher, flow markers, and question schema.
## **3. Recruitment, Placement & Reservations System**
Includes:
* Recruiter tools (search, clan panel, clan tags)
* Daily Recruiter Update report
* Cached welcome templates
* Clan placement helpers
* Seat reservation handling
* Reservation reminders and auto-release jobs
Powered by recruitment sheets, placement modules, and reservations tab logic.
## **4. Community Systems (Shard Tracker, Clan Profiles, Panels)**
Covers all member-facing utilities:
* Shard mercy tracking
* Shard reports
* Clan profile cards
* Server Map
* “Who We Are” roster posts
* Various community-visible panels and tools
These systems provide visibility, progress tracking, and cluster identity.
## **5. CoreOps & Infrastructure (The Bot’s Skeleton)**
This backbone ensures Woadkeeper stays stable:
* Health checks
* Runtime cache refreshes
* Sheet integrity checks
* Scheduler loops
* Permission watchers
* Cleanup jobs
* Keepalive pings
* Persistent view registration
This is the invisible engine that powers all other systems.
## **The Entrypoint: app.py**
The bot loads all modules, registers handlers, mounts persistent views, starts scheduler tasks, and runs its boot-strapping logic here.
## **Summary**
If you’re an admin, think of The Woadkeeper as:
* **Your greeter** (welcome tickets)
* **Your receptionist** (promo/move tickets)
* **Your HR system** (recruitment + placement + reservations)
* **Your librarian** (clan profiles, search panels)
* **Your archivist** (ticket logs, reports)
* **Your housekeeper** (cleanup, permissions)
* **Your IT department** (CoreOps health/reload/refresh)
This page is the overview.
The following pages break each system down in detail.



