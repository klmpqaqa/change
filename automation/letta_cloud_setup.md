# Path A: 15-Minute Letta Cloud Setup (Autonomous 24-Month Memory)

Best when you want **deep, self-rewriting psychological memory** where the mentor continuously updates its understanding of your habits, excuses, and growth — **without touching Git or writing code**.

## Step-by-Step Setup

1. **Create your agent in Letta Cloud** (web dashboard) and pick your preferred reasoning model (GPT-4o / Claude / Gemini).
2. **Paste the Persona Block:**
   - Open your agent's Core Memory editor → `persona` block.
   - Copy and paste the full contents of [`../persona.md`](../persona.md).
3. **Paste the Living Human Block:**
   - Open the `human` block.
   - Copy and paste the full contents of [`../human_template.md`](../human_template.md).
   - *(Optional: If you already used the web app, click **Brain & Memory → Export `human.md`** and paste your real live profile straight in!)*
4. **Upload Distilled Knowledge Files (Archival Memory):**
   - Upload your distilled NotebookLM notes on Jim Rohn & Brian Tracy, plus [`../onboarding_interview.md`](../onboarding_interview.md) and [`../hourly_loop_prompts.md`](../hourly_loop_prompts.md) into the agent's **Data Sources / Archival Memory** directly from the Letta dashboard.
5. **Run the Day-1 Onboarding Interview:**
   - Start your first chat with:
     > *"Run the 10-question Day-1 Onboarding Interview from `onboarding_interview.md`, one question at a time. Write my answers directly into your `human` core memory block."*
6. **Connect Your Daily Voice Channel:**
   - Use Letta's web/mobile chat, or connect a lightweight Telegram/webhook bridge using the hourly prompts from [`../hourly_loop_prompts.md`](../hourly_loop_prompts.md) so it pings you during your 16 waking hours.

## Why It Pairs With This Repo
Keep this GitHub repo (`klmpqaqa/change`) as your **version-controlled master backup** and live web dashboard (GitHub Pages). Whenever you refine `persona.md` or export an updated `human.md` from the web app, you can paste it back into Letta anytime.
