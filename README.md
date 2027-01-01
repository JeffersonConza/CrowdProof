# CrowdProof

> Gemini stress-tests your floor plan with live crowd evacuation physics, pinpoints bottlenecks, and iteratively redesigns safer layouts.

Built newly from scratch for **Build the future with the Gemini API: New Year Virtual Hackathon** (Dec 31, 2026 – Jan 10, 2027), hosted by Google DeepMind & Cerebral Valley.

- **Focus Area:** Science and discovery
- **Status:** Early scaffold — active build in progress
- **License:** [MIT](LICENSE)

> **Exploratory Simulation Disclaimer:** CrowdProof is an exploratory crowd-dynamics simulator and educational planning tool. It does **not** certify architectural compliance, fire safety codes, or life-safety designs. Always consult qualified safety engineers and local regulations for real-world spaces.

---

## Why CrowdProof?

Small schools, community halls, neighborhood workshops, and local event organizers rarely have access to professional evacuation modeling software. A minor layout decision—door placement, narrow corridor, or an unblocked pillar—can dramatically change evacuation flow and congestion under stress.

CrowdProof pairs **runtime Gemini API reasoning** with a **deterministic 2D physics engine running in the browser** so anyone can describe or sketch a room, watch 500 agents evacuate in real time, and let Gemini try to *break* and *improve* the layout before people ever walk inside.

---

## How It Works (Closed-Loop Neuro-Symbolic Architecture)

```text
Text description or canvas edits
        │
        ▼
[1] Gemini 3.5 Flash-Lite ──► Validated structured FloorPlan JSON
        │
        ▼
[2] Deterministic 2D Social-Force Simulator (in-browser, 500 agents)
        │  Measures evacuation time, peak density, congestion hotspots
        ▼
[3] Gemini Helium (adversarial & redesign agent)
        │  Proposes failure scenarios (e.g., blocked exit) & layout fixes
        ▼
[4] Gemini Decision 2 (constraint gate)
        │  Fast check rejecting proposals that violate layout rules
        ▼
Re-simulate & compare Before vs. After side-by-side
```

1. **Floor Plan Parsing (`Gemini 3.5 Flash-Lite`):** Converts natural-language room descriptions into a strict, validated `FloorPlan` JSON schema (alongside direct interactive canvas editing).
2. **Adversarial Stress-Testing & Redesign (`Gemini Helium` + Browser Physics):** Gemini proposes realistic failure scenarios (such as a blocked exit or pinched choke point), triggers the deterministic 2D social-force simulator to measure evacuation time and congestion heatmaps, then proposes targeted edits (exit widening/repositioning, flow-smoothing baffles) and re-simulates to verify improvement.
3. **Constraint Gate (`Gemini Decision 2`):** Rapidly filters proposed edits against physical and user-defined constraints before running full verification simulations.

All quantitative metrics come from the **deterministic simulation engine**, never hallucinated by the LLM. See [ARCHITECTURE.md](ARCHITECTURE.md) for schemas, physics design, and API contracts.

---

## Security & API Key Posture

- All Gemini API calls are routed through a **server-side backend proxy** using the official `@google/genai` SDK.
- API keys live exclusively in `.env.local` / deployment environment secrets—never committed to Git and never bundled into client code.
- Uses restricted API keys / Google AI Studio Authorization keys on current models (avoiding deprecated `Gemini 4 Argon`, `Gemini 2.5 Flash`, and `Gemini 2.5 Pro`).
- Includes per-visitor rate limiting and exponential backoff with random jitter on HTTP `429` / `503` responses.

---

## Roadmap

- **Phase 1 — Core Vertical Slice:** Deterministic 2D social-force simulator (500 agents at 60 FPS), structured `FloorPlan` schema, live server-side Gemini tool-calling smoke test, and interactive before/after comparison view.
- **Phase 2 — Refinement & Guardrails:** Adversarial stress-test presets, `Decision 2` constraint gating, prompt tuning, per-visitor rate limits, and clean responsive canvas UI.
- **Phase 3 — Deployment & Verification:** Public no-paywall deployment, incognito QA, secret scan, and a 60–120 second English demo video.

---

## Local Setup

Setup instructions and scripts will be added with the initial application scaffold in the next commits. Copy `.env.example` to `.env.local` and supply a restricted server-side `GEMINI_API_KEY` when running locally.
