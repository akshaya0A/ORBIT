# Orbit — Your Life, on Autopilot

*Concept, brand, and engineering build spec for an AI everyday assistant built as a connected crew of specialized agents.*

---

## 1. The one-line pitch

**Orbit is a personal AI assistant that isn't one bot — it's a small crew of specialized agents (a Planner, a Money agent, a Coach, a Chef, a Focus agent) that talk to each other and quietly run the boring parts of your day.**

You talk to Orbit like a friend. Behind the scenes, the right specialist picks up the task, pulls in others when needed, and hands you back a finished answer — a booked plan, a sorted budget, a workout, a meal, a decision made.

The wedge that makes it *feel* new: most "AI assistants" are a single chat box. Orbit shows you the **crew working** — you watch a Planner hand off to a Money agent, who checks with your Chef, who replies. It's the difference between texting one overworked friend and having a tiny team on retainer.

---

## 2. Why this can win (market angle)

- **The category is proven but the experience is generic.** People already pay monthly for AI. The differentiation is no longer "can it answer" — it's *trust, personality, and follow-through*. Orbit competes on **doing**, not chatting.
- **Everyday-life beats work-only.** Work assistants are crowded. The "run my personal life" lane — meals, money, plans, habits, errands — is under-served and has huge teen-to-adult reach.
- **Teens adopt for the vibe, adults stay for the utility.** The crew concept, the aesthetic, and shareable "my Orbit did this" moments drive teen virality; budgeting, planning, and habit follow-through drive adult retention and willingness to pay.
- **A brand, not a feature.** Single-purpose AI tools get copied. A *named crew with personalities* is a brand people feel loyalty to — that's the moat.

> Positioning note: keep market claims you make to investors grounded in current, cited data (pull fresh numbers before any pitch). This doc focuses on product and build; treat the market framing above as the qualitative thesis to validate.

---

## 3. Brand identity

**Name:** Orbit
**Tagline:** *Your life, on autopilot.*
**Metaphor:** You are the center. Your agents orbit you — always circling, always ready, never in your face.

**Personality:** Calm, capable, a little witty. Never hype-y. Orbit is the friend who has their life together and makes you feel like you do too.

**Voice rules:**
- Short sentences. Confident, warm, never robotic.
- Never say "As an AI…". The crew has names and speaks like people.
- Celebrate small wins quietly. No confetti spam.

**Visual system — minimalist, monochrome + one signal color:**

| Token | Value | Use |
|---|---|---|
| Ink | `#0B0B0C` | Text, dark surfaces |
| Paper | `#FAFAF7` | Light background |
| Fog | `#EDEDE8` | Cards, dividers |
| Slate | `#6B6B70` | Secondary text |
| **Signal** | `#5B5BD6` (indigo) | The one accent — active agent, primary action |

- Typography: one clean geometric sans (e.g. Inter / SF). Big, quiet headers. Generous whitespace.
- Motion: soft, physical, slow. Agents "orbit" in with gentle spring animations. Nothing flashes.
- Icon language: each agent = one simple glyph in a circle. Consistent, monochrome, accent only when active.

**The agents (the crew):**

| Agent | Owns | Personality |
|---|---|---|
| **Nova** (Planner) | Calendar, plans, reminders, logistics | Organized, decisive |
| **Cash** (Money) | Budget, subscriptions, split bills, saving | Blunt, protective of your wallet |
| **Sol** (Coach) | Habits, fitness, motivation, focus | Encouraging, steady |
| **Fig** (Chef) | Meals, groceries, recipes from what you have | Playful, resourceful |
| **Echo** (Concierge) | Answers, bookings, research, "just handle it" | Fast, unflappable |

Orbit itself is the "conductor" that routes you to the right agent and coordinates handoffs.

---

## 4. Signature features (the "wow")

1. **Watch the crew work.** Ask something cross-domain ("plan a cheap date night Friday") and see Nova → Cash → Fig hand off in a live thread, then deliver one clean plan. This is the demo that sells the app.
2. **Morning Orbit.** A 15-second daily brief: today's plan, money nudge, one habit, one meal idea — assembled by the whole crew overnight.
3. **"Just handle it."** One button that turns a vague ask into a done thing: Echo drafts, books, or prepares; you approve with one tap.
4. **Memory that's actually yours.** Orbit remembers your preferences, budget, goals, and people — and you can see and edit that memory (privacy as a feature, not a footnote).
5. **Shareable wins.** Auto-generated, beautiful "my week with Orbit" cards (spend saved, streak, plan crushed) — organic teen growth engine.

---

## 5. Monetization (how it makes money)

**Freemium subscription is the core.**

- **Free (Orbit Lite):** one active agent's worth of help per day, capped AI usage, basic memory. Enough to fall in love, not enough to run your life.
- **Orbit+ ($8.99/mo or $59/yr):** full crew, unlimited routing, Morning Orbit, "just handle it," full memory, share cards.
- **Orbit Family ($14.99/mo):** shared budget + plans across up to 5 people. High retention, higher LTV, natural for the teen-to-adult household.

**Secondary revenue (opt-in, never creepy):**
- Affiliate on genuine recommendations (groceries via Fig, deals via Cash) — disclosed, user-benefiting only.
- Premium integrations pack (advanced calendar, banking sync, travel) as an add-on.

**Why it holds up:** subscription aligns incentive with usefulness; the crew creates multiple daily touchpoints (money, meals, plans) which is what drives low churn. Avoid ads in the core loop — they'd break the calm brand.

---

## 6. Product architecture — the connected crew

This is the heart of your "many agents, each a role, connected together" idea. Orbit is a **multi-agent system** with a single conductor.

```
                         ┌──────────────────────────┐
        You  ─────────►  │   Orbit Conductor        │
                         │  (router + orchestrator) │
                         └───────────┬──────────────┘
              routes intent + shared context to the right agent(s)
        ┌───────────┬──────────────┼───────────────┬──────────────┐
        ▼           ▼              ▼               ▼              ▼
     Nova        Cash            Sol             Fig           Echo
   (Planner)   (Money)         (Coach)         (Chef)      (Concierge)
        └───────────┴──────────────┴───────────────┴──────────────┘
                          shared memory + tools
        (calendar, budget store, habits, pantry, web/search, bookings)
```

**How it works, step by step:**
1. **Conductor** receives your message, classifies intent, and loads relevant memory (your prefs, budget, goals).
2. It **routes** to one primary agent, or opens a **handoff chain** for cross-domain asks.
3. Each agent has its own **system prompt (its personality + rules), its own tools, and read/write scope on shared memory.**
4. Agents pass a **structured context object** (not raw chat) to each other, so handoffs are clean and auditable.
5. The conductor **merges** the crew's outputs into one human reply and shows the working thread if the user wants to peek.

**Why this design (senior-engineer rationale):**
- **Specialization beats one giant prompt.** Smaller, role-scoped prompts are more reliable, cheaper, and easier to evaluate.
- **Isolation = safety.** Cash can touch money data; Fig cannot. Least-privilege per agent.
- **Composability.** Add a new agent (e.g. Travel) without touching the others.
- **Observability.** Every handoff is logged, so you can debug and improve each role independently.

---

## 7. Technical spec

### 7.1 Frontend (iOS + Android from one codebase)
- **Framework:** React Native + Expo (single codebase → App Store + Google Play; fast OTA updates). Alternative: Flutter if you prefer Dart.
- **State/data:** TanStack Query for server state, Zustand for local UI state.
- **Design system:** tokens above, componentized; dark/light from the same primitives.
- **Realtime:** WebSocket/SSE stream so the "crew working" thread animates as agents respond token-by-token.
- **Offline-friendly:** cache last brief and memory locally so the app opens instantly.

### 7.2 Backend
- **API layer:** Node.js (NestJS) or Python (FastAPI). Typed, documented (OpenAPI).
- **Agent orchestration:** an orchestrator service that implements the Conductor + agent graph. Use a framework (e.g. LangGraph / a lightweight custom state machine) so handoffs are explicit and testable.
- **Model routing:** route cheap/simple turns to a small fast model, complex/multi-agent turns to a frontier model. This controls cost — your biggest variable expense.
- **Data:**
  - Postgres (users, subscriptions, structured memory: budget, habits, plans).
  - A vector store (pgvector) for semantic memory/preferences.
  - Redis for sessions, rate limits, and the live agent event bus.
- **Jobs:** a queue (BullMQ / Cloud Tasks) for Morning Orbit generation and "just handle it" background work.
- **Payments:** RevenueCat on top of App Store / Google Play billing (handles cross-platform subscriptions, trials, receipts).
- **Infra:** containerized (Docker), deploy on a managed platform (Fly.io / Render to start, AWS/GCP to scale). Managed Postgres + Redis.

### 7.3 Security & privacy (non-negotiable, especially with minors + money)
- **Auth:** OAuth/OpenID (Apple, Google sign-in) + secure token storage in the device keychain/keystore. No passwords stored by you if you use social login.
- **Transport & storage:** TLS everywhere; encryption at rest for the DB; sensitive fields (financial, personal memory) encrypted at the field level with keys in a managed KMS.
- **Least privilege:** each agent gets a scoped token; the Money agent's data is not readable by others. Backend enforces per-agent authorization, not just the client.
- **Secrets:** never in the app bundle; use a secrets manager. All model/API keys live server-side — the app never calls the AI provider directly.
- **PII & memory:** user-visible, user-editable, user-deletable memory. One-tap "forget this." Export + delete account (GDPR/CCPA ready).
- **Minors:** age gate; restricted data collection and no behavioral ads for under-18; parental controls in Family plan. Comply with COPPA/relevant regs — get legal review before launch.
- **Abuse & safety:** input/output moderation on the model layer; rate limiting; prompt-injection defenses (treat tool outputs and web content as untrusted; never let them override system rules).
- **Payments:** you never touch card data — billing goes through the App Store / Google / RevenueCat. No money movement initiated by agents without explicit user confirmation.
- **Observability:** structured logging, per-agent tracing, and alerting — but scrub PII from logs.

### 7.4 What controls your costs (read this twice)
AI inference is the main variable cost. Protect margin with: model routing (small model for most turns), caching, per-tier usage caps, streaming to reduce retries, and aggressive prompt trimming. Model your unit economics per active user *before* scaling paid acquisition.

---

## 8. Your build plan — a crew of coding agents, each with a role

You asked to build this by giving each agent a role and connecting them. Here's how to structure a **team of AI coding agents** (e.g. in Claude Code / an agent SDK) to build Orbit — mirroring how Microsoft/Apple/Google teams split ownership:

| Coding agent | Role & ownership | Hands off to |
|---|---|---|
| **Architect agent** | Owns the spec, data models, API contracts, and the agent-graph design. Produces the interfaces everyone builds against. | All others (source of truth) |
| **Backend agent** | Builds the API, orchestrator, Conductor + the 5 product agents, DB schema. | QA, Security |
| **Frontend agent** | Builds the React Native app, design system, the live "crew working" UI. | QA |
| **Agent-logic agent** | Writes and tunes each product agent's prompt, tools, and handoff contracts; builds evals. | Backend |
| **Security agent** | Reviews auth, encryption, least-privilege, prompt-injection defenses, payments. | Blocks release |
| **QA agent** | Writes tests, runs the app, checks flows on iOS + Android, files bugs. | Backend/Frontend |
| **Orchestrator (you + a lead agent)** | Sequences the work, integrates outputs, resolves conflicts, owns the roadmap. | — |

**Connect them via a shared contract:** a single repo with an `/spec` folder (API + data + agent contracts) that the Architect owns and everyone reads. Agents communicate through that spec + the task board, exactly like the product's own agents communicate through a shared context object. Same pattern, two levels.

**Suggested phase order:** Architect writes contracts → Backend + Agent-logic build the Conductor and one agent (Nova) end-to-end → Frontend wires the live thread → prove one full loop → add the other agents → Security + QA gate → beta.

---

## 9. 90-day roadmap (lean)

- **Weeks 1–3 — Spine.** Auth, one agent (Nova) end-to-end, the live "crew working" UI, memory store. Prove the magic loop.
- **Weeks 4–7 — Crew.** Add Cash, Sol, Fig, Echo. Conductor routing + handoffs. Morning Orbit.
- **Weeks 8–10 — Money & polish.** Subscriptions via RevenueCat, share cards, onboarding, empty states.
- **Weeks 11–13 — Harden & beta.** Security review, evals per agent, TestFlight + Play beta, 50–100 users, watch retention and cost-per-user.

**Launch KPIs to watch:** D1/D7/D30 retention, % who trigger a cross-agent handoff (the aha moment), free→paid conversion, and gross margin per active user.

---

## 10. Risks & honest cautions

- **Cost blowout** if you don't route models and cap usage — this kills AI apps quietly. Instrument it from day one.
- **Trust with money + minors** raises real legal obligations (COPPA, financial regs). Budget for legal review before public launch.
- **"Assistant" is crowded** — your defensibility is brand + the crew experience + memory quality, not the base model. Invest there.
- **Scope creep** — five agents is already ambitious. Ship one agent that feels magic before building all five.

---

*Next: an interactive prototype of Orbit's home screen and the live "crew working" experience, built to open on your phone.*
