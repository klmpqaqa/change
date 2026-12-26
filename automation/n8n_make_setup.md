# Path B: 15-Minute Visual Setup (Make.com / n8n + Google Docs + Telegram)

Best when you want a **visual drag-and-drop workflow** and want to open a single **Google Doc** anytime to see and edit exactly what your mentor thinks of your progress.

## What You Need
- **Make.com** or **n8n** (visual workflow builder)
- **Telegram** (create a private bot via `@BotFather` — takes 2 minutes; supports **voice notes!**)
- **Google Docs** (1 doc named `Mentor Memory — Human Profile`, initialized with `../human_template.md`)
- **OpenAI / Gemini / Anthropic** API node (your preferred model)

## 3 Simple Visual Workflows

### Workflow 1: Incoming Message / Voice Note (Real-Time Coaching)
1. **Trigger:** Telegram `Watch Updates` (text or voice note).
2. *(If voice note)* **Whisper / Speech-to-Text node** → converts audio to text.
3. **Google Docs — Get Content:** reads your live `Mentor Memory — Human Profile` doc.
4. **LLM Node:**
   - System prompt = contents of [`../persona.md`](../persona.md)
   - User context = contents of the Google Doc + incoming message.
   - Ask the model to return JSON or separate reply text + `MEMORY_UPDATE:` line.
5. **Google Docs — Append / Update:** if `MEMORY_UPDATE:` is non-empty, append a dated bullet to the bottom of your Google Doc so memory grows automatically.
6. **Telegram — Send Message** *(optional TTS node for voice reply!)*.

### Workflow 2: Hourly 60-Minute Reality Check (16 Waking Hours)
1. **Schedule Trigger:** Every 60 minutes, filtered to your waking window (e.g., `07:00–22:00 America/Toronto`).
2. **Router by Hour:**
   - First waking hour → prompt #1 (*Morning Wake-Up — Brian Tracy*) from [`../hourly_loop_prompts.md`](../hourly_loop_prompts.md)
   - Midday hour (e.g., 13:00) → prompt #3 (*Zero-Based Thinking*)
   - Last waking hour → prompt #4 (*Evening Audit — Jim Rohn*)
   - All other waking hours → prompt #2 (*Hourly 60-Minute Reality Check*)
3. **Google Docs — Get Content** → **LLM Node** → **Telegram Send Message**.

### Workflow 3: Weekly Board Review (Sundays at 7:00 PM)
1. **Schedule Trigger:** Weekly (Sunday evening).
2. **Google Docs — Get Content** → **LLM Node** asking for:
   - Invested vs. Spent ratio
   - Active 30-day discipline status (Day X/30)
   - Top recurring excuse spotted this week
   - Recommended Rohn vs. Tracy tone shift for next week
3. **Append summary** to Google Doc + **Send to Telegram**.
