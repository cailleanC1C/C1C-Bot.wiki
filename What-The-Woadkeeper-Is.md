**The Woadkeeper** is the unified Discord bot that powers the entire member-handling ecosystem of your cluster. It combines everything that used to live in separate bots — welcome flows, matchmaker logic, recruitment utilities, clan placement tools, shard tracking, and admin ops — into one coherent system.

This is not just “a bot.”
It’s the operational backbone of your whole community.

Based on the full audit, Woadkeeper provides systems across four major domains:

##  **1. Welcome & Onboarding System**
Handles:
* Automated ticket recognition from Ticket Tool
* Welcome questions
* Dialog panels
* Summary embeds
* Reminders & auto-close
* Welcome ticket logging
* Reservation integration for clan seats

Everything in this system is flow-based, feature-flag controlled, and driven by the onboarding sheet’s questions and schema.


### **2. Promo / Move / Leadership Ticket System**
Covers:
* Clan move requests
* Promotions
* Leadership-initiated transfers
* Returning players (R-flow)
* Clan selection logic
* Summary embed handling
* Promo ticket sheet logging
* Closure & thread renaming rules

The behavior mirrors the welcome system but uses a separate watcher, markers, and question schema.


### **3. Recruitment, Placement & Reservations System**
Includes:
* Recruiter tools (`!clansearch`, `!clan`, `!clanmatch`)
* Daily Recruiter Update
* Cached clan templates
* Recruitment feature toggles
* Seat reservations (`!reserve`, `!reservations`)
* Reservation reminders and auto-release cronjobs

This entire domain is powered by the recruitment sheet, reservations sheet, and placement modules.


### **4. Community Systems (Shard Tracker, Clan Profiles, Panels)**
Includes:
* Community-facing shard mercy tracker
* Shard panel and stash updating
* Clan profile cards (crest toggle)
* Member-facing clan search
* Server map and “Who We Are” roster

These features primarily serve regular members and community visibility.


### **5. CoreOps & Infrastructure (The Bot’s Skeleton)**
Handles:
* Health checks
* Environment snapshots
* Sheet integrity checks
* Cache refreshes
* Reload operations
* Watchdog & keepalive
* Scheduled jobs (cron-like)
* Persistent view registration
* Permission syncing
* Cleanup jobs

This is the invisible engine that keeps the bot stable, responsive, and operational across thousands of interactions.


### **The Entrypoint: app.py**
All cogs and systems load through `app.py`, which:
* Builds the bot
* Applies mention routing
* Loads extensions
* Starts schedulers
* Mounts permission watchers
* Registers persistent views
* Initiates cache preloading

***

# **Summary**

If you’re an admin, you can think of Woadkeeper as:
* **Your greeter** (welcome tickets)
* **Your receptionist** (promo/move tickets)
* **Your HR system** (recruitment + placement + reservations)
* **Your librarian** (clan profiles, search panels)
* **Your archivist** (ticket logs, reports, sheet sync)
* **Your housekeeper** (cleanup, permission sync, keepalive)
* **Your system administrator** (CoreOps health/config/refresh/reload)

Every part of the bot falls into one of these domains.
This section is intentionally descriptive — no action items yet.