# Hemodynamics Studio v0.2 — Implementation-First Design Brief for Local Codex

Date: 2026-05-29  
Target: local Codex implementation on the current `cardio-webapp` / TypeScript preview engine codebase  
Status: Opinionated implementation plan, not a full product strategy  
Primary goal: prove one strong clinical learning/simulation experience before building platform features

---

## 0. Executive Decision

Do **not** start by building the full AI-native platform.

Do **not** start by migrating to Next.js.

Do **not** start by building Create, Community, MCP, API, or a Notion-like editor.

For the first implementation pass, use the current **Vite + React + TypeScript + Web Worker + `modelCore.ts`** app as the base and reshape it into a focused case-based Workbench.

The first success condition is:

> A user can open an **Anterior AMI** case, compare **Normal / AMI / AMI + Dobutamine**, view **PV loop + pressure waveforms + output metrics**, and read a **static explanatory note** that makes the mechanism clear.

This is the core product. Everything else is secondary.

---

## 1. Product Definition

Hemodynamics Studio is an interactive clinical physiology workspace.

It should help users understand cardiovascular dynamics through:

- clinical cases
- scenario branches
- clinical controllers
- PV loop
- pressure waveforms
- flow waveforms later
- output metrics
- explanatory notes
- model limitations

The product is eventually AI-native, but the first implementation should not rely on real LLM behavior.

For now, AI-native means:

- simple intent box
- deterministic routing suggestions
- case/lesson recommendations
- future-compatible data structures

It does **not** mean:

- real LLM calls
- LLM-generated cases
- LLM parameter tuning
- MCP server
- autonomous execution

---

## 2. Existing Codebase Assessment

The uploaded `cardio-webapp` code is more valuable than the earlier generic design assumed.

It already has:

- `src/sim/modelCore.ts`
- `src/sim/protocol.ts`
- `src/sim/sim.worker.ts`
- `src/components/WaveformCanvas.tsx`
- `src/components/MetricGrid.tsx`
- clinical-ish controls in `App.tsx`
- Web Worker simulation loop
- active-stress / elastance heart model switch
- graph-based circulation core
- pressure-state venous nodes
- dynamic valve states
- waterfall / collapsible edge hooks

Therefore v0.1 should **refactor around the existing engine**, not replace it.

### Keep

- Vite app
- Web Worker simulation pattern
- `ModelCore`
- `SimSample`
- `SimMetrics`
- Canvas rendering approach
- simple CSS or Tailwind-like calm workspace styling

### Refactor

- `App.tsx` should no longer be a raw simulator dashboard.
- It should become an app shell with pages:
  - Home
  - Cases
  - Case Detail
  - Workbench
  - Learn
- Controls should be case/branch aware.
- Worker protocol should support case branch batch runs.

### Do not do yet

- Next.js migration
- backend
- editor
- free pane layout
- external API
- actual AI

---

## 3. Why Vite First, Not Next.js First

Long-term, Next.js may be appropriate for a content-heavy site with public lessons, cases, API docs, auth, and community.

But the immediate bottleneck is not routing or SSR. The immediate bottleneck is proving the core experience:

```text
case → branch comparison → PV loop/waveform/output → note explanation
```

The current Vite app already runs the engine in a worker and can be modified quickly. Migrating to Next.js before proving the Workbench risks spending time on framework plumbing instead of product value.

### Rule

For v0.1–v0.2:

```text
Use current Vite app.
Use React Router or lightweight internal route state.
Keep engine in worker.
Build the case-based Workbench.
```

For v0.3+:

```text
Re-evaluate Next.js migration if public content, auth, SEO, API docs, or community become active priorities.
```

---

## 4. The Product Slice to Build First

### v0.1 product slice

```text
Home
  ↓
Cases
  ↓
Anterior AMI Case Detail
  ↓
Workbench
  ↓
Compare Normal / AMI / AMI + Dobutamine
  ↓
PV loop + AoP/LVP/LAP waveform + metrics + static note
```

### v0.1 screens

```text
/
/cases
/cases/anterior-ami
/workbench/anterior-ami
/learn/pv-loop-basics
```

If using React Router, implement these routes. If avoiding a dependency, implement equivalent app state. React Router is preferred if the app is already comfortable adding a small dependency.

---

## 5. UI Theme

Theme name:

> Calm Clinical AI Workspace

### Visual rules

- Light theme by default.
- Plenty of whitespace.
- Thin borders, subtle shadows.
- Avoid black ICU monitor aesthetics as the default.
- Avoid dense parameter dashboard on Home.
- Graphs are important in Workbench, not on Home.
- Use clinical colors sparingly:
  - Normal: muted blue / slate
  - AMI: muted red
  - Dobutamine: green / teal
  - warnings: amber

### App shell

```text
Top bar:
  Hemodynamics Studio
  Home | Cases | Learn | Workbench
  right: small status / future assistant button

Main content:
  page-specific content

Optional bottom/right:
  small assistant/intent input placeholder
```

Do not make the whole app look like the previous dark simulator dashboard. The Workbench can be data-rich, but the product should feel like a calm workspace.

---

## 6. Home Page

Home should not be a live simulator.

Home should answer:

> Where should I start?

### Home priority

1. Official Learning Path
2. Official Cases
3. Intent box
4. Advanced / Workbench direct link

### Home layout

```text
Hero:
  Hemodynamics Studio
  循環動態を、読む・触る・比較する

Intent box:
  「AMI」「PV loop」「Dobutamine」「RV infarction」などを入力
  deterministic suggestions only

Learning path:
  - PV loop basics
  - Contractility and AMI
  - Preload and fluids

Official cases:
  - Normal adult
  - Anterior AMI
  - RV infarction
  - Severe AS
  - Sepsis

Advanced:
  - Open Workbench
```

### Home acceptance criteria

- A user can reach `PV loop basics` in one click.
- A user can reach `Anterior AMI` case in one click.
- A user can reach the Workbench in one click.
- Home does not show complex live graphs.
- Home does not require the user to use the intent box.
- Home is not a medical device dashboard.

---

## 7. Case-Centric Domain Model

Do not overbuild a CMS. Use a pragmatic schema aligned with the current `ParameterPatch` from `src/sim/protocol.ts`.

### 7.1 Current engine runtime patch

The current protocol supports:

```ts
export type ParameterPatch = Partial<{
  HR: number;
  contractility: number;
  relaxation: number;
  systemicResistance: number;
  pulmonaryResistance: number;
  venousTone: number;
  arterialStiffness: number;
  PEEP: number;
  Pth0: number;
  respAmpTh: number;
  respAmpAlv: number;
  speed: number;
  heartModel: "activeStress" | "elastance";
  useChiResistance: boolean;
}>;
```

Use this as the v0.1 branch patch format.

Do **not** invent a fully generic dot-path parameter patch system yet.

### 7.2 CaseSpec

Create `src/domain/case.ts`:

```ts
import type { ParameterPatch } from "../sim/protocol";

export type CaseDifficulty = "beginner" | "clinical" | "advanced" | "research";

export type CaseSpec = {
  id: string;
  slug: string;
  title: string;
  summary: string;
  patientVignette?: string;

  learningObjectives: string[];
  primaryConcepts: string[];
  tags: string[];
  difficulty: CaseDifficulty;
  estimatedMinutes: number;

  modelVersion: string;
  defaultBranchId: string;
  branches: ScenarioBranch[];

  recommendedGraphs: GraphKind[];
  recommendedMetrics: MetricId[];
  recommendedControllers: ControllerId[];

  note: NoteDocument;

  modelLimitations: string[];
  clinicalCaveats: string[];
  notMedicalAdvice: true;
};

export type ScenarioBranch = {
  id: string;
  name: string;
  color: string;
  description?: string;
  patch: ParameterPatch;

  hypothesis?: string;
  expectedFindings: string[];
  teachingPoints: string[];
};
```

### 7.3 Why this schema

This schema is intentionally smaller than the earlier `CaseSpec / WorkspaceSpec / PaneSpec` design.

It supports:

- official cases
- branch comparison
- engine patches
- explanatory notes
- model limitations

It avoids:

- arbitrary layout systems
- user authoring
- backend publishing
- MCP-specific abstractions
- full CMS behavior

---

## 8. Initial Case Data

Create:

```text
src/data/cases.ts
```

### Required cases

- `normal-adult`
- `anterior-ami`
- `rv-infarction`
- `severe-as`
- `sepsis`

Only `anterior-ami` needs full branch data in v0.1.

### Anterior AMI branches

```ts
branches: [
  {
    id: "normal",
    name: "Normal",
    color: "#2563eb",
    patch: {
      HR: 75,
      contractility: 1.0,
      systemicResistance: 1.0,
      venousTone: 0.2,
      heartModel: "activeStress"
    },
    expectedFindings: [
      "Normal stroke volume and aortic pressure",
      "LV PV loop has preserved width"
    ],
    teachingPoints: ["Reference baseline"]
  },
  {
    id: "ami",
    name: "Anterior AMI",
    color: "#dc2626",
    patch: {
      HR: 95,
      contractility: 0.45,
      systemicResistance: 1.35,
      venousTone: 0.35,
      heartModel: "activeStress"
    },
    hypothesis: "Reduced LV contractility lowers forward stroke volume and increases filling pressure.",
    expectedFindings: [
      "Lower stroke volume and cardiac output",
      "Narrower PV loop",
      "Higher LAP/PCWP surrogate",
      "Lower aortic pressure despite compensatory systemic resistance"
    ],
    teachingPoints: [
      "Systolic dysfunction increases ESV and narrows the PV loop",
      "Compensatory vasoconstriction may support pressure but increases afterload"
    ]
  },
  {
    id: "ami-dobutamine",
    name: "AMI + Dobutamine",
    color: "#059669",
    patch: {
      HR: 100,
      contractility: 0.85,
      systemicResistance: 1.15,
      venousTone: 0.30,
      heartModel: "activeStress"
    },
    hypothesis: "Increasing contractility partially restores forward flow.",
    expectedFindings: [
      "Stroke volume and cardiac output improve compared with AMI",
      "PV loop becomes wider",
      "LAP/PCWP surrogate may improve if forward flow improves"
    ],
    teachingPoints: [
      "Dobutamine improves contractile state in this model",
      "Model response is educational and not a treatment recommendation"
    ]
  }
]
```

---

## 9. NoteDocument

Do not add BlockNote/Tiptap yet.

Create a simple static renderer.

### 9.1 Note schema

Create `src/domain/note.ts`:

```ts
export type NoteDocument = {
  id: string;
  title: string;
  blocks: NoteBlock[];
};

export type NoteBlock =
  | { type: "heading"; level: 1 | 2 | 3; text: string }
  | { type: "paragraph"; text: string }
  | { type: "callout"; tone: "info" | "clinical" | "warning" | "model"; title?: string; text: string }
  | { type: "equation"; latex: string; caption?: string }
  | { type: "graphRef"; graph: GraphKind; highlight?: string; text: string }
  | { type: "metricRef"; metrics: MetricId[]; text: string }
  | { type: "branchRef"; branchId: string; text: string }
  | { type: "modelLimitations"; items: string[] };
```

### 9.2 Renderer

Create:

```text
src/components/notes/NoteRenderer.tsx
```

Renderer should support:

- heading
- paragraph
- callout
- equation as plain styled LaTeX text for now
- graphRef as small card
- metricRef as small card
- branchRef as small card
- modelLimitations as warning/model card

Do not install KaTeX yet unless easy. Plain monospace LaTeX is acceptable for v0.1.

---

## 10. Workbench Design

The Workbench is the core product.

### 10.1 Route

```text
/workbench/:caseId
```

or if React Router nesting is easier:

```text
/cases/:caseId/run
```

Either is acceptable. Prefer `/workbench/:caseId` for clarity.

### 10.2 Layout

Fixed template only.

```text
┌────────────────────┬──────────────────────────────┬─────────────────────┐
│ Branches            │ Main graphs                   │ Note / outputs       │
│ Controllers         │ - LV PV loop                  │ - Metrics            │
│                     │ - Pressure waveform           │ - Explanation note   │
│                     │                               │ - Model limitations  │
├────────────────────┴──────────────────────────────┴─────────────────────┤
│ Parameter diff / Simulation health / intent hint                          │
└───────────────────────────────────────────────────────────────────────────┘
```

### 10.3 Required components

```text
src/components/workbench/WorkbenchPage.tsx
src/components/workbench/BranchSelector.tsx
src/components/workbench/ControllerPanel.tsx
src/components/workbench/MetricsPanel.tsx
src/components/workbench/ParameterDiff.tsx
src/components/workbench/SimulationHealthPanel.tsx
src/components/charts/PVLoopCanvas.tsx
src/components/charts/PressureWaveformCanvas.tsx
src/components/notes/NoteRenderer.tsx
```

### 10.4 Branch selection behavior

- Show all branches as colored pills/cards.
- Allow toggling branch visibility.
- Default visible: Normal, AMI, AMI + Dobutamine.
- Active branch determines note highlight and controller baseline.

### 10.5 Controller behavior

Controllers are clinical, not raw.

Initial controllers:

- HR
- LV contractility
- SVR
- Venous tone
- PEEP optional

For v0.1, controllers can modify the selected branch patch locally and rerun simulation.

No raw parameter tree.

---

## 11. Branch Simulation Strategy

This is the most important implementation change compared with the current live simulator.

The current app runs one continuously changing model. That is good for exploration, but the teaching product needs **branch comparison**.

### 11.1 Two simulation modes

#### A. Branch Compare Mode — v0.1 priority

Run each branch independently and return a stable comparison result.

Use case:

```text
Normal vs AMI vs AMI + Dobutamine
```

Implementation:

- for each branch:
  - create a fresh `ModelCore`
  - apply branch patch
  - run settle period
  - record final period
  - return samples + metrics

This is deterministic, easy to compare, and educationally clearer.

#### B. Live Explore Mode — later

Continuous real-time running model with sliders.

This exists in the current app, but it is not the first UX target.

### 11.2 Worker command extension

Extend `src/sim/protocol.ts`:

```ts
export type BranchRunRequest = {
  caseId: string;
  branches: {
    branchId: string;
    patch: ParameterPatch;
  }[];
  settleSeconds: number;
  recordSeconds: number;
  sampleHz: number;
};

export type BranchRunResult = {
  caseId: string;
  branches: {
    branchId: string;
    samples: SimSample[];
    metrics: SimMetrics;
    health: SimHealth;
  }[];
};

export type SimHealth = {
  status: "ok" | "warning" | "failed";
  messages: string[];
  tbvDrift?: number;
};

export type SimCommand =
  | { type: "start" }
  | { type: "pause" }
  | { type: "reset" }
  | { type: "setParameters"; patch: ParameterPatch }
  | { type: "setSpeed"; speed: number }
  | { type: "runBranches"; request: BranchRunRequest };

export type SimWorkerMessage =
  | { type: "samples"; samples: SimSample[]; metrics: SimMetrics }
  | { type: "branchResults"; result: BranchRunResult }
  | { type: "status"; running: boolean }
  | { type: "error"; message: string };
```

### 11.3 Worker behavior

In `sim.worker.ts`:

```ts
if (msg.type === "runBranches") {
  const result = runBranches(msg.request);
  post({ type: "branchResults", result });
}
```

Implement:

```ts
function runBranches(request: BranchRunRequest): BranchRunResult {
  return {
    caseId: request.caseId,
    branches: request.branches.map((b) => {
      const model = new ModelCore();
      model.setTargetParameters(b.patch);
      model.runFor(request.settleSeconds, 0.001, request.sampleHz);
      const samples = model.runFor(request.recordSeconds, 0.001, request.sampleHz);
      return {
        branchId: b.branchId,
        samples,
        metrics: model.metrics(),
        health: computeHealth(samples, model.metrics())
      };
    })
  };
}
```

This is the single most useful PR after the static UI.

---

## 12. Graph Requirements

### 12.1 PVLoopCanvas

Create a new `PVLoopCanvas` component.

Input:

```ts
type BranchSeries = {
  branchId: string;
  name: string;
  color: string;
  samples: SimSample[];
};
```

Plot:

- x = `VLV`
- y = `LVP`
- overlay all visible branches
- show axes
- show legend
- show current branch emphasized

Do not implement ESPVR/EDPVR guides in v0.1 unless trivial.

### 12.2 PressureWaveformCanvas

Can reuse/refactor existing `WaveformCanvas`.

Plot per branch:

- AoP
- LVP
- LAP

For readability, either:

- show selected branch waveform only, plus branch selector, or
- overlay only AoP/LVP of visible branches with opacity

Start with selected branch only if overlay is visually too dense.

---

## 13. Metrics Mapping

Current `SimMetrics`:

```ts
HR
AoPMean
AoPSys
AoPDia
PAPMean
RAPMean
LAPMean
SV_L
SV_R
CO_L
CO_R
TBV
```

UI metrics:

```text
HR        ← HR
MAP       ← AoPMean
AoP       ← AoPSys / AoPDia
CO        ← CO_L
SV        ← SV_L
CVP       ← RAPMean
PCWP      ← LAPMean
PAP mean  ← PAPMean
TBV       ← TBV
```

Use deltas against Normal.

Example:

```text
CO 5.1 → 2.8 L/min  -45%
PCWP 11 → 24 mmHg  +13
MAP 92 → 64 mmHg  -30
```

---

## 14. Simulation Health

Start simple.

```ts
type SimHealth = {
  status: "ok" | "warning" | "failed";
  messages: string[];
  tbvDrift?: number;
};
```

Initial checks:

- no NaN/Infinity in samples
- pressure ranges not absurd
- volume ranges not absurd
- TBV variation over recorded period below threshold
- metrics finite

Show health as a small panel, not a large dashboard.

---

## 15. Learn Page

Implement only one static lesson:

```text
/learn/pv-loop-basics
```

Purpose:

- explain axes
- explain SV as loop width
- explain systolic vs diastolic pressure-volume behavior
- link to Anterior AMI case

Use `NoteRenderer`.

No editor.
No interactive embedded controller in v0.1.

---

## 16. Intent Box

Do not call an LLM.

Create:

```text
src/lib/intentRouter.ts
```

```ts
export type SuggestedAction =
  | { type: "openCase"; caseId: string; label: string }
  | { type: "openLesson"; lessonId: string; label: string }
  | { type: "openWorkbench"; caseId: string; label: string };

export function intentRouter(input: string): SuggestedAction[];
```

Rules:

```text
AMI, infarction, 梗塞 → anterior-ami case/workbench
PV, loop, ループ → pv-loop-basics lesson
RV, 右室 → rv-infarction case
AS, 大動脈弁狭窄 → severe-as case
sepsis, 敗血症 → sepsis case
dobutamine, ドブタミン → anterior-ami workbench
PEEP → future placeholder or no result
```

---

## 17. Medical / Educational Caveats

Every case detail and workbench must show:

```text
このシミュレーションは教育用です。実患者の診断・治療判断には使用しないでください。
パラメータは患者同定値ではなく、病態機序を説明するための教育的設定です。
```

CaseSpec must include:

```ts
modelLimitations: string[];
clinicalCaveats: string[];
notMedicalAdvice: true;
```

Do not hide this behind a footer.

Show it in:

- Case detail
- Workbench note/model panel
- Lesson page where relevant

---

## 18. Implementation Plan

## PR0 — Stabilize current app naming and folders

Goal:
Make the existing app easier to refactor.

Tasks:

- Move current raw simulator UI into `src/pages/RawSimulatorPage.tsx` or `src/legacy/RawSimulator.tsx`.
- Keep it accessible for debugging.
- Do not delete existing engine code.
- Ensure app still builds.

Acceptance:

- Existing simulator still runs.
- Engine worker still runs.
- No product UX changes required.

---

## PR1 — Home, Cases, Notes, Static Routing

Goal:
Create the clinical learning portal shell.

Tasks:

- Add basic routing or page-state navigation.
- Add Home page.
- Add Cases page.
- Add Case detail page.
- Add Learn PV loop basics page.
- Add static `CaseSpec` data.
- Add static `NoteDocument` renderer.
- Add deterministic intent router.

Acceptance:

- App builds.
- Home is calm and not dashboard-like.
- User can open Anterior AMI case.
- User can open PV loop basics lesson.
- Case detail shows:
  - learning objectives
  - branches
  - recommended graphs
  - recommended metrics
  - model limitations
- No real branch simulation yet.

---

## PR2 — Branch Compare Workbench with Mock Data

Goal:
Build the core Workbench UI before touching engine complexity.

Tasks:

- Add Workbench route/page for `anterior-ami`.
- Add fixed Workbench layout.
- Add BranchSelector.
- Add ControllerPanel.
- Add PVLoopCanvas using mock branch data.
- Add PressureWaveformCanvas using mock branch data.
- Add MetricsPanel with deltas.
- Add NotePanel.
- Add ParameterDiff.
- Add SimulationHealthPanel with mock health.

Acceptance:

- User can compare Normal / AMI / AMI + Dobutamine.
- PV loop visibly differs between branches.
- Waveforms visibly differ between branches.
- Metrics have plausible deltas.
- Note explains current selected branch.
- No real engine required.

---

## PR3 — Branch Batch Simulation Worker

Goal:
Make branch comparison use real `ModelCore`.

Tasks:

- Extend `protocol.ts` with `runBranches` command.
- Implement branch batch simulation in `sim.worker.ts`.
- Run fresh `ModelCore` per branch.
- Set patch, settle, record, return samples and metrics.
- Connect Workbench to branch results.
- Keep mock fallback.

Acceptance:

- Workbench can run real branch comparison.
- Normal / AMI / Dobutamine use real model samples.
- Worker does not block UI.
- Metrics update from real simulation results.
- Health panel shows simple checks.

---

## PR4 — Controller to Branch Patch

Goal:
Let user change selected branch with clinical controls.

Tasks:

- ControllerPanel edits selected branch patch locally.
- Debounce branch rerun.
- Show dirty state while recomputing.
- Add reset branch button.
- Add compare-to-normal deltas.

Acceptance:

- Moving LV contractility changes selected branch result.
- Moving HR changes selected branch result.
- User can reset to official branch.
- UI remains responsive.

---

## PR5 — Note and Graph Linking

Goal:
Make notes help interpretation.

Tasks:

- Clicking branchRef selects branch.
- Clicking graphRef highlights or scrolls to graph.
- MetricRef highlights metric card.
- Note can show expected findings for active branch.

Acceptance:

- Note is not passive text; it guides graph interpretation.

---

## Later: PR6+ Future Platform

Only after PR1–PR5 are successful:

- real AI assistant
- BlockNote/Tiptap editor
- case authoring
- Next.js migration
- MCP/API
- community
- model comparison
- sensitivity analysis

---

## 19. Explicit Non-Goals for Local Codex Now

Do not implement:

- Next.js migration
- auth
- database
- cloud storage
- public community
- editor
- drag/drop pane layout
- MCP server
- actual LLM calls
- raw parameter tree
- SciChart
- Plotly for realtime graphs
- full Book Studio
- Create mode
- Analyze mode

---

## 20. Code Organization After Refactor

Preferred structure inside current Vite app:

```text
src/
  app/
    AppShell.tsx
    routes.tsx or router.tsx

  pages/
    HomePage.tsx
    CasesPage.tsx
    CaseDetailPage.tsx
    WorkbenchPage.tsx
    LearnPvLoopBasicsPage.tsx
    RawSimulatorPage.tsx

  domain/
    case.ts
    note.ts
    graph.ts
    metrics.ts

  data/
    cases.ts
    lessons.ts

  components/
    layout/
      TopNav.tsx
      IntentBox.tsx
    cases/
      CaseCard.tsx
      CaseHeader.tsx
    workbench/
      BranchSelector.tsx
      ControllerPanel.tsx
      MetricsPanel.tsx
      ParameterDiff.tsx
      SimulationHealthPanel.tsx
    charts/
      PVLoopCanvas.tsx
      PressureWaveformCanvas.tsx
    notes/
      NoteRenderer.tsx

  sim/
    math.ts
    modelCore.ts
    protocol.ts
    sim.worker.ts

  lib/
    intentRouter.ts
    format.ts
    colors.ts
```

Do not move `sim/` into React component folders.

---

## 21. Codex Prompt for Next Step

Use this prompt for the first implementation pass:

```text
You are implementing Hemodynamics Studio v0.1 inside the existing Vite React TypeScript app.
Do not migrate to Next.js.
Do not add a backend, auth, real LLM, MCP, editor, drag/drop layout, or SciChart.

Goal:
Refactor the existing raw simulator into a calm clinical learning portal with:
- Home
- Cases
- Case Detail
- PV loop basics lesson
- Workbench route placeholder
- static CaseSpec data
- static NoteDocument renderer
- deterministic intent router

Keep the existing sim/modelCore.ts, protocol.ts, and sim.worker.ts working.
Move the current raw simulator UI into a legacy/debug page rather than deleting it.

Acceptance criteria:
- App builds.
- Existing raw simulator remains accessible.
- Home is not a dense simulator dashboard.
- Home shows Official Learning Path and Official Cases.
- Anterior AMI case detail displays branches, learning objectives, recommended metrics, and model limitations.
- PV loop basics lesson renders via NoteRenderer.
- Intent box returns deterministic suggestions for AMI, PV loop, RV, AS, sepsis, dobutamine.
```

---

## 22. Final Principle

The first version should not impress by feature count.

It should impress by making one thing clear:

> In anterior AMI, LV contractility falls, PV loop narrows, output falls, filling pressure rises, and dobutamine partially restores forward flow in the model.

If the app makes this easy to see, the product has a real foundation.
