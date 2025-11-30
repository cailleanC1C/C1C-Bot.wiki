
This subsystem handles all **non-new-player onboarding flows**:
* Returning players (R-flow)
* Clan move requests
* Leadership-initiated transfers
* Promotions from casual → competitive clans
It uses the **same dialog engine** as Welcome, but routed through a different watcher, with different question schemas, different ticket parsing, and different sheet tabs.
This is the system admins look at when promo tickets:
* Don’t trigger
* Don’t show the panel
* Don’t load questions
* Don’t post summaries
* Don’t write to the sheet
* Don’t tag the clan correctly
* Don’t rename the thread on closure
* Don’t respect leadership workflows
# **1. Internal Overview**
Promo is a variant of the onboarding architecture, with additional logic for:
* Detecting R/M/L ticket codes
* Enforcing clan tag selection
* Creating leadership-specific flows
* Writing to Promo Ticket sheet tab
* Handling leadership metadata
* Renaming and closing promo threads
The flow, simplified:
```
Ticket Tool → PromoWatcher → Flow Router → PromoController
                                      → UI Layer (selects, modals)
                                      → Session Store
                                      → Summary Builder
                                      → Promo Sheet Logger
```
# **2. Architecture Diagram (Flow-Level)**
```
[1] Discord: Ticket Tool Thread Created 
        │
        ▼
[2] PromoWatcher (watcher_promo.py)
        │ Validates:
        │ - parent == PROMO_CHANNEL_ID
        │ - triggers: <!-- trigger:promo.* -->
        │ - ticket code prefix R|M|L
        │ - feature toggles: promo_enabled, enable_promo_hook
        ▼
[3] Panel Injection
        │ Posts promo panel (open questions + clan tag select)
        ▼
[4] Onboarding Flow Router (welcome_flow.py)
        │ Determines: promo.r / promo.m / promo.l
        ▼
[5] PromoController
        │ Loads promo-specific question schema
        │ Validates leadership vs player flows
        ▼
[6] UI Layer
        │ Dropdowns for clan tag
        │ Responses for leadership data
        │ Text inputs
        ▼
[7] Session Store
        │ Stores promo answers in-memory
        ▼
[8] Summary Builder (promo mode)
        │ Builds embed with promo-specific formatting
        ▼
[9] Promo Sheet Logger
        │ Writes row to PROMO_TICKETS_TAB
        │ Records leadership metadata
        ▼
[10] Thread Closure Logic
        │ Renames thread according to code + outcome
```
# **3. Architecture Diagram (Module-Level)**
```
modules/onboarding/
 ├─ watcher_promo.py         (promo detection, panel posting)
 ├─ welcome_flow.py          (flow routing for promo/welcome)
 ├─ controllers/
 │    ├─ promo_controller.py (dialog logic)
 │    └─ welcome_controller.py (shared utilities used by promo)
 ├─ session_store.py         (dialog progress)
 └─ ui/
      ├─ panels.py           (promo panel renderer)
      ├─ modal_renderer.py
      ├─ select_renderer.py
      ├─ summary_embed.py    (promo summary builder)
      ├─ summary_retry.py
      └─ panel_message_manager.py
```
# **4. Internal Workflow (Step-by-Step)**
## **4.1 Promo Ticket Detection**
A promo ticket is recognized when:
* A thread opens in the **PROMO_CHANNEL_ID**
* Ticket Tool includes the trigger comment
  `<!-- trigger:promo.* -->`
* The thread name matches:
  * `R####` → returning players
  * `M####` → move requests
  * `L####` → leadership moves
If any of these conditions fail → the promo watcher **does nothing**.
### Admin checks if detection fails:
* ENV: `PROMO_CHANNEL_ID`
* ENV: `TICKET_TOOL_BOT_ID`
* Ticket Tool trigger presence
* Thread name pattern
* Feature toggles:
  * `promo_enabled`
  * `enable_promo_hook`
## **4.2 Panel Injection**
Promo panel includes:
* "Open Questions"
* Clan tag selector dropdown
* Leadership-only questions if L-flow
If the panel is missing:
* Bot perms in promo channel
* Panel message deleted
* Flow toggle off
* Wrong channel
* Persistent views not registered after reboot
## **4.3 Question Loading**
Promo uses a different part of the **Onboarding Sheet** than Welcome:
* Promo question tab
* Leadership question tab (L-flow)
* Move-specific fields
* Return-specific fields
Wrong tab = wrong schema = questions fail.
## **4.4 Promo Dialog Execution**
PromoController handles:
* Leadership fields
* Player fields
* Required clan tag selection
* Move justification fields
* Move urgency
* Leadership contact confirmation
* Hydra/Chimera difficulty history
* CvC/Siege participation flags
If the player is a returnee (R-flow), some fields are skipped
## **4.5 Summary Generation**
Promo summary builder differs significantly from Welcome:
* Adds clan tag result
* Adds move reason
* Adds leadership notes
* Adds Hydra/Chimera/CvC/Siege metrics
* Formatting differs
* Logging is always `promo → sheet → recruiters`
If summary fails:
* Retry Summary button available
* Logging might still succeed
* Embed permission check required
## **4.6 Sheet Logging**
Promo logs entries into:
### **PROMO_TICKETS_TAB**
Fields typically include:
* Ticket code (R####/M####/L####)
* User ID / leadership ID
* Selected clan tag
* Answer fields per schema
* Recruiter information
* Status
* Timestamp
### If logging fails:
* Wrong tab name
* Wrong sheet ID
* No write access
* Columns renamed
* Header row damaged
* Merged cells
## **4.7 Thread Renaming Rules**
Very important for debugging.
Promo threads use:
```
R1234-username
M1234-username
L1234-username
```
When closed:
```
Closed-R1234-username-CLAN
Closed-R1234-username-NONE
Closed-M1234-username-CLAN
...
```
If thread naming breaks:
* Reservations may not sync
* Logging may fail
* Watcher may double-trigger
* Close detection may not fire
# **5. ENV Requirements**
Promo subsystem uses:
```
PROMO_CHANNEL_ID
ONBOARDING_SHEET_ID
TICKET_TOOL_BOT_ID
CLAN_TAGS_SHEET_ID
RECRUITMENT_SHEET_ID
```
Optional:
```
RESERVATION_SHEET_ID
```
# **6. Sheet Tabs (Sensitivity Warning)**
Promo relies on:
* Promo Questions tab
* Leadership Questions tab
* PROMO_TICKETS_TAB
* Clan Tags cache tab (from Recruitment sheet)
**Renaming, merging, or reordering columns WILL break the flow.**
# **7. Commands Related to Promo System**
### **Admin**
* `!reboot` — re-register persistent views
* `!reload` — reload sheet caches
### **Recruiter/Staff**
Promo has **no top-level commands** — entirely watcher-driven.
# **8. Debugging Checklist**
### **1) Panel missing**
* PROMO_CHANNEL_ID correct?
* Permissions set?
* Flow toggles on?
* Trigger comment present?
* Persistent views loaded?
### **2) Questions not loading**
* Correct promo question tab selected?
* Schema intact?
* No extra spaces in column headers?
* `!reload` executed?
### **3) Clan tag selector not appearing**
* Clan Tags sheet not readable?
* Missing ID in ENV?
* Tabs renamed?
### **4) Summary broken**
* Embed permission missing
* Summary builder exception
* Wrong schema fields
* Retry Summary button should restore
### **5) Sheet log missing**
* PROMO_TICKETS_TAB missing?
* Columns renamed?
* Merged cells?
* Permissions for service account?
### **6) Leadership fields missing**
* Wrong flow (R or M instead of L)?
* Leadership question tab damaged?
* Ticket code misparsed?
### **7) Thread rename failed**
* Bot lacks “Manage Threads”?
* Ticket code regex mismatched?
* Username contains unsupported characters?