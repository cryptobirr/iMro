# AI-Automated GTD System v2.0
## Complete Agentic System with Resistance Breaking, Pre-Flight Loading, Dynamic Contexts, and Multimodal Capture

---

## The Premise

Traditional GTD fails because it asks you to do cognitive work at exactly the wrong moment—deciding where a thought belongs when you're rushing into a meeting, organizing when all you want is relief.

This system inverts that burden. **You do exactly two things:**
1. **Capture** — throw thoughts at any input channel without decisions (text, voice, or photo)
2. **Execute** — action what the AI surfaces for you (often with one click)

**The AI does everything else:** classifies, routes, organizes, reviews, surfaces, nudges, tracks, breaks down resistance, prepares your workspace, drafts your follow-ups, checks your horizon alignment, and improves itself over time.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         INPUT CHANNELS (Multimodal)                         │
│              (Human captures here — zero decisions required)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  📱 Slack      📧 Email       📅 Calendar     💬 AI Chat    📸 Photo/Image │
│  #gtd-inbox   forward to     events auto-    "Hey, I       Whiteboard,    │
│  one msg per  inbox@         parsed for      need to..."   screenshot,    │
│  thought      system.com     commitments                   physical item  │
│                                                                             │
│  🎤 Voice                                                                   │
│  Voice memo → transcribed → processed                                       │
│                                                                             │
└───────────────────────────────┬─────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      AI PROCESSING LAYER (Enhanced)                         │
│                   (Runs continuously — no human input)                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐  │
│  │ INGEST   │ → │ CLARIFIER│ → │ BOUNCER  │ → │ ROUTER   │ → │ FILER    │  │
│  │ Text/    │   │ Outcome? │   │ Confident│   │ Which    │   │ Write to │  │
│  │ Voice/   │   │ Next     │   │ enough?  │   │ container│   │ database │  │
│  │ Image    │   │ action?  │   │ (>0.7)   │   │ + assets │   │ + links  │  │
│  │ OCR/     │   │ Assets?  │   │          │   │          │   │          │  │
│  │ Vision   │   │          │   │          │   │          │   │          │  │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘  │
│        │                            │                              │        │
│        ▼                            ▼ (if <0.7)                    ▼        │
│  ┌──────────┐                ┌──────────────┐              ┌──────────┐    │
│  │ ASSET    │                │ ASK HUMAN    │              │ PROJECT  │    │
│  │ EXTRACTOR│                │ for clarity  │              │ SUPPORT  │    │
│  │ (links,  │                └──────────────┘              │ LINKER   │    │
│  │ files,   │                                              │          │    │
│  │ context) │                                              │          │    │
│  └──────────┘                                              └──────────┘    │
│                                                                             │
└───────────────────────────────┬─────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MEMORY LAYER (Source of Truth) — Enhanced                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌───────────┐ │
│  │  PROJECTS  │ │   NEXT     │ │  WAITING   │ │  SOMEDAY/  │ │ REFERENCE │ │
│  │            │ │  ACTIONS   │ │    FOR     │ │   MAYBE    │ │  (General)│ │
│  │ + Project  │ │ + Digital  │ │ + Draft    │ │ + Horizon  │ │           │ │
│  │   Support  │ │   Assets   │ │   Message  │ │   Tag      │ │ Auto-     │ │
│  │   Materials│ │ + Skip     │ │ + Send     │ │            │ │ archived  │ │
│  │            │ │   Count    │ │   Button   │ │            │ │ from      │ │
│  │            │ │ + Nano-    │ │            │ │            │ │ projects  │ │
│  │            │ │   Actions  │ │            │ │            │ │           │ │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘ └───────────┘ │
│                                                                             │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐               │
│  │   PEOPLE   │ │  CALENDAR  │ │ INBOX LOG  │ │  HORIZONS  │               │
│  │            │ │            │ │ (Receipt)  │ │            │               │
│  │ Context +  │ │ Hard       │ │ Everything │ │ H2-H5      │               │
│  │ follow-ups │ │ landscape  │ │ AI decided │ │ definitions│               │
│  │ + history  │ │ + Ghost    │ │ + images   │ │ + effort   │               │
│  │            │ │   Context  │ │            │ │   tracking │               │
│  │            │ │   Triggers │ │            │ │            │               │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘               │
│                                                                             │
└───────────────────────────────┬─────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SURFACING LAYER (Enhanced Intelligence)                  │
│           (AI pushes right info at right time with execution support)       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │  DAILY DIGEST   │  │  WEEKLY REVIEW  │  │  MONTHLY SCAN   │              │
│  │  (7 AM)         │  │  (Sunday 4 PM)  │  │  (1st of month) │              │
│  │                 │  │                 │  │                 │              │
│  │ • Top 3 actions │  │ • Week summary  │  │ • Horizon       │              │
│  │   w/ PRE-FLIGHT │  │ • Stuck items   │  │   alignment     │              │
│  │   LINKS         │  │ • Projects w/o  │  │ • Effort ratio  │              │
│  │ • RESISTANCE    │  │   next actions  │  │   analysis      │              │
│  │   BREAKER for   │  │ • Someday/Maybe │  │ • Vision drift  │              │
│  │   skipped items │  │   activation    │  │   detection     │              │
│  │ • WF w/ DRAFT   │  │ • Patterns      │  │ • Rebalancing   │              │
│  │   MESSAGES      │  │                 │  │   suggestions   │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │  SMART NUDGES   │  │  GHOST CONTEXT  │  │  PRE-FLIGHT     │              │
│  │  (Context-aware)│  │  ENGINE         │  │  LOADER         │              │
│  │                 │  │                 │  │                 │              │
│  │ • Before mtgs:  │  │ • @Airplane     │  │ • Deep links    │              │
│  │   people context│  │   (flight       │  │ • Related docs  │              │
│  │ • Location:     │  │   detected)     │  │ • Email threads │              │
│  │   nearby errands│  │ • @FlowState    │  │ • Project       │              │
│  │ • Energy state: │  │   (velocity     │  │   support       │              │
│  │   adaptive list │  │   detected)     │  │   materials     │              │
│  │ • Resistance    │  │ • @LowEnergy    │  │ • Draft         │              │
│  │   intervention  │  │   (rejection    │  │   messages      │              │
│  │                 │  │   detected)     │  │                 │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                             │
└───────────────────────────────┬─────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SELF-IMPROVEMENT LAYER (Enhanced)                        │
│                 (System learns and adapts over time)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ CORRECTION      │  │ PATTERN         │  │ RESISTANCE      │              │
│  │ LEARNING        │  │ DETECTION       │  │ ANALYSIS        │              │
│  │                 │  │                 │  │                 │              │
│  │ Track all       │  │ Weekly analysis │  │ Track:          │              │
│  │ "fix:" commands │  │ of:             │  │ • Skip patterns │              │
│  │ → adjust        │  │ • Stuck projects│  │ • Task types    │              │
│  │   classification│  │ • Recurring     │  │   that stall    │              │
│  │   rules         │  │   blockers      │  │ • Time of day   │              │
│  │                 │  │ • Completion    │  │   effects       │              │
│  │                 │  │   velocity      │  │ • Decomposition │              │
│  │                 │  │                 │  │   effectiveness │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ HORIZON         │  │ CONTEXT         │  │ FRICTION        │              │
│  │ TRACKING        │  │ EFFECTIVENESS   │  │ MONITORING      │              │
│  │                 │  │                 │  │                 │              │
│  │ Tag completed   │  │ Which contexts  │  │ Capture rate,   │              │
│  │ tasks by        │  │ have highest    │  │ fix frequency,  │              │
│  │ horizon →       │  │ completion      │  │ stale items,    │              │
│  │ monthly ratio   │  │ rates? Ghost    │  │ ignored nudges  │              │
│  │ analysis        │  │ context tuning  │  │                 │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Part I: The Human's Job (Minimal by Design)

### You Have Exactly Three Responsibilities

| Responsibility | When | Time | What You Do |
|----------------|------|------|-------------|
| **Capture** | Anytime | 5 seconds | Throw raw thoughts at any input channel (text, voice, or photo) |
| **Daily Check-in** | Morning | 5 minutes | Read digest, click to execute (pre-flight ready) |
| **Weekly Sync** | Once/week | 30 minutes | Review AI summary, make decisions only AI can't make |

**Plus one monthly addition:**

| Responsibility | When | Time | What You Do |
|----------------|------|------|-------------|
| **Monthly Alignment** | 1st of month | 15 minutes | Review Horizon Scan, course-correct if drifting |

**Everything else is automated.**

---

## Part II: Enhanced Input Layer

### Multimodal Capture (Improvement #7: Visual Capture & OCR)

The system accepts any input type and processes intelligently:

| Input Type | Channel | AI Processing |
|------------|---------|---------------|
| **Text** | Slack, Email, Chat | Standard classification |
| **Voice** | Slack voice memo, dedicated app | Transcribe → classify |
| **Photo of whiteboard** | Slack image | OCR → extract action items (starred) → create Next Actions; save image as Project Support |
| **Screenshot** | Slack image | Vision analysis → extract context → create appropriate action |
| **Photo of physical item** | Slack image | Vision → context inference (milk carton → @Errands: "Buy milk") |
| **Document photo** | Slack image | OCR → extract key info → file as Reference or Project Support |

**Example: Whiteboard Photo Processing**

```
┌─────────────────────────────────────────────────────────────────┐
│                   VISUAL CAPTURE PROCESSING                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INPUT: [Photo of whiteboard from team meeting]                 │
│                                                                 │
│  1. OCR EXTRACTION                                              │
│     "Q3 Planning                                                │
│      * Sarah - budget review                                    │
│      * API migration timeline                                   │
│      - Risk: vendor delay                                       │
│      → John owns rollout plan"                                  │
│                                                                 │
│  2. ELEMENT DETECTION                                           │
│     • Items with * = Action items                               │
│     • Items with → = Delegation/ownership                       │
│     • Items with - = Notes/context                              │
│                                                                 │
│  3. GENERATED OUTPUTS                                           │
│                                                                 │
│     Next Action #1:                                             │
│     "Follow up with Sarah on budget review"                     │
│     Context: @Agenda:Sarah | Project: Q3 Planning               │
│                                                                 │
│     Next Action #2:                                             │
│     "Define API migration timeline"                             │
│     Context: @Computer | Project: Q3 Planning                   │
│                                                                 │
│     Waiting For:                                                │
│     "Rollout plan from John"                                    │
│     Person: John | Project: Q3 Planning                         │
│                                                                 │
│     Project Support:                                            │
│     [Whiteboard image saved]                                    │
│     Linked to: Project "Q3 Planning"                            │
│     Note: "Risk identified: vendor delay"                       │
│                                                                 │
│  4. CONFIRMATION TO USER                                        │
│     "📸 Processed whiteboard. Created:                          │
│      • 2 Next Actions                                           │
│      • 1 Waiting For (John - rollout plan)                      │
│      • Saved image to Q3 Planning project support               │
│      Reply 'fix:' if anything needs adjustment."                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Example: Physical Item Photo**

```
INPUT: [Photo of empty pill bottle]

AI PROCESSING:
1. Vision: "Prescription bottle, Lisinopril 10mg, CVS Pharmacy"
2. Context inference: @Errands (requires pharmacy visit)
3. Action: "Refill Lisinopril prescription at CVS"
4. Optional: Extract Rx number if visible

OUTPUT:
"💊 Created @Errands action: 'Refill Lisinopril at CVS'
 Added Rx details to notes. Reply 'fix:' to adjust."
```

---

## Part III: Enhanced Clarification & Routing

### Asset Extraction (Improvement #2: Pre-Flight Context Loading)

During clarification, the AI doesn't just identify the action—it identifies and links all supporting materials:

```
┌─────────────────────────────────────────────────────────────────┐
│                  ENHANCED CLARIFICATION                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INPUT: "need to review the SOW that Marjorie sent"             │
│                                                                 │
│  STANDARD GTD PROCESSING:                                       │
│  1. Actionable? → Yes                                           │
│  2. Multi-step? → No                                            │
│  3. Next action? → "Review SOW from Marjorie"                   │
│  4. Context? → @Computer                                        │
│                                                                 │
│  ENHANCED ASSET EXTRACTION:                                     │
│  5. Person mentioned? → Marjorie (link to People DB)            │
│  6. Document mentioned? → SOW                                   │
│     → Search email for "SOW" from Marjorie                      │
│     → Found: Email thread + attachment                          │
│     → Extract: Direct link to Google Doc                        │
│  7. Project inference? → Likely "Vendor Transition"             │
│     → Link to project                                           │
│                                                                 │
│  OUTPUT (with Pre-Flight Assets):                               │
│  {                                                              │
│    "action": "Review SOW from Marjorie",                        │
│    "context": "@Computer",                                      │
│    "person": "Marjorie",                                        │
│    "project": "Vendor Transition",                              │
│    "digital_assets": {                                          │
│      "primary_doc": "https://docs.google.com/doc/d/xxx",        │
│      "email_thread": "https://mail.google.com/xxx",             │
│      "related_files": ["Previous SOW v1", "Budget spreadsheet"] │
│    },                                                           │
│    "pre_flight_status": "ready"                                 │
│  }                                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Project Support Routing (Improvement #4: Project Support Sidecar)

The system distinguishes between general reference and project-specific support:

| Input Type | Routing Rule | Lifecycle |
|------------|--------------|-----------|
| **Project Support** | File is related to an active project | Linked to project; auto-archives to Reference when project completes |
| **General Reference** | No project association | Permanent reference storage |

**Routing Logic:**

```
IF input contains reference material (document, image, link)
  AND active_project matches (by name, keyword, or explicit mention)
THEN
  file to Project_Support with project_link
  surface automatically when viewing project's Next Actions
ELSE
  file to General_Reference
END

ON project.status = "complete"
  MOVE all Project_Support items to General_Reference
  ADD tag: "archived_from: [project_name]"
```

**Example:**

```
INPUT: "Here's the floorplan for the office reno"
       [Attached: floorplan.pdf]

PROCESSING:
1. Reference material detected (PDF)
2. Project match: "Office Renovation" (active)
3. Route: Project_Support (not General Reference)
4. Link: Bidirectional to project

RETRIEVAL:
When user views any Next Action for "Office Renovation":
→ "📎 Project Support: floorplan.pdf [1 click to view]"

ON COMPLETION:
When "Office Renovation" marked complete:
→ floorplan.pdf moves to Reference
→ Tagged: "archived_from: Office Renovation"
```

---

## Part IV: Enhanced Data Schemas

### Next Actions Database (Enhanced)

| Field | Type | Description | New in v2 |
|-------|------|-------------|-----------|
| `action` | text | Physical, visible verb phrase | |
| `context` | enum | @Computer, @Calls, @Errands, etc. | |
| `project` | relation | Link to parent project | |
| `person` | relation | Link to People database | |
| `energy` | enum | high, normal, low | |
| `time_estimate` | enum | 5min, 15min, 30min, 1hr, 2hr+ | |
| `due_date` | date | Soft deadline if exists | |
| `status` | enum | active, complete | |
| `digital_assets` | JSON | **Links to docs, emails, files** | ✓ |
| `pre_flight_status` | enum | **ready, needs_prep, blocked** | ✓ |
| `skip_count` | number | **Times presented but not actioned** | ✓ |
| `nano_actions` | JSON | **Decomposed micro-steps if skip_count >= 3** | ✓ |
| `last_presented` | timestamp | **When last shown in digest** | ✓ |
| `horizon_tag` | enum | **H1-H5 for effort tracking** | ✓ |
| `created` | timestamp | Auto | |

**Digital Assets Schema:**

```json
{
  "digital_assets": {
    "primary_doc": "https://docs.google.com/doc/d/xxx",
    "email_thread": "https://mail.google.com/xxx",
    "jira_ticket": "https://jira.company.com/browse/PROJ-123",
    "slack_thread": "https://slack.com/archives/xxx",
    "related_files": [
      {"name": "Budget v2", "url": "https://..."},
      {"name": "Previous SOW", "url": "https://..."}
    ],
    "project_support": [
      {"name": "Floorplan", "url": "https://..."}
    ]
  }
}
```

**Nano Actions Schema (for Resistance Breaker):**

```json
{
  "nano_actions": [
    {
      "step": 1,
      "action": "Open Google Doc and type the title",
      "time": "2min",
      "cognitive_load": "zero"
    },
    {
      "step": 2,
      "action": "Paste the raw data metrics into the doc",
      "time": "5min",
      "cognitive_load": "low"
    },
    {
      "step": 3,
      "action": "Write one paragraph summarizing the trend",
      "time": "10min",
      "cognitive_load": "medium"
    }
  ]
}
```

---

### Waiting For Database (Enhanced)

| Field | Type | Description | New in v2 |
|-------|------|-------------|-----------|
| `item` | text | What you're waiting for | |
| `person` | relation | Who owes you | |
| `date_delegated` | date | When you asked | |
| `expected_by` | date | When you expect it | |
| `days_waiting` | computed | Triggers follow-up nudges | |
| `follow_up_count` | number | How many times you've nudged | |
| `project` | relation | Link to parent project | |
| `status` | enum | waiting, received, escalated | |
| `draft_message` | text | **AI-generated follow-up message** | ✓ |
| `message_channel` | enum | **email, slack, text** | ✓ |
| `one_click_send` | boolean | **Ready for instant send** | ✓ |
| `last_context` | JSON | **Previous communications summary** | ✓ |

**Draft Message Schema:**

```json
{
  "draft_message": {
    "subject": "Re: Contract for Smith Commerce",
    "body": "Hey John, bumping this to the top of your inbox. Do you have the contract ready? Happy to jump on a quick call if that helps move things along.",
    "channel": "email",
    "recipient": "john@example.com",
    "tone": "friendly_nudge",
    "escalation_level": 1
  }
}
```

---

### Projects Database (Enhanced)

| Field | Type | Description | New in v2 |
|-------|------|-------------|-----------|
| `name` | text | Clear outcome statement | |
| `status` | enum | active, waiting, blocked, someday, complete | |
| `next_action` | text | Current next physical action | |
| `area_of_focus` | relation | Links to Areas | |
| `horizon` | enum | H1-H5 | |
| `deadline` | date | Hard deadline if exists | |
| `notes` | text | Context, background | |
| `created` | timestamp | Auto | |
| `last_touched` | timestamp | Auto-updated | |
| `days_stale` | computed | Triggers nudges | |
| `support_materials` | relation | **Links to Project_Support items** | ✓ |
| `completion_horizon_distribution` | JSON | **Effort breakdown by horizon** | ✓ |

---

### Horizons Database (New in v2)

| Field | Type | Description |
|-------|------|-------------|
| `horizon_level` | enum | H2-Areas, H3-Goals, H4-Vision, H5-Purpose |
| `name` | text | The area/goal/vision statement |
| `description` | text | What this means to you |
| `target_effort_percent` | number | Desired % of effort (e.g., Vision = 20%) |
| `actual_effort_percent` | computed | Rolling 30-day actual from task completions |
| `drift_alert` | boolean | True if actual < target - 10% |
| `linked_projects` | relation | Active projects under this horizon |
| `linked_tasks_completed` | number | Count for ratio calculation |

---

### Calendar Database (Enhanced with Ghost Context Triggers)

| Field | Type | Description | New in v2 |
|-------|------|-------------|-----------|
| `event` | text | Event name | |
| `date` | date | Event date | |
| `time` | time | Event time | |
| `prep_needed` | text | Preparation required | |
| `ghost_context_trigger` | enum | **airplane, focus_block, travel, etc.** | ✓ |
| `ghost_context_actions` | JSON | **Tasks to surface/prep for this context** | ✓ |

**Ghost Context Trigger Schema:**

```json
{
  "ghost_context_trigger": "airplane",
  "ghost_context_actions": {
    "pre_event": [
      {"action": "Download podcast episodes", "timing": "-2h"},
      {"action": "Export offline reading list", "timing": "-1h"},
      {"action": "Download project docs for offline review", "timing": "-1h"}
    ],
    "during_event": [
      {"context": "@Airplane", "filter": "offline_capable = true"}
    ]
  }
}
```

---

## Part V: Dynamic Ghost Contexts (Improvement #3)

### The Problem with Static Contexts

Standard GTD contexts (@Computer, @Phone, @Office) assume fixed locations and tools. Modern work is fluid—sometimes you're in a "Deep Work" state, sometimes "Brain Dead," sometimes on a plane with no connectivity.

### Ghost Contexts: Ephemeral, Trigger-Based

Ghost contexts appear and disappear based on real-world signals:

| Ghost Context | Trigger | What Surfaces | Auto-Expires |
|---------------|---------|---------------|--------------|
| **@Airplane** | Calendar event "Flight..." detected | Offline-capable tasks, downloaded materials, reading | Flight end time + 1hr |
| **@FlowState** | 3+ tasks completed in 10 minutes | Deep work tasks, complex projects | After 15 min of inactivity |
| **@LowEnergy** | 3+ tasks rejected/skipped in sequence | Admin tasks, quick wins, low-cognitive items | After 1 completed task |
| **@Commute** | Location + time pattern (7-8 AM, moving) | Audio content, voice capture prompts, @Calls | Arrival at destination |
| **@FocusBlock** | Calendar "Focus Time" or "Deep Work" | Only highest-priority project tasks, no admin | Block end time |
| **@Waiting** | In waiting room, doctor's office, etc. | Short tasks (<10 min), reading, planning | Location change |

### Ghost Context Engine Logic

```
┌─────────────────────────────────────────────────────────────────┐
│                   GHOST CONTEXT ENGINE                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  INPUTS:                                                        │
│  • Calendar events (current + upcoming 24h)                     │
│  • Task interaction velocity (completions/rejections per 10min) │
│  • Location data (if permitted)                                 │
│  • Time of day patterns (learned)                               │
│                                                                 │
│  PROCESSING (runs every 5 minutes):                             │
│                                                                 │
│  IF calendar contains "Flight" in next 2 hours                  │
│    ACTIVATE @Airplane                                           │
│    TRIGGER pre-flight downloads                                 │
│    FILTER next_actions WHERE offline_capable = true             │
│                                                                 │
│  IF task_completions_last_10min >= 3                            │
│    ACTIVATE @FlowState                                          │
│    SURFACE deep_work tasks only                                 │
│    SUPPRESS notifications                                       │
│                                                                 │
│  IF task_rejections_last_10min >= 3                             │
│    ACTIVATE @LowEnergy                                          │
│    SURFACE admin tasks, quick wins only                         │
│    OFFER: "Seems like a low-energy moment. Here are some        │
│           easy wins instead."                                   │
│                                                                 │
│  IF calendar contains "Focus" or "Deep Work"                    │
│    ACTIVATE @FocusBlock                                         │
│    SHOW only tasks linked to top-priority project               │
│    HIDE all admin and low-priority items                        │
│                                                                 │
│  OUTPUT:                                                        │
│  • Active ghost contexts (can be multiple)                      │
│  • Re-sorted Next Actions list                                  │
│  • Contextual nudge message                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Example: Flight Detection

```
TRIGGER: Calendar event "Flight UA505 SFO→JFK" detected
         Departure: 2:00 PM (currently 12:00 PM)

GHOST CONTEXT ACTIVATION:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ✈️ @Airplane context activating in 2 hours                     │
│                                                                 │
│  PRE-FLIGHT PREP (auto-executing):                              │
│  ✓ Downloading 3 podcast episodes                               │
│  ✓ Exporting "Q3 Planning Doc" for offline                      │
│  ✓ Saving 5 articles from reading list                          │
│                                                                 │
│  SUGGESTED ACTIONS FOR FLIGHT:                                  │
│  • Review Q3 Planning Doc (offline ready)                       │
│  • Draft outline for board presentation                         │
│  • Read: "AI Strategy Article" (downloaded)                     │
│  • Brainstorm: Well With Eden feature list                      │
│                                                                 │
│  Note: @Calls and @Errands hidden until landing (8:30 PM EST)   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part VI: Resistance Breaker Protocol (Improvement #1)

### The Problem

Even with a perfect "Next Action," humans procrastinate because of emotional resistance or undefined complexity. A task gets presented in the Daily Digest 3 times and just... sits there.

### The Solution: Detect Resistance, Decompose Automatically

```
┌─────────────────────────────────────────────────────────────────┐
│                   RESISTANCE BREAKER PROTOCOL                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TRIGGER: task.skip_count >= 3                                  │
│                                                                 │
│  DETECTION:                                                     │
│  Task "Draft Q3 Report" has been in Daily Digest 3 times        │
│  without completion or explicit deferral.                       │
│                                                                 │
│  AI INTERVENTION (before next digest):                          │
│                                                                 │
│  1. DECOMPOSITION PROMPT TO LLM:                                │
│     "Break this task into 3 distinct steps where step 1         │
│      requires zero cognitive effort and takes <2 minutes."      │
│                                                                 │
│  2. GENERATED NANO-ACTIONS:                                     │
│     Step 1: Open Google Doc and type the title "Q3 Report"      │
│             Time: 2 min | Cognitive load: Zero                  │
│     Step 2: Paste the raw Q3 metrics data into the doc          │
│             Time: 5 min | Cognitive load: Low                   │
│     Step 3: Write one paragraph summarizing the main trend      │
│             Time: 10 min | Cognitive load: Medium               │
│                                                                 │
│  3. USER PRESENTATION (Slack DM):                               │
│                                                                 │
│     "🔓 I noticed you've skipped 'Draft Q3 Report' three times. │
│      It might feel too big. I've broken it down.                │
│                                                                 │
│      Want to just do this one thing right now?                  │
│                                                                 │
│      👉 Open Google Doc and type the title (2 min)              │
│         [START NOW - link to doc]                               │
│                                                                 │
│      Or if the whole task isn't relevant anymore:               │
│      [DEFER 1 WEEK] [SOMEDAY/MAYBE] [DELETE]"                   │
│                                                                 │
│  4. TRACKING:                                                   │
│     • Log which nano-action was accepted                        │
│     • Track completion of nano-actions                          │
│     • Learn: which decomposition patterns work for this user    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Resistance Breaker in Daily Digest

When a task has skip_count >= 3, it appears differently in the digest:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  🎯 TOP 3 ACTIONS FOR TODAY                                     │
│  ─────────────────────────────                                  │
│                                                                 │
│  1. Call Sarah to discuss Q3 numbers                            │
│     @Calls | 15 min | [START: Open phone, dial Sarah]           │
│                                                                 │
│  2. ⚠️ Draft Q3 Report (skipped 3x — broken down)               │
│     Instead of the full task, just do Step 1:                   │
│     👉 Open doc and type the title (2 min)                      │
│     [START NOW] [SEE ALL STEPS] [NOT TODAY]                     │
│                                                                 │
│  3. Review SOW from Marjorie                                    │
│     @Computer | 30 min | [OPEN DOC] [EMAIL THREAD]              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Learning from Resistance Patterns

The system tracks resistance to improve over time:

| Pattern Detected | System Learning |
|------------------|-----------------|
| User always skips tasks >30 min | Auto-decompose tasks estimated >30 min at creation |
| User skips @Calls but not @Email | Offer "Convert to email?" when @Calls tasks age |
| User completes nano-actions but not full tasks | Default to nano-action presentation |
| Certain project's tasks always skipped | Surface in Weekly Review: "You might want to reconsider this project" |

---

## Part VII: Pre-Flight Context Loading (Improvement #2)

### The Problem

GTD defines the "Next Action," but the user still has to gather materials—open the email, find the file, log into the system. This "setup friction" kills momentum before you even start.

### The Solution: AI Prepares Your Workspace

When you click "Execute" on any action, everything is ready:

```
┌─────────────────────────────────────────────────────────────────┐
│                    PRE-FLIGHT LOADER                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ACTION: "Email John re: Budget approval"                       │
│                                                                 │
│  PRE-FLIGHT ASSEMBLY:                                           │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ 📧 READY TO EXECUTE                                     │    │
│  │                                                         │    │
│  │ [COMPOSE EMAIL TO JOHN]                                 │    │
│  │  └─ Opens email client with To: john@company.com        │    │
│  │  └─ Subject pre-filled: "Re: Budget approval"           │    │
│  │  └─ Draft body ready if AI has context                  │    │
│  │                                                         │    │
│  │ 📋 CONTEXT PANEL                                        │    │
│  │  └─ Last 3 emails with John about budget [VIEW]         │    │
│  │  └─ Budget spreadsheet [OPEN]                           │    │
│  │  └─ John's profile: CFO, prefers bullet points,         │    │
│  │     last contact 5 days ago                             │    │
│  │                                                         │    │
│  │ 📁 PROJECT SUPPORT                                      │    │
│  │  └─ Q1 Budget Proposal (approved) [VIEW]                │    │
│  │  └─ Finance team org chart [VIEW]                       │    │
│  │                                                         │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  ONE-CLICK EXECUTION:                                           │
│  User clicks [COMPOSE EMAIL TO JOHN]                            │
│  → Email client opens                                           │
│  → To/Subject pre-filled                                        │
│  → Context visible in side panel                                │
│  → Zero setup friction                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Pre-Flight Status Types

| Status | Meaning | Display |
|--------|---------|---------|
| **ready** | All assets linked and accessible | Green checkmark, one-click execute |
| **needs_prep** | Some assets missing or need download | Yellow, shows what's needed |
| **blocked** | Dependency not met (waiting for input) | Red, shows blocker |

### Deep Link Generation

The system generates contextual deep links for common actions:

| Action Type | Generated Link |
|-------------|----------------|
| Email someone | `mailto:` with pre-filled To/Subject, or Gmail compose URL |
| Review document | Direct link to Google Doc/Notion page/Dropbox file |
| Slack someone | `slack://` deep link to DM or channel |
| JIRA ticket | Direct link to ticket with comment box focused |
| Calendar scheduling | Calendly link or calendar compose with suggested times |
| Call someone | `tel:` link (mobile) or contact card |

---

## Part VIII: Draft-First Waiting For (Improvement #5)

### The Problem

The "Waiting For" list is passive. Reviewing it requires the user to decide whether to act, then compose a message. That friction means follow-ups don't happen.

### The Solution: AI Drafts the Follow-Up, User Just Clicks Send

```
┌─────────────────────────────────────────────────────────────────┐
│                   DRAFT-FIRST WAITING FOR                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TRIGGER: waiting_for.follow_up_date reached                    │
│                                                                 │
│  AI PROCESSING:                                                 │
│  1. Retrieve item context                                       │
│  2. Check previous follow-up count                              │
│  3. Analyze communication history with person                   │
│  4. Generate appropriate draft based on:                        │
│     - Relationship (formal/informal)                            │
│     - Urgency (days overdue)                                    │
│     - Previous tone used                                        │
│                                                                 │
│  USER PRESENTATION:                                             │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                                                         │    │
│  │  ⏳ John is 3 days late on the contract.                │    │
│  │                                                         │    │
│  │  Send this nudge?                                       │    │
│  │  ──────────────────────────────────────────────────     │    │
│  │  To: john@company.com                                   │    │
│  │  Subject: Re: Smith Commerce Contract                   │    │
│  │                                                         │    │
│  │  "Hey John, bumping this to the top of your inbox.      │    │
│  │   Do you have the contract ready? Happy to jump on      │    │
│  │   a quick call if that helps move things along."        │    │
│  │  ──────────────────────────────────────────────────     │    │
│  │                                                         │    │
│  │  [📤 SEND]  [✏️ EDIT]  [⏰ SNOOZE 2 DAYS]  [🔺 ESCALATE] │    │
│  │                                                         │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  ESCALATION LADDER:                                             │
│  Follow-up #1: Friendly bump (day 3)                            │
│  Follow-up #2: Direct ask (day 7)                               │
│  Follow-up #3: Escalation offer (day 10)                        │
│                → "Want me to draft a message to John's manager?"│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Draft Message Adaptation

The AI adjusts tone based on context:

| Context | Draft Style |
|---------|-------------|
| First follow-up, informal relationship | "Hey [name], bumping this..." |
| Second follow-up, professional | "Hi [name], following up on..." |
| Third follow-up, urgent | "Hi [name], this is now blocking [project]. Can we resolve today?" |
| Escalation | Formal, includes impact statement, CC suggestion |

### Waiting For in Daily Digest

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ⏳ WAITING FOR — ACTION NEEDED                                 │
│  ─────────────────────────────────                              │
│                                                                 │
│  1. Contract from John (3 days overdue)                         │
│     [📤 SEND NUDGE] [VIEW DRAFT] [SNOOZE]                       │
│                                                                 │
│  2. Feedback from Marjorie on privacy doc (5 days)              │
│     [📤 SEND NUDGE] [VIEW DRAFT] [ESCALATE]                     │
│                                                                 │
│  3. Proposal from vendor (due tomorrow)                         │
│     [NO ACTION YET]                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part IX: Monthly Horizon Scan (Improvement #6)

### The Problem

Weekly Review focuses on Projects (H1) and tasks. But people often drift from their Goals (H3) and Vision (H4) because they're reviewed too infrequently. You can be incredibly productive at maintenance work while your vision atrophies.

### The Solution: AI Checks Alignment, Not Just Progress

```
┌─────────────────────────────────────────────────────────────────┐
│                    MONTHLY HORIZON SCAN                         │
│                  Delivered 1st of Month, 8 AM                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  📊 JANUARY EFFORT DISTRIBUTION                                 │
│  ─────────────────────────────────                              │
│                                                                 │
│  Horizon        Target    Actual    Status                      │
│  ────────────────────────────────────────────                   │
│  H5 Purpose        5%        3%     ⚠️ Below target             │
│  H4 Vision        15%        8%     🔴 Significant drift        │
│  H3 Goals         25%       22%     ✅ On track                 │
│  H2 Areas         35%       32%     ✅ On track                 │
│  H1 Projects      20%       35%     ⚠️ Over-indexed             │
│                                                                 │
│  📈 WHAT THIS MEANS                                             │
│  ─────────────────────                                          │
│                                                                 │
│  You completed 127 tasks this month. Here's where effort went:  │
│                                                                 │
│  • 85% → Maintenance & Operations (Areas + Projects)            │
│    Examples: Server fixes, vendor calls, team admin             │
│                                                                 │
│  • 8% → Vision & Growth                                         │
│    Examples: 2 Well With Eden tasks, 1 book outline task        │
│                                                                 │
│  ⚠️ DRIFT ALERT: You're treading water.                        │
│                                                                 │
│  Your stated Vision includes "Build profitable HealthTech       │
│  company" but only 8% of effort went toward this.               │
│                                                                 │
│  🎯 SUGGESTED CORRECTIONS                                       │
│  ─────────────────────────                                      │
│                                                                 │
│  1. ACTIVATE from Someday/Maybe:                                │
│     "Write Well With Eden landing page copy"                    │
│     This directly supports your Vision. Activate? [YES] [NO]    │
│                                                                 │
│  2. PROTECT time for Vision work:                               │
│     Block 2 hours every Thursday for Vision projects only.      │
│     [ADD TO CALENDAR]                                           │
│                                                                 │
│  3. DELEGATE or ELIMINATE:                                      │
│     45% of your completed tasks were "server/infra" related.    │
│     Consider: Can any of this be delegated to the team?         │
│                                                                 │
│  📋 HORIZON HEALTH DETAILS                                      │
│  ─────────────────────────                                      │
│                                                                 │
│  H5 PURPOSE: "Live with integrity, build things that matter"    │
│     └─ Last purpose-aligned completion: 18 days ago             │
│     └─ Suggestion: Schedule monthly reflection                  │
│                                                                 │
│  H4 VISION: "Run profitable HealthTech company by 2028"         │
│     └─ Active projects toward vision: 1 (Well With Eden MVP)    │
│     └─ Tasks completed toward vision this month: 4              │
│     └─ Suggestion: This project needs more active time          │
│                                                                 │
│  H3 GOALS (This Year):                                          │
│     ✅ "Reduce vendor spend to $6M" — On track (transition      │
│         project active, good progress)                          │
│     ⚠️ "Launch Eden MVP" — At risk (4 tasks in 30 days)        │
│     ✅ "Complete home renovation" — On track                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Horizon Tagging (Automatic)

Every completed task is auto-tagged with an implied Horizon:

| Task Example | Auto-Tagged Horizon | Category |
|--------------|---------------------|----------|
| "Fix server memory leak" | H2 (Area: Work/Operations) | Maintenance |
| "Review team PTO requests" | H2 (Area: Work/Management) | Maintenance |
| "Draft Eden landing page" | H4 (Vision: HealthTech) | Growth |
| "Plan Mom's birthday" | H2 (Area: Family) | Relationship |
| "Read 'Thinking Fast and Slow'" | H5 (Purpose: Learning) | Growth |
| "Complete vendor SOW" | H3 (Goal: Reduce spend) | Goal |

### Ratio Analysis Algorithm

```
FOR each completed_task in last_30_days:
  horizon = infer_horizon(task, user_horizons)
  increment horizon_count[horizon]

FOR each horizon in H2-H5:
  actual_percent = horizon_count[horizon] / total_tasks
  target_percent = user_defined_target[horizon]
  
  IF actual_percent < target_percent - 10%:
    drift_alert = true
    add_to_monthly_report(horizon, "under-invested")
    suggest_activation_from_someday_maybe(horizon)
  
  IF actual_percent > target_percent + 15%:
    over_index_alert = true
    add_to_monthly_report(horizon, "over-indexed")
    suggest_delegation_or_elimination()
```

---

## Part X: Enhanced Surfacing

### Daily Digest (v2 — With All Enhancements)

```
┌─────────────────────────────────────────────────────────────────┐
│                 DAILY DIGEST — Monday, Jan 20                   │
│              ☀️ Good morning, Nenokem                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  📅 TODAY'S HARD LANDSCAPE                                      │
│  ─────────────────────────                                      │
│  09:00  1:1 with Dan                                            │
│         └─ Context: Last discussed GitHub Copilot rollout       │
│         └─ You promised: Send privacy team presentation         │
│         └─ [PREP MATERIALS]                                     │
│                                                                 │
│  14:00  Vendor call — Smith Commerce                            │
│         └─ Project Support: [SOW v3] [Transition Timeline]      │
│         └─ [JOIN CALL] [PREP NOTES]                             │
│                                                                 │
│  ✈️ GHOST CONTEXT: Flight UA505 at 6 PM                         │
│  └─ @Airplane tasks ready. Pre-downloading:                     │
│     • Q3 Planning Doc (offline)                                 │
│     • 3 podcast episodes                                        │
│     • Reading list (5 articles)                                 │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  🎯 TOP 3 ACTIONS                                               │
│  ───────────────────                                            │
│                                                                 │
│  1. Call Sarah re: Q3 numbers                                   │
│     @Calls | 15 min | 👤 Sarah (last spoke: 3 days ago)         │
│     [📞 CALL NOW] [📋 CONTEXT]                                  │
│                                                                 │
│  2. ⚠️ Draft Q3 Report (skipped 3x)                             │
│     This might feel too big. Just do Step 1:                    │
│     👉 Open doc and type the title (2 min)                      │
│     [▶️ START STEP 1] [📋 ALL STEPS] [⏭️ NOT TODAY]             │
│                                                                 │
│  3. Review SOW from Marjorie                                    │
│     @Computer | 30 min | Pre-flight: Ready ✅                   │
│     [📄 OPEN DOC] [📧 EMAIL THREAD] [📁 PROJECT FILES]          │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  ⏳ WAITING FOR — ACTION READY                                  │
│  ──────────────────────────────                                 │
│                                                                 │
│  1. Contract from John (3 days overdue)                         │
│     Draft ready: "Hey John, bumping this to the top..."         │
│     [📤 SEND NUDGE] [✏️ EDIT] [⏰ SNOOZE]                       │
│                                                                 │
│  2. Feedback from Marjorie (5 days)                             │
│     [📤 SEND NUDGE] [🔺 ESCALATE?]                              │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  ⚡ QUICK WINS (if you have 15 min)                             │
│  ─────────────────────────────────                              │
│  • Reply to Eden's email about podcast (5 min) [DO IT]          │
│  • Approve team PTO request (2 min) [DO IT]                     │
│  • Update Jira ticket status (2 min) [DO IT]                    │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  💡 HORIZON CHECK                                               │
│  ─────────────────                                              │
│  Vision effort this week: 12% (target: 15%)                     │
│  Consider: Work on Well With Eden during flight? [SEE TASKS]    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Weekly Review Digest (v2)

```
┌─────────────────────────────────────────────────────────────────┐
│                WEEKLY REVIEW — Week of Jan 13-19                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  📊 WEEK SUMMARY                                                │
│  ───────────────                                                │
│  • Captured: 34 items (23 text, 8 voice, 3 photos)              │
│  • Completed: 28 actions                                        │
│  • Resistance broken: 2 tasks decomposed, both completed        │
│  • Pre-flight success: 94% of assets ready at execution         │
│  • Follow-ups sent: 4 (3 via one-click, 1 edited)               │
│                                                                 │
│  📈 HORIZON DISTRIBUTION (This Week)                            │
│  ────────────────────────────────────                           │
│  H4 Vision:    ████░░░░░░ 14%  (target: 15%) ✅                 │
│  H3 Goals:     ██████░░░░ 24%  (target: 25%) ✅                 │
│  H2 Areas:     ████████░░ 38%  (target: 35%) ✅                 │
│  H1 Projects:  ██████░░░░ 24%  (target: 25%) ✅                 │
│                                                                 │
│  Good week! Effort aligned with intentions.                     │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  🚨 PROJECTS NEEDING ATTENTION                                  │
│  ──────────────────────────────                                 │
│                                                                 │
│  1. "Well With Eden MVP" — 8 days since last action             │
│     Current next action: "Define user onboarding flow"          │
│     [KEEP] [DECOMPOSE] [NEW NEXT ACTION]                        │
│                                                                 │
│  2. "Office Renovation" — Waiting on contractor (12 days)       │
│     [SEND FOLLOW-UP] [ESCALATE] [PUT ON HOLD]                   │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  💭 SOMEDAY/MAYBE REVIEW                                        │
│  ─────────────────────────                                      │
│                                                                 │
│  Items incubating >30 days:                                     │
│                                                                 │
│  • "Learn woodworking" (45 days)                                │
│     [ACTIVATE] [DELETE] [KEEP INCUBATING]                       │
│                                                                 │
│  • "Podcast guest strategy" (38 days)                           │
│     Aligns with Vision (HealthTech company)                     │
│     [ACTIVATE - RECOMMENDED] [DELETE] [KEEP]                    │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  🧠 PATTERNS & INSIGHTS                                         │
│  ────────────────────────                                       │
│                                                                 │
│  • Resistance Breaker effective: 2/2 decomposed tasks completed │
│  • @Calls context: 4-day avg delay (consider batching Tuesdays?)│
│  • Peak productivity: Tuesday 9-11 AM (protect this time?)      │
│  • Photo capture: 3 whiteboards processed → 7 actions created   │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  🎯 SUGGESTED FOCUS FOR NEXT WEEK                               │
│  ────────────────────────────────                               │
│                                                                 │
│  1. Unblock "Well With Eden MVP" (8 days stalled)               │
│     Suggested: Block 2 hours Thursday for focused work          │
│     [ADD FOCUS BLOCK TO CALENDAR]                               │
│                                                                 │
│  2. Close vendor transition (contract deadline Jan 24)          │
│     3 actions remaining, all pre-flight ready                   │
│                                                                 │
│  3. Follow up on 2 overdue Waiting For items                    │
│     [SEND ALL NUDGES]                                           │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  🔧 SYSTEM HEALTH                                               │
│  ────────────────                                               │
│  • Classification accuracy: 96% (2 fixes this week)             │
│  • Pre-flight readiness: 94% of actions had assets linked       │
│  • Multimodal captures: 32% (up from 15% last week)             │
│  • Ghost contexts triggered: 3 (@Airplane, @FlowState x2)       │
│  • Self-improvement: +3 classification rules learned            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part XI: Complete Feature Summary

| Feature | GTD Principle | Enhancement | Value |
|---------|---------------|-------------|-------|
| **Multimodal Capture** | Capture | Photo/voice/text all processed | Capture friction → near zero |
| **Asset Extraction** | Clarify | Links docs, emails, files automatically | No more "where's that file?" |
| **Project Support Sidecar** | Organize | Reference tied to projects, auto-archives | Right info at right time |
| **Pre-Flight Loading** | Engage | One-click execution with context | Removes 2-min setup cost |
| **Resistance Breaker** | Engage | Auto-decompose stuck tasks | Converts stalled → momentum |
| **Ghost Contexts** | Context | Dynamic contexts from real signals | Matches tasks to reality |
| **Draft-First WF** | Review | AI drafts follow-ups, one-click send | Passive list → active execution |
| **Monthly Horizon Scan** | Horizons | Alignment checking, drift detection | Prevents productive procrastination |
| **Correction Learning** | Self-improve | Classification improves from fixes | System gets smarter |
| **Pattern Detection** | Self-improve | Behavioral insights surfaced | Awareness drives change |

---

## Part XII: Implementation Stack

### Tools

| Layer | Tool | Purpose |
|-------|------|---------|
| **Input** | Slack (primary) | Text, voice, photos |
| **Input** | Email forwarding | Capture from anywhere |
| **Input** | Calendar | Events, ghost context triggers |
| **Processing** | Zapier/Make | Orchestration |
| **AI** | Claude API | Classification, decomposition, drafts, summaries |
| **AI** | Vision API | Image/OCR processing |
| **Memory** | Notion | All databases |
| **Output** | Slack DM | Digests, nudges, one-click actions |

### Automation Flows

| Flow | Trigger | Actions |
|------|---------|---------|
| **Text Capture** | New Slack message | Classify → Extract assets → Route → File → Notify |
| **Image Capture** | New Slack image | Vision/OCR → Extract elements → Create actions → Link support |
| **Daily Digest** | 7 AM schedule | Query DBs → Check resistance → Assemble pre-flight → Generate |
| **Weekly Review** | Sunday 4 PM | Full analysis → Horizon check → Pattern detection → Generate |
| **Monthly Scan** | 1st of month | 30-day horizon analysis → Drift detection → Generate |
| **Ghost Context** | Every 5 min | Check calendar + velocity → Activate/deactivate contexts |
| **Resistance Check** | Before digest | Find skip_count >= 3 → Decompose → Present nano-actions |
| **WF Draft** | follow_up_date reached | Generate draft → Present with one-click |
| **Fix Handler** | "fix:" reply | Parse → Update → Log for learning |
| **Self-Improve** | Weekly | Analyze corrections → Update classification rules |

---

## Part XIII: Operating Rhythm (Complete)

### Daily (5 minutes human time)

| Time | What Happens | Your Role |
|------|--------------|-----------|
| Throughout | Capture (text/voice/photo) | 5 sec per capture |
| Throughout | AI processes, files, links assets | None |
| Throughout | Ghost contexts adapt to your state | None |
| 7 AM | Daily Digest with pre-flight + resistance breaker | 2 min read, click to execute |
| Before meetings | People context pushed | Glance |
| When WF due | Draft follow-up presented | Click send or edit |
| End of day | Capture prompt | Dump anything lingering |

### Weekly (30 minutes human time)

| When | What | Your Role |
|------|------|-----------|
| Sunday 4 PM | Weekly Review Digest | Read, decide on stalled projects, activate/delete Someday/Maybe |

### Monthly (15 minutes human time)

| When | What | Your Role |
|------|------|-----------|
| 1st of month | Horizon Scan | Review alignment, accept/reject suggestions |

---

## Part XIV: Principles (Complete)

| # | Principle | v2 Application |
|---|-----------|----------------|
| 1 | Human's job = one behavior | Capture only (text, voice, or photo) |
| 2 | Separate memory / compute / interface | Notion / Claude+Zapier / Slack |
| 3 | Prompts are APIs | Strict JSON schemas, no surprises |
| 4 | Build trust mechanisms | Inbox Log, confidence scores, fix button |
| 5 | Safe defaults when uncertain | Bouncer asks, doesn't guess |
| 6 | Small, frequent, actionable outputs | Digests fit phone screen, one-click execute |
| 7 | Next action is execution unit | Every project has one, resistance-broken if stuck |
| 8 | Route, don't organize | AI sorts into stable buckets + ghost contexts |
| 9 | Keep schema minimal | Fields added only where they enable automation |
| 10 | Design for restart | System survives absence, no catch-up needed |
| 11 | Core loop first, modules later | Start basic, add multimodal/ghost contexts after |
| 12 | Maintainability over cleverness | Fewer tools, clear logs, easy fixes |
| 13 | **Remove execution friction** | Pre-flight loading, deep links, draft messages |
| 14 | **Break resistance automatically** | Decompose stuck tasks without human asking |
| 15 | **Adapt context dynamically** | Ghost contexts match reality, not just location |
| 16 | **Check alignment, not just progress** | Monthly Horizon Scan prevents drift |
| 17 | **Support materials follow projects** | Auto-archive when project completes |

---

## The Promise (Enhanced)

You will never again:
- Forget what someone told you that mattered
- Let a project stall because you didn't track the next action
- Stare at a task you're avoiding without help breaking it down
- Waste 5 minutes finding the file you need to start
- Lose an idea because you couldn't type fast enough (snap a photo)
- Review Waiting For without a follow-up message ready
- Be productive at maintenance while your vision atrophies
- Start your day wondering what to focus on

You will instead:
- Capture anything in 5 seconds (text, voice, photo)
- Click once to execute with everything ready
- Have resistant tasks automatically decomposed
- See ghost contexts that match your actual state
- Send follow-ups with one click
- Know monthly if you're drifting from your vision
- Trust that nothing falls through cracks
- Let the AI do the cognitive work

**Your brain is for having ideas. The system holds them, organizes them, prepares them, and serves them back at exactly the right moment.**

---

*"The goal isn't to get everything done. It's to be appropriately engaged with your commitments—and let AI handle everything else."*
