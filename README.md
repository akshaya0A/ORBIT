<div align="center">

# ◎ Orbit

### Your life, on autopilot.

*An AI everyday assistant that isn't one bot — it's a small crew of specialized agents that talk to each other and quietly run the boring parts of your day.*

![Status](https://img.shields.io/badge/status-concept%20%2B%20prototype-5B5BD6)
![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20Android-0B0B0C)
![Prototype](https://img.shields.io/badge/prototype-HTML%2FJS-EDEDE8)
![License](https://img.shields.io/badge/license-proprietary-6B6B70)

</div>

---

## Overview

Most "AI assistants" are a single chat box. **Orbit is a crew.** You talk to it like a friend; behind the scenes a **Conductor** routes your request to the right specialist agent — and pulls in others when a task crosses domains. You watch the handoffs happen and get back one finished answer: a booked plan, a sorted budget, a workout, a meal, a decision made.

The wedge: it's the difference between texting one overworked friend and having a tiny team on retainer.

## The crew

| Agent | Role | Owns |
|-------|------|------|
| **Nova** | Planner | Calendar, plans, reminders, logistics |
| **Cash** | Money | Budget, subscriptions, splitting bills, saving |
| **Sol** | Coach | Habits, fitness, focus, motivation |
| **Fig** | Chef | Meals, groceries, recipes from what you have |
| **Echo** | Concierge | Answers, bookings, research — "just handle it" |

A **Conductor** service classifies intent, loads your memory, routes to the right agent(s), coordinates handoffs, and merges the crew's outputs into one human reply.

## Signature features

- **Watch the crew work** — cross-domain asks show live agent handoffs, then one clean plan.
- **Morning Orbit** — a 15-second daily brief assembled by the whole crew overnight.
- **"Just handle it"** — one tap turns a vague ask into a done thing.
- **Memory that's yours** — user-visible, editable, deletable. Privacy as a feature.
- **Shareable wins** — beautiful weekly recap cards; the organic growth engine.

## Architecture

```
                    ┌──────────────────────────┐
   You  ─────────►  │   Orbit Conductor        │
                    │  (router + orchestrator) │
                    └───────────┬──────────────┘
         routes intent + shared context to the right agent(s)
   ┌───────────┬──────────────┼───────────────┬──────────────┐
   ▼           ▼              ▼               ▼              ▼
 Nova        Cash            Sol             Fig           Echo
(Planner)   (Money)        (Coach)         (Chef)      (Concierge)
   └───────────┴──────────────┴───────────────┴──────────────┘
                     shared memory + tools
   (calendar, budget store, habits, pantry, web/search, bookings)
```

Each agent has its own scoped system prompt, its own tools, and least-privilege read/write access to shared memory. Agents pass a **structured context object** between each other, so every handoff is clean and auditable.

## Tech stack

| Layer | Choice |
|-------|--------|
| Mobile (iOS + Android) | React Native + Expo |
| API | Node.js (NestJS) or Python (FastAPI), OpenAPI-typed |
| Orchestration | Conductor + agent graph (LangGraph / custom state machine) |
| Data | Postgres + pgvector (memory), Redis (sessions, event bus) |
| Jobs | BullMQ / Cloud Tasks (Morning Orbit, background work) |
| Payments | RevenueCat over App Store / Google billing |
| Infra | Docker on Fly.io / Render → AWS/GCP at scale |

**Security first:** OAuth (Apple/Google) sign-in, TLS everywhere, field-level encryption for financial/personal data via managed KMS, per-agent authorization, server-side model keys, prompt-injection defenses, and full GDPR/CCPA export + delete. Age-gating and COPPA compliance for under-18 users.

## Repository contents

```
.
├── Orbit_Prototype.html            # Interactive mobile prototype — open in any browser
├── Orbit_Concept_and_Build_Spec.md # Full concept, brand, monetization & engineering spec
└── README.md
```

## Try the prototype

Open `Orbit_Prototype.html` in any mobile or desktop browser — no build step, no dependencies.

1. Go to the **Ask** tab.
2. Tap a suggestion like *"Plan a cheap date night Friday"*.
3. Watch the Conductor route to **Nova → Cash → Fig**, hand off live, and deliver one merged plan.

## Monetization

- **Free (Orbit Lite)** — one agent's worth of help per day; enough to fall in love.
- **Orbit+ ($8.99/mo or $59/yr)** — full crew, Morning Orbit, "just handle it," full memory.
- **Orbit Family ($14.99/mo)** — shared budget + plans for up to 5 people.

## Roadmap

- **Weeks 1–3 — Spine:** auth, Nova end-to-end, the live "crew working" UI, memory store.
- **Weeks 4–7 — Crew:** add Cash, Sol, Fig, Echo; Conductor routing + Morning Orbit.
- **Weeks 8–10 — Money & polish:** subscriptions, share cards, onboarding.
- **Weeks 11–13 — Harden & beta:** security review, per-agent evals, TestFlight + Play beta.

See [`Orbit_Concept_and_Build_Spec.md`](./Orbit_Concept_and_Build_Spec.md) for the complete spec, including the multi-agent build plan.

---

<div align="center">
<sub>Orbit — calm, capable, a little witty. Built as a crew.</sub>
</div>
