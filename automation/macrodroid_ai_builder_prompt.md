# MacroDroid Pro AI Builder Spec (14+ Daily Interactions × 24 Months)

> **Fastest Path to Native `.macro` Import on Your Samsung Galaxy S10:**
> 1. Open **MacroDroid Pro** on your S10 → tap the **AI Builder** tile → paste any section below (or the full spec) to generate native, version-exact macros directly inside MacroDroid.
> 2. **Want a downloadable `.macro` / `.mdr` bundle generated externally?** In MacroDroid Pro, tap **AI Builder → Use Externally → Export MacroDroid AI schema**, and share that schema file so every macro can be compiled 100% schema-exact for your installed version.

---

## Global Variables to Create First (MacroDroid → Variables)

| Variable Name | Type | Initial Value | Purpose |
| :--- | :--- | :--- | :--- |
| `mentor_url` | String | `https://klmpqaqa.github.io/change/` | Base URL of your hosted Mentor PWA |
| `gemini_key` | String | *(your Gemini API key, optional)* | Enables pocket-closed voice Q&A via HTTP POST |
| `active_frog` | String | `10 Ottawa tire shop dials (10:00–11:30 AM)` | Today's #1 Frog shown on S10 & Gear S3 |
| `human_summary` | String | `Goal: $100K in 700d. Lane #1: Ontario Tire Relay (Ottawa first). Gate: $1,500/mo x 3 mo before new projects. Watch builder procrastination & qualification doubt.` | Compact memory injected into Macro 11 |
| `spent_in_a_row` | Integer | `0` | Triggers 2x SPENT adaptive escalation |
| `dials_today` | Integer | `0` | Tracks daily revenue calls/follow-ups |
| `touches_today` | Integer | `0` | Tracks daily mentor touches (Target: 14+) |

---

## Daily 14+ Interaction Schedule (04:00 AM – 10:00 PM EST · 700 Days)

| Time / Event | Macro Name | Guaranteed Daily Touches |
| :--- | :--- | :--- |
| `04:00 AM` | **Daily Midnight Reset** | Resets `spent_in_a_row`, `dials_today`, `touches_today` = 0 (silent) |
| `07:00 AM` (or Alarm) | **Morning Wake-Up (Tracy)** | **#1** |
| `08:00 AM – 09:00 PM` (hourly) | **14× Hourly Wrist Reality Checks** (`08,09,10,11,12,13,14,15,16,17,18,19,20,21`) | **#2 – #15** *(14 hourly checks alone!)* |
| `09:55 AM` (Mon–Fri) | **Prime Shop-Calling Launch** | **#16** |
| `09:30 AM` (Sat) | **Saturday Weekend Lead Harvest** | *(Weekend #16)* |
| `01:00 PM` | **Midday Zero-Based Thinking** *(or combined at 13:00)* | **#17** |
| `07:00 PM` | **Evening Revenue & Capability Ledger** *(or combined at 19:00)* | **#18** |
| `10:00 PM` | **Late-Night Idea-Parking Firewall** | **#19** |
| `On Event` | **Dual Distraction Shield + Bixby Walkie-Talkie + 2x SPENT Escalation** | **+1 to +5/day** |
| `Sunday 07:00 PM` | **Weekly Board Review & 3-Mo Gate** | *(Weekly)* |

---

## Copy-Paste Specs for MacroDroid Pro AI Builder

### Macro 1 — Daily 04:00 AM Reset (24-Month Hygiene)
> **Prompt for AI Builder:**
> Create a macro named `DM-01 Midnight Reset`. Trigger: Day/Time daily at 04:00. Actions: Set global integer variables `spent_in_a_row` = 0, `dials_today` = 0, `touches_today` = 0. Set notification priority silent / no popup.

### Macro 2 — Morning Wake-Up (Brian Tracy Frog)
> **Prompt for AI Builder:**
> Create a macro named `DM-02 Morning Frog`. Trigger: Alarm Dismissed (constrained between 05:00 and 10:30, trigger at most once per day) OR Day/Time daily at 07:30. Actions: Speak text "Good morning. Eat your biggest Frog before checking messages." Display a notification with title `Tracy · Morning Frog`, body `Frog: {v=active_frog}. Start before messages.`, and 3 action buttons: `START FROG` (Open URL `{v=mentor_url}?mode=morning`), `10 GOALS` (Open URL `{v=mentor_url}?mode=calls`), `SPEAK` (Open URL `{v=mentor_url}?mode=speak&autolisten=1`). Increment `touches_today` by 1.

### Macro 3 — 09:55 AM Weekday Prime Calling Launch
> **Prompt for AI Builder:**
> Create a macro named `DM-03 Prime Call Block`. Trigger: Day/Time Monday through Friday at 09:55. Actions: Vibrate short pulse, Speak text "Five minutes to prime shop calling window. Presence is not production. Dial first.", and display notification (overwriting any previous notification with tag `dm_call`) titled `9:55 AM · Call Block`, body `10:00–11:30 prime shop window. Zero app tinkering.`, with 3 action buttons: `+1 DIAL` (Open URL `{v=mentor_url}?dial=1&src=watch`), `LAUNCH` (Open URL `{v=mentor_url}?mode=calls`), `SPEAK` (Open URL `{v=mentor_url}?mode=speak&autolisten=1`).

### Macro 4 — Hourly 60-Minute Wrist Reality Check (08:00–21:00 = 14 Touches/Day)
> **Prompt for AI Builder:**
> Create a macro named `DM-04 Hourly Wrist Check`. Trigger: Regular Interval every 1 hour on the hour. Constraint: Time of day between 08:00 and 21:05. Actions: Increment `touches_today` by 1. Display a notification (overwriting previous notification ID/tag `dm_hourly` so notifications never stack on Gear S3) titled `60-Min Check (#{v=touches_today})`, body `Last hour: INVESTED or SPENT? Dials: {v=dials_today}`, with 3 action buttons: `INVESTED` (Run Macro `DM-04A Log Invested`), `SPENT` (Run Macro `DM-04B Log Spent`), `ADVICE` (Open URL `{v=mentor_url}?mode=speak&autolisten=1`).

### Macro 4A & 4B — Wrist Log Invested / Spent + 2x SPENT Adaptive Escalation
> **Prompt for AI Builder:**
> Create two macros with no trigger (run from notification buttons).
> 1) `DM-04A Log Invested`: Clear notification `dm_hourly`, set `spent_in_a_row` = 0, Open URL `{v=mentor_url}?log=invested&src=watch`.
> 2) `DM-04B Log Spent`: Clear notification `dm_hourly`, increment `spent_in_a_row` by 1, Open URL `{v=mentor_url}?log=spent&src=watch`. Then IF `spent_in_a_row >= 2`, vibrate strong double pulse, Speak text "Stop the drift right now. Two hours spent in a row. Jim Rohn says change direction in one minute. Make one dial or start a twenty-five minute Frog sprint now.", and display notification titled `STOP THE DRIFT (2x SPENT)`, body `Change direction NOW. 1 dial resets your day.`, button `FLIP DAY` -> Open URL `{v=mentor_url}?mode=calls`.

### Macro 5 — 01:00 PM Midday Zero-Based Thinking (Tracy)
> **Prompt for AI Builder:**
> Create a macro named `DM-05 Midday Zero-Based`. Trigger: Day/Time daily at 13:00. Actions: Display notification (tag `dm_midday`) titled `1 PM · Zero-Based Check`, body `What are you doing today you wouldn't start again? Drop it.`, buttons `RESET` (Open URL `{v=mentor_url}?mode=midday`) and `SILENCE 25M` (Open URL `{v=mentor_url}?mode=hourly`).

### Macro 6 — 07:00 PM Evening Revenue & Capability Ledger (Rohn)
> **Prompt for AI Builder:**
> Create a macro named `DM-06 Evening Ledger`. Trigger: Day/Time daily at 19:00. Actions: Display notification (tag `dm_evening`) titled `7 PM · Daily Ledger`, body `Did you invest today or spend it? Log deals & tomorrow's Frog.`, buttons `+$45 DEAL` (Open URL `{v=mentor_url}?rev=45&src=watch`), `+1 DIAL` (Open URL `{v=mentor_url}?dial=1&src=watch`), `LEDGER` (Open URL `{v=mentor_url}?mode=evening`).

### Macro 7 — 10:00 PM Late-Night Firewall (Stops 10 PM–1 AM Tinkering)
> **Prompt for AI Builder:**
> Create a macro named `DM-07 Nightguard Firewall`. Trigger: Day/Time daily at 22:00. Constraint: Screen is On. Actions: Display notification titled `10 PM Firewall`, body `Park shiny ideas in 5 sec. Protect tomorrow's 10 AM calls.` and Open URL `{v=mentor_url}?mode=nightguard`.

### Macro 8 — Dual Distraction & Builder-Procrastination Shield
> **Prompt for AI Builder:**
> Create a macro named `DM-08 Dual Shield`. Trigger: Application Launched (Instagram, TikTok, YouTube, Replit). Constraints: Monday–Friday between 09:30 and 12:00, and macro not invoked in the last 30 minutes. Actions: Display notification titled `SHIELD ACTIVE`, body `Staying Power! Park the urge and finish dials first.`, and Open URL `{v=mentor_url}?mode=intercept`.

### Macro 9 — Saturday 09:30 AM Weekend Lead Harvest + Sunday 07:00 PM Board Review
> **Prompt for AI Builder:**
> Create `DM-09A Saturday Leads`: Trigger Saturday at 09:30 -> display notification titled `Saturday Lead Harvest`, body `Drivers shop today! Post/refresh listings & match active shops.`, tap opens `{v=mentor_url}?mode=weekend`.
> Create `DM-09B Sunday Review`: Trigger Sunday at 19:00 -> display notification titled `Weekly Board Review`, body `Check 7-day dials, Promise-Keep %, & 3-Mo Gate.`, tap opens `{v=mentor_url}?mode=weekly`.

### Macro 10 — Bixby Button / Pocket Voice Consigliere (Direct Gemini HTTP POST)
> **Prompt for AI Builder:**
> Create a macro named `DM-10 Voice Consigliere`. Trigger: Bixby button or Volume Up long press. Action 1: Voice Input saved to local string `user_q`. Action 2: HTTP Request POST to `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions` with header `Authorization: Bearer {v=gemini_key}`, content type `application/json`, JSON body calling `gemini-2.5-flash` with system prompt `You are Jim Rohn and Brian Tracy. Context: {v=human_summary}. Frog: {v=active_frog}. Spent streak: {v=spent_in_a_row}. Reply in 3-4 crisp sentences: principle, WHY it matters now, 2 things to consider, and 1 ownership question.` and user message `{lv=user_q}`, saving response to `raw_json`. Action 3: Parse `choices[0].message.content` into `mentor_reply`, Speak Text `{lv=mentor_reply}`, display notification titled `Rohn & Tracy` body `{lv=mentor_reply}` (mirrors to Gear S3), and append `[date time] Q: {lv=user_q} | A: {lv=mentor_reply}` to `/Documents/DailyMentor/wrist_log.md`.
