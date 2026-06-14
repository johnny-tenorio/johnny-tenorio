### Hi, I'm Johnny — I build AI voice agents and the automation behind them

I run JellyFuse, building AI voice agent systems for local service businesses — receptionists that answer calls, qualify leads, check calendar availability in real time, and book appointments. The repos below are real workflows pulled from production (credentials and account-specific IDs removed).

---

### AI agent backend

**[n8n-voice-agent-backend](https://github.com/JohnnyTenorio-JellyFuse/n8n-voice-agent-backend)** — the core architecture: a single webhook handling two distinct cases — live tool calls during a phone conversation (checking calendar availability in real time) and post-call transcript processing (extracting structured data, updating a CRM, branching into booking confirmation or follow-up). This dual-path pattern is the template behind every client agent I build.

**[n8n-client-automation-plumbing](https://github.com/JohnnyTenorio-JellyFuse/n8n-client-automation-plumbing)** — that same template adapted into two sellable tiers for a plumbing client: a lightweight "don't miss a call" Starter plan, and a full Growth plan with calendar booking, urgency classification, and CRM logging. Includes the agent's system prompt and a setup guide.

**[n8n-jellyfuse-automations](https://github.com/JohnnyTenorio-JellyFuse/n8n-jellyfuse-automations)** — the operations pipeline that runs around the agents: lead intake, automated proposal generation, a multi-day follow-up sequence, and testimonial collection, all backed by Notion.

---

### Other projects

I also build local-first web apps — vanilla JS, no framework, zero-dependency Node servers. These show the same care for clean state management and readable code at a smaller scale:

- **[fitcore](https://github.com/JohnnyTenorio-JellyFuse/fitcore)** — a multi-view fitness tracking app ([live demo](https://fitcore-swart.vercel.app/))
- **[nutrition-planner](https://github.com/JohnnyTenorio-JellyFuse/nutrition-planner)** — a nutrition/meal-planning app plus React UI prototypes ([live demo](https://nutrition-planner-eight.vercel.app/))
- **[task-tracker](https://github.com/JohnnyTenorio-JellyFuse/task-tracker)** — a single-file to-do app with inline editing and XSS-safe rendering ([live demo](https://task-tracker-livid-five.vercel.app/))

---

Every n8n export here was used in production. Credentials, database IDs, and account-specific identifiers have been replaced with placeholders — the logic and architecture are real.
