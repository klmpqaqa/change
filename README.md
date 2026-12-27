# Change — The 24-Month Daily Mentor (Jim Rohn & Brian Tracy)

A **retention-first, voice-enabled mentorship system** combining **Jim Rohn's** philosophical foundation of radical self-responsibility with **Brian Tracy's** high-accountability execution system — engineered specifically for **24-month adherence (85%+)** on a **Samsung Galaxy S10 + MacroDroid Pro**, while working seamlessly on desktop, Letta Cloud, or Make.com / n8n.

---

## What Makes v3.0 Stick Over 24 Months

1. **Thumb-First Mobile Command Center (`NOW` Tab):** Zero menu hunting. Opens straight to your **24-Month Journey Bar (Day X/730)**, **1-Tap Hourly Check (`INVESTED` / `SPENT`)**, **Today's #1 Frog + 25-Min Focus Timer**, **30-Day Discipline Rep (with 2-Minute Minimum Viable Rep fallback)**, and a giant thumb-zone **Voice Orb**.
2. **Today's Path Checklist — Three Deadlines, 100 Points:** Fifteen standards Jim Rohn and Brian Tracy hold for anyone regardless of circumstance, grouped into **Morning Launch (11:55 AM)**, **Afternoon Execution (5:00 PM)**, and **Evening Audit (9:00 PM)**. Each window carries its own mentor verdict. Morning standards come in **Standard, Lighter, and — on Monday, Wednesday and Friday — Stretch versions that all earn the same points**, so an easier morning never costs you, and a harder one is a choice rather than a rule. Wins score full points inside the window and half when logged late, and the day closes against an 85/100 "on the path" line with a 7-day average and path streak.
3. **Never-Miss-Twice Recovery Shield:** Missing a single day never triggers a shame reset to zero. The app surfaces a calm Phase 5 recovery banner with a 2-minute rep to keep your direction intact.
4. **Native MacroDroid Pro Deep-Link Engine:** Launch exact mentor states automatically from your S10's **physical Bixby button**, alarm dismiss, hourly notification buttons, bedtime charger plug-in, or a **Distraction Shield** when opening social media apps ([full S10 + MacroDroid Pro blueprint](automation/macrodroid_s10_blueprint.md)).
5. **Always-Growing Living Memory (`human.md`):** Tracks phase stall patterns, recurring excuses, hourly investment ratio, 10 goals, 30-day discipline graduations, and AI `[MEMORY_UPDATE]` notes — exportable anytime to **Letta Cloud** or **Google Docs**.
6. **Offline-First PWA (`manifest.json` + `sw.js`):** Installs to your S10 home screen with zero browser chrome and instant launch.
7. **Free-Form Journal + Growing Knowledge Base:** A searchable journal grouped by month that your mentors actually read — every entry is quoted back inside their advice, in the `Ask` action on a single entry, in their live system prompt, and inside `human.md`. Any video, book, or insight you find that you have not reflected on yet gets captured in **Journey → Brain → Add to Knowledge Base** (insight, source link, why it matters, and how it moves the $100K needle); it joins the 208 indexed principles as a citable source with no redeploy.
8. **Fool-Proof Backup (nothing lost to a dead phone or cleared site data):** Everything is stored on-device first, then copied off-device automatically. Connect a GitHub token once in **Journey → Brain → Data Safety** and every save is mirrored within seconds to a secret gist of your own holding both `change-backup.json` and `human.md` — so a lost, wiped, or replaced phone costs nothing but a `Restore From Cloud` tap on the new one. A guard banner appears on the Now screen whenever the last off-device copy is over a week old, manual JSON export is stamped and tracked, restoring from a file or the cloud is deep-merged and reversible with **Undo Last Restore**, and storage-persistence is requested so the browser is far less likely to evict your data.
9. **Shop Pipeline + Evidence Ledger (the antidote to "they won't do business with me"):** A call queue and record of what actually happened, built for the Lane #1 tire relay. Add shops with city, phone, and tier; each call ends in one tap (No answer, Conversation, Pilot offered, Said no) which sets the next touch date itself, so nothing depends on remembering. A counter tracks contacted / conversations / pilots / installs, and once the first conversation is logged the belief line stops saying "no conversations yet" and starts quoting the record back. The Evidence Log holds what the calls actually produced (an objection answered, a callback promised, a shop that listened), every entry flows into `human.md` and into the mentors' context, and the built-in playbook carries the 60-second opener, the five objections in the shop's own words, the one-page deal to put in writing, and a readiness check that says plainly whether the shop-facing promise is true yet.


---

## Repository Contents

| File | Purpose |
| :--- | :--- |
| `index.html` | **The Daily Mentor v3.0** — Thumb-first S10 PWA, Voice Orb, 5-Phase Engine, MacroDroid Pro deep links, free-form Journal with month grouping & search, Shop Pipeline with call queue & evidence ledger, user-grown Knowledge Base, and Living `human.md` Brain |
| `sw.js` | Offline-first Service Worker for instant PWA startup on Android |
| `manifest.json` | Standalone Web App Manifest for Samsung S10 home screen install |
| `USER_ADAPTATION_AUDIT.md` | Evidence-based audit adapting the mentor to your 700-day / $100K goal, EST peaks & failure modes |
| `persona.md` | Full 5-Phase Rohn + Tracy operating manual & autonomous memory rewrite rules |
| `knowledge/jim_rohn_core_library.md` | Distilled Jim Rohn mentor library from 11 core talks (uploadable to Letta Cloud / NotebookLM) |
| `knowledge/brian_tracy_core_library.md` | Distilled Brian Tracy mentor library from 8 core programs (uploadable to Letta Cloud / NotebookLM) |
| `knowledge/full_19_video_playbook.md` | **Complete 19-Video Playbook (208 principles)** — 10–11 points per video with *Why It Matters* & *What to Consider* |
| `knowledge/sales_and_income_scenarios.md` | Tactical playbooks for cold-call objections, follow-ups, Kijiji compliance, builder procrastination & qualification doubt |
| `knowledge/mentor_principles_db.json` | Machine-readable JSON database of all 208 principles for n8n, Make.com, or custom agents |
| `human_template.md` | Living `human.md` user profile & evolving memory block (journal reflections and captured knowledge append automatically on export) |
| `index.html` → Data Safety | **Backup engine:** local-first saves, automatic secret-gist cloud backup, manual JSON export/import with undo, and a stale-backup guard (no extra files or server required) |
| `onboarding_interview.md` | 10-question Day-1 Baseline Audit & 10-Goal Onboarding Interview script |
| `hourly_loop_prompts.md` | Morning, Hourly, Midday, Evening, and Phase 5 prompts |
| `automation/macrodroid_ai_builder_prompt.md` | **MacroDroid Pro AI Builder Spec:** Copy-paste prompts to generate all 12 native macros (14+ daily touches × 24 months) |
| `automation/gear_s3_macrodroid_million_dollar_setup.md` | **$1M Wrist Consigliere Blueprint:** Samsung Gear S3 (Tizen) + Galaxy S10 + MacroDroid Pro 10-Macro Suite + Direct Gemini HTTP Payload |
| `automation/macrodroid_s10_blueprint.md` | **6 ready-to-build MacroDroid Pro macros for Samsung Galaxy S10** |
| `automation/letta_cloud_setup.md` | 15-minute Letta Cloud dashboard setup guide |
| `automation/n8n_make_setup.md` | 15-minute Make.com / n8n + Google Docs + Telegram setup guide |
| `.github/workflows/deploy-pages.yml` | Auto-deploys `index.html` to GitHub Pages on push to `main` |

---

## Quick Start (Samsung Galaxy S10 + GitHub Pages)

1. Push this repo to `https://github.com/klmpqaqa/change` and enable **Settings → Pages → Source: GitHub Actions**.
2. Open `https://klmpqaqa.github.io/change/` in **Chrome** on your Samsung S10 → tap `⋮` → **Install app**.
3. Follow [`automation/macrodroid_s10_blueprint.md`](automation/macrodroid_s10_blueprint.md) (or open **Journey → MacroDroid** inside the app) to copy your exact deep-link URLs into MacroDroid Pro.
