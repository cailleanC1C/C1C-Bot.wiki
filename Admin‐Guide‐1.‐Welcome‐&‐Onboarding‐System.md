**1. Welcome & Onboarding System (Admin Guide)**
This subsystem handles **brand-new members** entering the cluster via a Welcome Ticket.
It is driven by:
* **Ticket Tool thread creation**
* **Watchers in `watcher_welcome.py`**
* **Onboarding question schemas in Sheets**
* **The internal dialog engine**
* **Summary + logging pipeline**
* **Reservation integration**
Admins only touch this system when **something breaks**.
This page explains how it works internally and where to look.
# **1. Overview (Internal Mechanic Summary)**
The Welcome System consists of these components:
```
Ticket Tool → WelcomeWatcher → Flow Router → WelcomeController 
                                      → UI Layer → Session Store 
                                      → Summary Builder → Sheet Logger → Reservations
```
### **Key modules:**
* `modules/onboarding/watcher_welcome.py`
* `modules/onboarding/controllers/welcome_controller.py`
* `modules/onboarding/session_store.py`
* `modules/onboarding/welcome_flow.py`
* `modules/onboarding/ui/*`
* `shared.sheets.onboarding_questions`
* Reservation handling in `modules/placement/reservation_jobs.py`
### **If ANY of the following are wrong, the flow breaks:**
* Wrong **ENV IDs**
* Wrong **Sheet IDs**
* Wrong **sheet tab names/columns**
* Wrong **Ticket Tool bot ID**
* Wrong **channel permissions**
* Wrong **feature toggles**
* Incorrect **thread naming pattern**
This system is extremely sensitive to config consistency.
# **2. Architecture Diagram (Flow-Level)**
```
[1] Discord: Ticket Tool Thread Created
        │
        ▼
[2] WelcomeWatcher (watcher_welcome.py)
        │  Checks:
        │  - parent channel == WELCOME_CHANNEL_ID
        │  - author == TICKET_TOOL_BOT_ID
        │  - toggles: welcome_dialog, recruitment_welcome
        ▼
[3] Panel Injection
        │  Posts onboarding panel with "Open Questions"
        ▼
[4] Onboarding Flow Router (welcome_flow.py)
        │  Determines: welcome / promo
        ▼
[5] WelcomeController
        │  Loads question schema from sheet
        │  Manages dialog logic
        ▼
[6] UI Layer (buttons, modals, selects)
        │  Handles user inputs
        ▼
[7] Session Store
        │  In-memory tracking of answers + steps
        ▼
[8] Summary Builder
        │  Builds embed from user answers
        ▼
[9] Sheet Logger
        │  Writes row to WELCOME_TICKETS_TAB
        ▼
[10] Reservation Sync (optional)
        │  Updates ledger + triggers reminder/auto-release jobs
```
---
# **3. Architecture Diagram (Module-Level)**
```
modules/onboarding/
 ├─ watcher_welcome.py         (thread detection, reminders, closure)
 ├─ welcome_flow.py            (flow resolution)
 ├─ session_store.py           (in-memory sessions)
 ├─ controllers/
 │    └─ welcome_controller.py (dialog logic, validation)
 └─ ui/
      ├─ panels.py            (Open Questions panel)
      ├─ modal_renderer.py    (text inputs)
      ├─ select_renderer.py   (dropdowns)
      ├─ summary_embed.py     (summary generation)
      └─ summary_retry.py     (fallback summary)
```
---
# **4. Internal Workflow (Step-by-Step)**
## **4.1 Thread Creation**
* Ticket Tool opens a thread in `WELCOME_CHANNEL_ID`
* The watcher checks:
  * Channel ID
  * Ticket Tool bot ID
  * Feature toggles from Recruitment sheet
  * Whether the flow is allowed
**If detection fails → nothing else runs.**
---
## **4.2 Panel Injection**
The watcher posts:
* A panel message
* A persistent view with:
  * “Open Questions” button
  * Resume / Restart buttons (if session was saved)
**Dependencies:**
* Bot must have `Send Messages`, `Embed Links`, `Use External Emojis`, `Add Reactions`, `Manage Threads`.
**If panel missing:**
Check ENVs, toggles, permissions, or if the panel message was deleted.
## **4.3 Question Loading**
From the **Onboarding Sheet**:
* The tab containing questions must exist
* Columns must match expected structure
* Question IDs must not be renamed
* Required fields must be valid
**If wrong:**
The dialog loads empty or breaks.
## **4.4 Dialog Execution**
The controller manages:
* Step index
* Required checks
* UI displays (selects, modals, buttons)
* Navigation (Back/Next)
Session data is stored in memory **per-thread**, not per-user.
**If dialog breaks mid-way:**
* Check runtime logs
* Check if message was deleted
* Check if persistent views failed during startup
* Check Discord component outage
## **4.5 Summary Generation**
When the last question is complete:
* Summary embed is assembled from `summary_embed.py`
* Bot attempts to post into the thread
* Controller calls watcher to log ticket data
**If summary fails:**
* Fallback message appears
* Includes **Retry Summary** button
* Pulls answers from session or sheet
**If fallback also fails:**
* EMBED permission missing
* Thread permissions broken
* Session expired unexpectedly
## **4.6 Logging to Sheets**
Welcome rows are written into:
**Onboarding Sheet → WELCOME_TICKETS_TAB**
Fields typically include:
* User ID
* Thread ID
* Answers
* Status
* Timestamp metadata
* Reservation info
**If log missing:**
* Check sheet ID in ENV
* Check tab names
* Check duplicate header rows
* Check for merged cells
* Check service account permissions
## **4.7 Reservation Integration (Optional)**
If your cluster uses seat reservations:
* When welcome closes, watcher updates Reservation Ledger
* Reservation jobs handle:
  * Expiry
  * Reminder messages
  * Auto-release
**If reservations fail:**
Wrong:
* ENV IDs for recruiter channels
* Toggle keys
* Reservation sheet columns
* Thread naming (critical)
## **4.8 Reminders & Auto-Close**
The watcher schedules reminders:
* Early inactivity reminder
* Late inactivity reminder
* Auto-close (normally at ~36h)
Closure triggers:
* Thread archived
* Thread locked
* Thread renamed
* Reservations updated
* Logging finalized
If reminders never fire → scheduler failed.
# **5. ENV Requirements for Welcome System**
Admins MUST check:
```
WELCOME_CHANNEL_ID
ONBOARDING_SHEET_ID
TICKET_TOOL_BOT_ID
RECRUITMENT_SHEET_ID
RESERVATION_SHEET_ID (if used)
```
If ANY of these are mismatched → the flow does not trigger or logs incorrectly
# **6. Required Sheet Tabs + Column Sensitivity**
### **Onboarding Sheet must contain:**
* **Questions tab** (name must match config)
* **WELCOME_TICKETS_TAB**
* **PROMO_TICKETS_TAB** (not used here but required globally)
* **Onboarding Sessions tab** (schema used internally)
**Columns must NOT be renamed.**
Merged cells will break the writer.
# **7. Commands Related to This System**
Admins/staff may use:
### **Admin**
* `!reload` - refresh sheet caches
* `!reload --reboot` - restart bot, re-register persistent views
### **Staff/Recruiters**
* Retry Summary Button (not a command, but important)
* Close ticket → triggers watcher
This subsystem does **not** expose dedicated welcome commands outside recruitment templates.
# **8. Debugging Checklist**
### **1) Panel missing**
* Correct channel?
* WELCOME_CHANNEL_ID correct?
* Feature toggles on?
* Bot has perms?
* Panel message deleted?
* Persistent views failed on startup?
### **2) Questions missing / wrong**
* Check onboarding sheet structure
* Check tab name
* Check schema ID
* Check column names
* Run `!reload`
### **3) Dialog stuck**
* UI message deleted?
* Interaction errors in logs?
* Discord instability?
* Session store not updating?
### **4) Summary not posted**
* Embed permissions?
* Thread locked?
* Logging exception?
* Retry Summary button available?
### **5) Sheet log missing**
* Wrong tab name
* Wrong sheet ID
* No write permission
* Merged cells
* Header row corrupted
### **6) Reservation out of sync**
* Naming pattern broken
* Expiry time mismatch
* Reservation sheet incorrect
* Reservation job errors in logs
### **7) Reminders not firing**
* Scheduler failed to start
* Watcher crashed on first run
* Toggle disabled
* Thread manually locked prematurely
# **9. Expected Healthy Behavior**
If everything works, you should observe:
* Panel always appears
* Welcome questions load correctly
* User can progress through each step
* Summary posts without fallback
* Log entries appear instantly in sheet
* Reservations update on closure
* Reminders appear on time
* Auto-close happens reliably
If **any** of these fail → consult the debugging sections above.
