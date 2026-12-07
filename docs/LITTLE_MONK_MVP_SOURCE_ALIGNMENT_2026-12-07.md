# Little Monk MVP — source-aligned implementation gate

Source: `Little_Monk_MVP_Build_Plan.pdf`, prepared for Omm, 5 December 2026 (four pages). This note is an implementation interpretation, not a replacement for the source.

## Product hypothesis (decision pending)
Will the selected target group return daily for reflection and one small Kaizen action, with AI remembering them? Target user group, problem statement and pilot success threshold require founder/team approval. The PDF's 40% day-seven retention is an **example placeholder**, not an agreed KPI.

## Scope and sequence
1. **Decide** one target group, one problem, one research question, one success metric.
2. **Content/safety gate:** Kaizen is the only fully approved principle. Do not add unreviewed principles to AI guidance. Coaching, not therapy; define distress handling and test responses.
3. **User journey:** Day 1 onboarding (goals/values); days 2–6 morning plan, evening reflection, one Kaizen action; day 7 weekly review.
4. **Architecture:** retain current website and existing `/api/chat`; simple state machine and one model wrapper with versioned prompts; structured profile, logs, weekly summaries, outcomes; approved sourced notes only; no vector retrieval, multi-agent swarm, WhatsApp or calendar integration in MVP.
5. **Security:** Supabase Auth and per-user RLS before saving real personal data; explicit consent, export, deletion; separate identity from reflections; review DPDP compliance with counsel.
6. **Test and pilot:** safety tests, ~5 trusted testers, then 10–20 pilot users. Measure return rate, reflection completion, action completion, perceived usefulness.

## Relationship to /experience
The `/experience` page in this draft PR is **an illustrative, stateless team showcase only**. It is not onboarding, a real seven-day schedule, AI memory, a weekly summary, or a pilot-ready MVP. Keep it separated from real user data and label its progress as illustrative. Do not merge/publish until team review.

## Next implementation slice
After approval of target users, success metric, content policy, and tech owner:
- Map the existing homepage, chat API, database schema and hosting;
- Write PRD, safety acceptance tests and the 7-day state-machine contract;
- Build consented onboarding and secure per-user storage;
- Implement morning/evening loop and weekly summary;
- Run safety and usability tests before a pilot.

## Open decisions
Target group; pilot success metric; V1 approved principles; AI budget/provider; Vercel/Supabase setup; product/content/technical ownership; review Satish's architecture if available.

## Deployment
GitHub Pages workflow deploys only `main`; this feature branch is not live. Do not alter homepage or deploy automatically.
