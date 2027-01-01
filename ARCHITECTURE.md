# CrowdProof — Technical Architecture

This document defines the initial blueprint for CrowdProof's closed-loop neuro-symbolic crowd evacuation simulator.

---

## 1. Core Design Principles

1. **Deterministic verification:** The LLM never invents evacuation times, density numbers, or safety verdicts. Every metric is produced by the 2D physics simulator in the browser.
2. **Quota-efficient execution:** Agent physics runs 100% client-side at 60 FPS with zero API calls per frame. Gemini is called only on user actions and bounded optimization loops from the server.
3. **Strict server-side key isolation:** Client code talks only to `/api/*` endpoints. The server invokes Gemini via the official `@google/genai` SDK.
4. **Exploratory framing:** Every view clearly labels simulation outputs as exploratory estimates for learning and early layout exploration—not certified safety engineering.

---

## 2. Shared Data Schemas (TypeScript)

```ts
export interface Point2D {
  x: number; // meters
  y: number; // meters
}

export interface WallSegment {
  id: string;
  a: Point2D;
  b: Point2D;
  movable?: boolean;
}

export interface ExitDoor {
  id: string;
  a: Point2D;
  b: Point2D;
  widthMeters: number;
  blocked?: boolean;
}

export interface Obstacle {
  id: string;
  kind: "rect" | "circle" | "baffle";
  center: Point2D;
  width?: number;
  height?: number;
  radius?: number;
  rotationRad?: number;
  removable?: boolean;
}

export interface SpawnZone {
  id: string;
  x: number;
  y: number;
  width: number;
  height: number;
  agentCount: number;
}

export interface FloorPlan {
  id: string;
  name: string;
  bounds: { width: number; height: number }; // meters
  walls: WallSegment[];
  exits: ExitDoor[];
  obstacles: Obstacle[];
  spawnZones: SpawnZone[];
  constraints?: {
    maxAddedExits?: number;
    maxExitWidthMeters?: number;
    preserveWalls?: string[];
  };
}

export interface SimMetrics {
  totalAgents: number;
  evacuatedCount: number;
  remainingCount: number;
  evacuationTimeSec: number | null; // null if timed out
  t50Sec: number | null;
  t90Sec: number | null;
  peakDensityPerM2: number;
  maxQueueWaitSec: number;
  hotspots: Array<{ x: number; y: number; intensity: number }>;
  seed: number;
}

export interface AdversarialScenario {
  id: string;
  title: string;
  rationale: string;
  blockedExitIds: string[];
  addedObstacles?: Obstacle[];
}

export interface RedesignProposal {
  id: string;
  title: string;
  hypothesis: string;
  updatedPlan: FloorPlan;
  changesSummary: string[];
}
```

---

## 3. Deterministic 2D Social-Force Engine (Client)

- **Physics model:** Simplified Helbing-style social-force dynamics with fixed timestep `dt` and seeded PRNG for reproducible before/after comparisons:
  - **Desired velocity force:** Drives each agent toward the nearest unblocked exit opening along a simple wall-aware target vector.
  - **Agent-agent repulsion:** Smooth short-range elastic/exponential force preventing overlap and capturing arching/jamming at narrow doors.
  - **Wall & obstacle repulsion:** Distance-to-segment repulsion so agents slide cleanly along boundaries and deflect around baffles.
- **Performance target:** Uniform **spatial hash grid** (cell size ≈ `2 * interactionRadius`) keeping neighbor lookup near $O(N)$ for **500 agents at 60 FPS** in standard desktop browsers.
- **Telemetry:** Tracks cumulative congestion intensity on a coarse grid for live heatmap rendering, plus `t50`, `t90`, total evacuation time, and peak local density.
- **Fast headless mode:** Same step function runs without rendering so the app can evaluate baseline, stressed, and redesigned plans deterministically in milliseconds/seconds.

---

## 4. Server-Side Gemini API Endpoints

All routes live server-side, apply per-visitor rate limiting, validate inputs/outputs with strict schemas, and wrap Gemini calls with exponential backoff + random jitter on HTTP `429` / `503`.

| Endpoint | Model Role | Responsibility |
| :--- | :--- | :--- |
| `POST /api/parse-plan` | `Gemini 3.5 Flash-Lite` | Converts natural-language room description into a validated `FloorPlan` JSON object. |
| `POST /api/stress-test` | `Gemini Helium` | Inspects the `FloorPlan` + baseline `SimMetrics` and returns bounded `AdversarialScenario` hypotheses designed to expose bottlenecks. |
| `POST /api/redesign` | `Gemini Helium` + `Gemini Decision 2` | Proposes targeted `RedesignProposal` edits to improve evacuation metrics; `Decision 2` quickly screens proposals against physical and user-defined constraints before the browser re-simulates. |

> **Model ID Verification:** Exact live model identifiers are configured via environment variables (see `.env.example`) and must be verified against Google AI Studio before deployment. Deprecated models (`Gemini 4 Argon`, `Gemini 2.5 Flash`, `Gemini 2.5 Pro`) are never used.

---

## 5. Early Verification Milestones

1. **500-Agent Benchmark:** Confirm the deterministic browser simulator moves 500 agents smoothly at ~60 FPS and visibly reproduces bottleneck arching vs. improved flow (e.g., widened exit or baffle placement).
2. **Live Gemini Tool-Call Smoke Test:** Confirm a single real server-side call to `Gemini Helium` parses a plan or proposes a valid schema-checked stress-test edit and handles simulated `429`/`503` retries cleanly.
3. **Closed-Loop Demo Readiness:** Verify side-by-side Before vs. After simulation runs reproduce measurable differences with zero hardcoded keys and zero mocked API responses.
