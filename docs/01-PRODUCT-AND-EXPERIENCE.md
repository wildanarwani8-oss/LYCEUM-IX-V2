# 01 — Product & Experience Architecture

## 1. Product map

LYCEUM is the umbrella experience. RENAISSANCE is its evolving application and engineering foundation. The experience is organized into three broad spaces already represented in the RENAISSANCE preview shell:

| Space | Purpose | Candidate capabilities |
|---|---|---|
| Academic & Learning | Learn, practice, track progress | Learning catalog, lessons, exercises, progress |
| Faber Ludens | Create, experiment, build | Creative projects, research, workflows, collaboration |
| Studio & Virtual Classroom | Produce and deliver learning media | Script, audio, subtitles, video composition, publishing |

The initial revenue path, Kelas Santai Pak Guru Aidan, belongs within Studio & Virtual Classroom and may connect to Academic & Learning.

## 2. Main user journey

```mermaid
flowchart TD
  A[Open LYCEUM] --> B[Choose or resume a space]
  B --> C{User goal}
  C -->|Learn| D[Academic & Learning]
  C -->|Create| E[Faber Ludens]
  C -->|Produce| F[Studio & Virtual Classroom]
  D --> G[Save progress when identity and storage are available]
  E --> H[Save project and workflow state]
  F --> I[Prepare script and media assets]
  I --> J[Review output]
  J --> K[Export or publish when verified]
```

## 3. Experience rules

- Mobile-first layouts with clear navigation and large touch targets.
- Indonesian-first language; terminology should be consistent across UI and docs.
- A user must be able to distinguish Preview, Available, Unavailable, and Connected states.
- Do not show fake user records, fake metrics, fake login success, or simulated provider connections as real.
- Empty, loading, error, offline, and permission-denied states are first-class UI states.
- Destructive or irreversible actions require confirmation and clear recovery information.

## 4. Screen inventory (proposed target)

1. **Home / Command Center:** welcome, continue task, space shortcuts, system capability status.
2. **Academic & Learning:** catalog, search/filter, lesson detail, learning player, progress.
3. **Faber Ludens:** projects, idea/research workspace, task board, artifacts.
4. **Studio:** project brief, script editor, voice/subtitle, timeline, preview, export.
5. **AINUN activity:** task queue, agent run status, approvals awaiting CEO, execution history.
6. **Settings:** local data, backup/sync, accessibility, theme, privacy, account when enabled.

## 5. Interaction model

A task should have a visible lifecycle: Draft → Ready → Running → Review → Completed / Failed / Cancelled. Each state must expose the next safe action. Background work must be resumable or explicitly marked non-resumable.

## 6. Accessibility and resilience

Use semantic controls, keyboard navigation on Web, readable contrast, reduced-motion support, clear focus states, and no color-only status encoding. Keep core navigation usable on narrow Android screens and low-bandwidth connections.
