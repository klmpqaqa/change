# Samsung Galaxy S10 + MacroDroid Pro Blueprint (Tuned to Your Real EST Rhythm)

This blueprint wires your **Samsung Galaxy S10** + **MacroDroid Pro** directly to your hosted Daily Mentor PWA (`https://klmpqaqa.github.io/change/`) using timings calibrated to your actual EST activity rhythm and revenue call windows.

---

## Step 0: Samsung S10 Battery & PWA Prep (2 Minutes)
1. Open `https://klmpqaqa.github.io/change/` in **Chrome** on your S10 → tap `⋮` → **Install app** (grant **Microphone** permission once).
2. Keep MacroDroid alive on Samsung One UI:
   - **Settings → Apps → MacroDroid → Battery → Unrestricted**
   - **Settings → Battery and device care → Battery → Background usage limits → Never sleeping apps** → add **MacroDroid**
3. In MacroDroid → **Variables**, add String variable `mentor_url` = `https://klmpqaqa.github.io/change/`

---

## All 11 Deep-Link URLs Built Into `index.html` (v5.0)

| Deep-Link URL | What Opens Automatically |
| :--- | :--- |
| `?mode=speak&autolisten=1` | Opens **Speak** and immediately starts listening (Bixby walkie-talkie) |
| `?mode=morning` | **Morning Wake-Up (Tracy):** Frog + Law of Three + 10-Goal check |
| `?mode=calls` | **Revenue Call-Block Launch (9:55 AM):** Opens Frog + Call Counter + *Do It Now!* cue |
| `?mode=hourly` | **60-Min Reality Check:** Opens 1-tap `INVESTED` / `SPENT` card |
| `?log=invested` | Silently logs current hour as **INVESTED** |
| `?log=spent` | Silently logs current hour as **SPENT** |
| `?mode=midday` | **1:00 PM Zero-Based Thinking:** Course-correction + 25-Min Silence option |
| `?mode=evening` | **7:00 PM Evening Audit (Rohn):** Daily Ledger + Revenue + Capability Question |
| `?mode=nightguard` | **10:00 PM Late-Night Firewall:** Parks shiny ideas & locks tomorrow's Frog so you don't tinker until 1 AM |
| `?mode=intercept` | **Distraction & Builder-Procrastination Shield:** Intercepts social media OR Replit/coding apps during call hours |
| `?mode=relapse` | **Phase 5 Never-Miss-Twice Recovery:** Zero-shame 2-minute restart |

---

## The 8 High-Retention MacroDroid Pro Macros (America/Toronto EST)

### Macro 1 — Physical Bixby Button = Instant Mentor Walkie-Talkie
- **Trigger:** Samsung Bixby Button (or Volume-Up Long Press)
- **Action:** `Open Website` → `{v=mentor_url}?mode=speak&autolisten=1`

### Macro 2 — Morning Wake-Up (Alarm Dismissed or 07:30 EST)
- **Trigger:** `Alarm Dismissed` (Constraint: 05:00–10:00, once/day)
- **Action 1:** `Speak Text` → *"Good morning. Lock in today's Frog and revenue reps before touching any new ideas."*
- **Action 2:** `Open Website` → `{v=mentor_url}?mode=morning`

### Macro 3 — 09:55 AM EST Prime Shop-Calling Launch *(Game Changer)*
- **Trigger:** `Day/Time` → Mon–Fri at **09:55**
- **Action:** `Display Notification` → *"5 min to prime shop-calling window (10:00–11:30). Presence is not production — dial first!"* → Tap opens `{v=mentor_url}?mode=calls`

### Macro 4 — Hourly 60-Minute Reality Check (08:00–21:00 EST)
- **Trigger:** `Regular Interval` → Every 60 minutes (Constraint: 08:00–21:00)
- **Action:** `Display Notification` with 3 quick buttons:
  - `INVESTED` → `{v=mentor_url}?log=invested`
  - `SPENT` → `{v=mentor_url}?log=spent`
  - `SPEAK` → `{v=mentor_url}?mode=hourly`

### Macro 5 — 1:00 PM EST Midday Zero-Based Thinking
- **Trigger:** `Day/Time` → Daily at **13:00**
- **Action:** `Display Notification` → *"Midday Reset: What are you doing today that you wouldn't start again?"* → Tap opens `{v=mentor_url}?mode=midday`

### Macro 6 — 7:00 PM EST Evening Revenue & Capability Ledger *(Matches Your 7 PM Peak)*
- **Trigger:** `Day/Time` → Daily at **19:00** (or Bedtime Charger Connected)
- **Action:** `Display Notification` → *"Evening Ledger: Did you invest today or spend it? Log deals & tomorrow's Frog."* → Tap opens `{v=mentor_url}?mode=evening`

### Macro 7 — 10:00 PM EST Late-Night Idea-Parking Shield *(Stops 22:00–01:00 Tinkering!)*
- **Trigger:** `Day/Time` → Daily at **22:00** (Constraint: Screen On)
- **Action:** `Open Website` → `{v=mentor_url}?mode=nightguard`
- **Why this matters:** Your past activity shows a heavy late-night spike (`22:00–01:00 EST`). This calm 10 PM intercept lets you park any idea in 5 seconds without starting a new project or stealing tomorrow's calling energy.

### Macro 8 — Dual Distraction Shield (Social Media + Builder-Procrastination Intercept)
- **Trigger:** `Application Launched` → Select **Instagram / TikTok / YouTube** AND **Replit / coding apps** during your **10:00–12:00 Revenue Call Block**!
- **Constraint:** Cooldown 30 minutes (never nags).
- **Action:** `Open Website` → `{v=mentor_url}?mode=intercept`
- **Result:** Calmly asks whether today's Frog and dials are finished — with a 1-tap **Park Idea & Return to Revenue Frog** button.
