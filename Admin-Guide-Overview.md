# **Admin Guide - Overview**
This section provides a high-level but **fully technical** map of what Woadkeeper is, how it’s structured internally, and how its subsystems fit together.
Everything else in the Admin Guide builds on this page.

Admins should read this page when:
* The bot behaves oddly
* A subsystem is not triggering
* You need to identify where a flow lives in the repo
* You want to know which watcher, controller, UI, or sheet is responsible for which action

# **1. What Woadkeeper Is (Admin-Level Definition)**
Woadkeeper is a **multi-module Discord service** composed of:
* **Onboarding Systems**
  (Welcome + Promo + Leadership Move)
* **Recruitment Systems**
  (Clan templates, recruiter tools, reports)
* **Placement & Reservation Systems**
  (Clan seat tracking, reminders, auto-release)
* **Shard & Community Systems**
  (Shard mercy tracker, shard panels, clan profile cards)
* **Server Map / Who-We-Are Systems**
  (Cluster visibility utilities)
* **CoreOps**
  (health checks, reloads, cache refresh, sheet integrity)
* **Ops Watchers & Schedulers**
  (permissions sync, cleanup, keepalive, background jobs)

These subsystems combine into a single bot runtime but remain architecturally distinct.

# **2. Runtime Architecture (High-Level)**
Below is the **flow diagram** showing how Woadkeeper operates once running:

```
                  ┌─────────────────────┐
                  │  Discord Events     │
                  └──────────┬──────────┘
                             │
                             ▼
          ┌────────────────────────────────────┐
          │            Watchers                │
          │ (welcome, promo, permissions, etc)│
          └──────────┬──────────┬─────────────┘
                     │          │
                     │          └──────────────► Schedulers (cron jobs)
                     │
                     ▼
        ┌─────────────────────────┐
        │    Flow Router          │
        │ (welcome/promo logic)   │
        └─────────────┬──────────┘
                      │
                      ▼
     ┌───────────────────────────────────────────┐
     │            Controllers                    │
     │ (welcome, promo, shard, recruitment, etc.)│
     └──────────────┬──────────────┬────────────┘
                    │              │
                    ▼              ▼
         ┌─────────────────┐    ┌───────────────────┐
         │     UI Layer    │    │   Commands (cogs) │
         │(views, modals,  │    │ (admin/staff/user)│
         │ buttons, embeds)│    └─────────┬─────────┘
         └──────────┬──────┘              │
                    ▼                     ▼
         ┌──────────────────────────────┐
         │   Session Store (in-memory) │
         └──────────┬──────────────────┘
                    ▼
      ┌────────────────────────────────────────┐
      │   Sheet Integration (read/write)       │
      │ Recruitment | Onboarding | Reservations│
      └────────────────────────────────────────┘
```

This model repeats across ALL subsystems.

# **3. Internal Architecture (Module-Level Overview)**
The following is a precise module breakdown.
You do **not** need to memorize it, but it is essential when debugging.

```
app.py
 ├─ Loads all cogs
 ├─ Registers persistent views
 ├─ Starts scheduler tasks
 ├─ Applies permission watchers
 ├─ Boots shard/community systems
 └─ Mounts all subsystems under the bot
```

### **Onboarding (Welcome & Promo)**

```
modules/onboarding/
 ├─ controllers/
 │   ├─ welcome_controller.py
 │   └─ promo_controller.py
 ├─ watcher_welcome.py
 ├─ watcher_promo.py
 ├─ welcome_flow.py
 ├─ session_store.py
 └─ ui/
     ├─ panels.py
     ├─ summary_embed.py
     ├─ summary_retry.py
     ├─ select_renderer.py
     ├─ modal_renderer.py
     └─ panel_message_manager.py
```

### **Recruitment**

```
modules/recruitment/
 ├─ welcome.py (templated welcomes)
 ├─ summary_embed.py
 ├─ summary_map.py
 └─ reporting/
      └─ daily_recruiter_update.py
```

### **Placement & Reservations**

```
modules/placement/
 ├─ reservation_jobs.py
 └─ seat handling helpers
```

### **Community**

```
modules/community/
 ├─ shard_tracker/
 │   ├─ mercy_tracker.py
 │   ├─ stash.py
 │   ├─ reports.py
 │   └─ views.py
 ├─ fusion/
 ├─ reset_reminders/
 ├─ progress_guides/
 └─ leagues/
```

### **Ops**

```
modules/ops/
 ├─ watchers_permissions.py
 ├─ cleanup_watcher.py
 └─ server_map*.py
```

### **CoreOps**

```
cogs/coreops.py (admin commands)
cogs/app_admin.py (server map, who-we-are)
```

Each subsystem gets its own detailed page in this guide.

# **4. Admin Responsibilities (At a Glance)**
Admins primarily interact with:
### **ENV configuration**
Channel IDs, feature flags, bot permissions, Sheet IDs.
### **Sheet structure**
Recruitment sheet
Onboarding sheet
Reservations sheet
Shard sheet (if present)
### **Commands**
Diagnostic commands, report commands, reloads.
### **Watcher behavior**
Ensuring the correct flows trigger.
### **Debugging**
Logs, fallbacks, config mismatches, permission errors.

# **5. Global Debugging Principles**
Across all subsystems, Woadkeeper fails in predictable categories:
### **1) ENV mismatches**
* Wrong channel ID
* Wrong Ticket Tool bot ID
* Wrong Sheet ID
### **2) Sheet structure issues**
* Renamed tabs
* Renamed columns
* Merged cells
* Missing values
* Toggles off
### **3) Permissions**
* Bot can’t post, embed, rename threads, or view channels.
### **4) Watcher inactivity**
* Feature toggles off
* Parent channel mismatch
* Name pattern mismatch
### **5) UI failures**
* User deleted panel message
* Bot lost persistent views
* Discord component outage
### **6) Scheduler failures**
* Cleanup not running
* Reservations not updating
* Keepalive not pinging
These categories apply to **all subsystems** and form the basis of your troubleshooting.
Use [[Admin Guide Troubleshooting Table]] for the symptom lookup.

# **6. Navigation**
See the subsystem pages for full architecture and debugging:
* **Welcome & Onboarding System**
* **Promo, Move & Leadership System**
* **Recruitment Tools**
* **Placement & Reservations**
* **Clan Search & Profiles**
* **Shard System**
* **Server Map & Who-We-Are**
* **CoreOps (Admin Commands)**
* **Ops Watchers & Schedulers**
* **Config (ENV & Sheets)**
* **Community Features & Events**
* **Troubleshooting Table**
