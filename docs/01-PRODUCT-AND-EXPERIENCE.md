# 01 — Product & Experience Architecture

## 1. Product map

LYCEUM | IX FABER LUDENS is the identity of this ecosystem. Its proposed experience is organized into the following spaces; these are blueprint definitions, not claims about a particular external application's preview shell:

| Space / layer | Purpose | Candidate capabilities |
|---|---|---|
| Home / Command Center | Orient users and provide the central entry point across LYCEUM | Welcome, continue task, space shortcuts, capability status |
| Learning | Explore knowledge, learn, research, and preserve intellectual heritage | Knowledge collections, guided study, research notes, learning journeys |
| Faber Ludens | Create, experiment, build | Creative projects, research, workflows, collaboration |
| Studio | Produce and deliver creative media and educational content | Content Studio, script, audio, subtitles, video composition, publishing |

**AINUN CORE** is the internal intelligence-orchestration and coordination layer across LYCEUM, not a conventional user-facing product space or a replacement for the LYCEUM identity. Its activity and approval history may be surfaced through the Home/Command Center and dedicated activity views.

**Virtual Classroom** is a feature/capability within Studio, not a separate top-level space or an alternative name for Studio. It may support live or asynchronous teaching, class sessions, participant interaction, and delivery of learning media when those capabilities are designed and verified.

The initial revenue path, Kelas Santai Pak Guru Aidan, belongs within **Studio** and may connect to the broader Learning space.

## 2. Main user journey

```mermaid
flowchart TD
  A[Open LYCEUM] --> B[Choose or resume a space]
  B --> C{User goal}
  C -->|Explore knowledge| D[Learning]
  C -->|Create| E[Faber Ludens]
  C -->|Produce| F[Studio]
  D --> G[Save progress when identity and storage are available]
  E --> H[Save project and workflow state]
  F --> I[Prepare script and media assets]
  I --> J[Review output]
  J --> K[Export or publish when verified]
  F -. feature .-> V[Virtual Classroom]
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
2. **Learning:** knowledge collections, study journeys, research notes, manuscripts, research, and progress.
3. **Faber Ludens:** projects, idea/research workspace, task board, artifacts.
4. **Studio:** project brief, script editor, voice/subtitle, timeline, preview, export; Virtual Classroom is a feature within this space.
5. **AINUN activity:** task queue, agent run status, approvals awaiting Founder decision where reserved authority applies, alongside delegated executive approvals, execution history.
6. **Settings:** local data, backup/sync, accessibility, theme, privacy, account when enabled.

## 5. Interaction model

A task should have a visible lifecycle: Draft → Ready → Running → Review → Completed / Failed / Cancelled. Each state must expose the next safe action. Background work must be resumable or explicitly marked non-resumable.

## 6. Accessibility and resilience

Use semantic controls, keyboard navigation on Web, readable contrast, reduced-motion support, clear focus states, and no color-only status encoding. Keep core navigation usable on narrow Android screens and low-bandwidth connections.
