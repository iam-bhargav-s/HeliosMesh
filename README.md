# HeliosMesh - Autonomous Urban Heatwave & AI-Grid Resilience Digital Twin

HeliosMesh is a full-stack TypeScript digital twin of an urban power grid under heatwave stress. It models transformer trips, indoor heat risk and rising AI compute load, then compares a passive emergency response with an optimizer that defers AI workloads, pre-cools buildings, draws on community batteries and EVs, and shields hospitals and senior wards from blackouts. Built with React and Express.


## 1. Problem Statement Alignment Matrix ("The Future We Need")

| Competition Requirement        | How HeliosMesh Addresses It                                                                                                       | Primary Implementation                                                                                      |
| :----------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| **Think Ahead (Next 5 Years)** | Models the 2026–2031 collision of hyperscale AI inference spikes and extreme wet-bulb heat domes on aging distribution grids.     | [scenarios.ts](src/engine/scenarios.ts), [networkData.ts](src/engine/networkData.ts)                        |
| **Identify the Impact**        | Quantifies indoor Wet-Bulb Globe Temperature (`WBGT`) lethality for elderly & dense-housing wards when blackouts cut HVAC.        | [thermal.ts](src/engine/thermal.ts), [CounterfactualLab.tsx](src/client/components/CounterfactualLab.tsx)   |
| **Imagine a Solution**         | 4-layer socio-thermal co-optimization: AI batch deferral, solar pre-cooling + BESS, EV V2G injection, and FLISR equity shielding. | [optimizer.ts](src/engine/optimizer.ts), [grid.ts](src/engine/grid.ts)                                      |
| **Build a Functional Product** | Full-stack TypeScript digital twin with Express API (`compression` + security headers), React lazy-loaded UI, and Policy Copilot. | [app.ts](src/server/app.ts), [App.tsx](src/client/App.tsx), [copilot.ts](src/engine/copilot.ts)             |
| **Demonstrate Future Impact**  | Deterministic paired counterfactual runner + 2026–2031 global city scaling simulator + downloadable Markdown Resilience Briefs.   | [simulator.ts](src/engine/simulator.ts), [FutureImpactView.tsx](src/client/components/FutureImpactView.tsx) |

---

## 2. Think Ahead: The 2026–2031 Problem

By 2029–2031, cities will face two exponential curves colliding on aging municipal distribution grids:

1. **Hyperscale AI Inference & Electrification Surges:** Distributed AI clusters, liquid-cooled data centers, and evening EV charging add steep, synchronized megawatt spikes during late-afternoon hours.
2. **Extreme Wet-Bulb Heat Domes:** Prolonged $43^\circ\text{C}$–$46^\circ\text{C}$ heat domes simultaneously **derate substation transformer thermal capacity** (IEEE C57.91 physics) and drive residential HVAC demand to maximum.

When a substation thermally trips during a heat dome, a power outage becomes a **rapid-onset indoor heatstroke emergency** for elderly, chronically ill, and dense-housing residents where indoor **WBGT** crosses $31^\circ\text{C}+$ within 60–90 minutes of HVAC loss.

---

## 3. Solution Architecture: Socio-Thermal Co-Optimization

```text
  Ambient Heat + Humidity + Solar + AI Compute Surge
                         │
        ┌────────────────┴────────────────┐
        ▼                                 ▼
  [Thermal Physics Kernel]         [Grid Power-Flow Kernel]
  • Stull Wet-Bulb Tw(Ta, RH)      • IEEE-inspired Transformer Derating
  • Indoor 1R1C Building RC Model  • Oil/Winding Hot-Spot Thermal Trip
  • Physiological WBGT Heat Risk   • Meshed Tie-Line Transfer & FLISR
        └────────────────┬────────────────┘
                         ▼
         [4-Layer Autonomous Dispatch Optimizer]
         1. AI Batch/Eval Compute Deferral (within SLA cap)
         2. Morning Solar Pre-Cooling + Community BESS Discharge
         3. Bidirectional EV V2G Fleet Injection (Min-SoC Protected)
         4. Equity-First Load Shielding (Hospitals & Senior Wards P5/P4)
            + Automated Cooling Shelter & Mobile Triage Dispatch
```

---

## 4. Quick Start & Verification

### Prerequisites

- Node.js 20+ and npm 10+

### Install & Run

```bash
npm install
npm run dev
```

- Frontend Studio: `http://localhost:5173`
- Backend API Server: `http://localhost:3001`

### Production Build & Start

```bash
npm run build
npm start        # Runs node dist/server/index.js
```

### Run Full Quality, Lint, Typecheck & Coverage Suite

```bash
npm run check    # Runs typecheck, ESLint (--max-warnings 0), Prettier check & 90%+ Vitest coverage
```

---

## 5. API Reference

| Endpoint         | Method | Description                                                           |
| :--------------- | :----: | :-------------------------------------------------------------------- |
| `/api/health`    | `GET`  | Health and service metadata                                           |
| `/api/topology`  | `GET`  | Urban substations, transmission lines, wards, and crisis scenarios    |
| `/api/scenarios` | `GET`  | List of 2029–2031 crisis scenarios                                    |
| `/api/simulate`  | `POST` | Runs paired counterfactual simulation for custom parameters/faults    |
| `/api/report`    | `POST` | Generates downloadable Markdown Resilience Impact Brief               |
| `/api/sweep`     | `POST` | Computes EV V2G & AI deferral Pareto sensitivity curves               |
| `/api/advisor`   | `POST` | Autonomous Policy Copilot diagnosing bottlenecks & optimal parameters |
