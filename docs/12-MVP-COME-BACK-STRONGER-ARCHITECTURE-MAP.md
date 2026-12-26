# MVP 30 Hari — COME BACK STRONGER
## Visual & Technical Architecture Map
### Kelas Santai Pak Guru Aidan

> **Status:** PROPOSED — architecture and delivery blueprint  
> **Parent blueprint:** LYCEUM | IX — Visual & Technical Master Blueprint  
> **Repository:** `wildanarwani8-oss/LYCEUM-IX-V2`  
> **Scope:** MVP prototype for a repeatable 2D learning/content-video production workflow.

---

## 1. Executive summary

MVP 30 Hari — COME BACK STRONGER is a focused early use case within the LYCEUM | IX FABER LUDENS initiative. It is designed to validate a practical workflow for turning a content idea into a reviewed, exportable short 2D video, without depending on or implying affiliation with any independent software project.

The first showcase is **Kelas Santai Pak Guru Aidan**, beginning with a three-minute film titled **COME BACK STRONGER**. The MVP is not the complete LYCEUM product and does not imply that every engine, provider, or feature is already implemented.

The intended outcome is more important than a one-off film: establish a reusable production workflow so later episodes can reuse project structure, characters, visual assets, audio assets, scene plans, and composition settings.

## 2. Product boundaries and relationship to LYCEUM

- **LYCEUM | IX FABER LUDENS:** the institutional identity and broader knowledge-and-creation ecosystem.
- **MVP 30 Hari:** a narrow, outcome-driven prototype path that validates one useful end-to-end workflow.
- **Kelas Santai Pak Guru Aidan:** the initial content/studio use case and first pilot direction.
- **COME BACK STRONGER:** the first three-minute showcase production.

The MVP is a focused LYCEUM use case, not a separate institutional identity and not a claim that all LYCEUM capabilities are complete. Its implementation repository and technology stack must be explicitly designated; no external project's implementation is assumed.

## 3. High-level architecture

```mermaid
flowchart TD
    A[Content Brief & Audience] --> B[Content Intelligence]
    B --> C[Research, Outline & Script]
    C --> D[Storyboard & Scene Planning]
    D --> E[Production Project]
    E --> F[Visual Asset Engine]
    E --> G[Audio & Voice Engine]
    F --> H[Video Composer]
    G --> I[Subtitle & Timing]
    I --> H
    H --> J[Preview & Quality Control]
    J --> K{Export verified?}
    K -->|Yes| L[MP4 Deliverable]
    K -->|No| M[Preserve Project & Report Blocker]
    L --> N[Publishing & Evaluation]
    N --> O[Reusable Assets & Next Episode]
```

### Architecture layers

| Layer | Responsibility | Expected output |
|---|---|---|
| Content Intelligence | Brief, research, outline, script, factual review | Approved script |
| Storyboard Studio | Break script into ordered scenes and shots | Editable storyboard and scene plan |
| Visual Asset Engine | Characters, backgrounds, illustrations, props, motion assets | Reusable visual assets |
| Audio & Voice Engine | Narration, TTS, character voice, music, sound effects | Audio assets |
| Subtitle & Timing | Captions, timestamps, pronunciation and synchronization | Editable subtitle track |
| Video Composer | Assemble scenes, timeline, transitions, audio and captions | Editable composition/project |
| Quality Control | Check continuity, timing, sound, captions and render integrity | QA result and issue list |
| Export & Publishing | Render, inspect, package and prepare publication | Verified video deliverable |

These are logical responsibilities. They may be implemented as modules within one application rather than separate deployed services.

## 4. Production workflow

1. **Brief:** define topic, audience, learning outcome, tone, duration, and rights constraints.
2. **Research:** collect reliable references and review factual claims.
3. **Script:** write narration, dialogue, scene descriptions, and on-screen text.
4. **Storyboard:** divide the script into scenes, shots, and timing.
5. **Asset preparation:** prepare or create approved characters, backgrounds, illustrations, and props.
6. **Audio preparation:** produce narration, character voice, music, and sound effects using a verified provider/runtime.
7. **Subtitle preparation:** create editable captions and synchronize them with audio.
8. **Composition:** arrange assets and audio in scene order with durations, transitions, and aspect ratio.
9. **Quality control:** review scene order, visual continuity, audio levels, subtitle timing, duration, and missing assets.
10. **Export:** create a real video file, inspect its metadata, and verify playback independently.
11. **Publish and learn:** prepare the deliverable and record improvements for the next production.

## 5. First production — COME BACK STRONGER

**Target format:** 2D cinematic video, 1280 × 720, 16:9, approximately three minutes, MP4 target.

### Narrative structure

| Chapter | Story purpose |
|---|---|
| 1. THE DREAM | Introduce the dream and aspiration |
| 2. THE FALL | Show the setback and challenge |
| 3. THE SILENCE | Reflection and loss of direction |
| 4. THE DECISION | The decision to rise again |
| 5. REBUILDING | The process of rebuilding |
| 6. THE RETURN | Return with renewed strength |

**Visual direction:** epic and emotional cinematic 2D; Midnight Blue and Imperial Gold; dramatic lighting; LYCEUM visual identity. Pak Guru Aidan and Asep si Tengkorak are planned as opening/closing characters.

This is a creative direction, not a claim that final character assets, animation, or scenes have already been produced.

## 6. Reusable production assets

The production project should organize and preserve:

- Character references, approved designs, poses, and expressions.
- Backgrounds, environments, props, and illustrations.
- Voice recordings or generated voice assets with provider/provenance details.
- Music and sound effects with usage rights recorded.
- Script, storyboard, scene order, and timing.
- Subtitle text and timestamps.
- Timeline/composition data and export settings.

Asset reuse should reduce repetitive work while preserving clear versioning and rights information.

## 7. Technology strategy — FREE-FIRST

Technology selection should prioritize free and open-source options, transparent licenses, local control where practical, and low operating cost. A free tier with quotas is not the same as unlimited free use.

Evaluate candidates against:

- License and commercial-use permissions.
- Indonesian voice quality and language support.
- Offline capability and provider dependency.
- CPU, RAM, storage, and low-spec device requirements.
- Android-sized screen usability where relevant.
- Audio/video formats and interoperability.
- Rendering reliability, repeatability, and recovery behavior.
- Maintenance activity, documentation, and test evidence.

Provider and renderer choices remain open until verified. Do not treat a tool as operational merely because it appears in a plan or dependency list.

## 8. Evidence and implementation boundaries

The project context has previously reported that some audio/TTS, subtitle, and segment-based Video Composer work exists. However, the following must remain evidence-gated:

- Kokoro/Piper runtime availability and suitability.
- Gemini TTS quota and cost constraints for the intended workflow.
- Repeatable MP4 rendering across supported devices.
- Audio/subtitle synchronization in an exported file.
- Full end-to-end production from brief to independently playable video.

**Acceptance rule:** a capability is VERIFIED only after the relevant artifact or test evidence exists. Until then use PROPOSED, PARTIALLY_VERIFIED, NOT_VERIFIED, or NOT_RUN as appropriate.

A failed render must not destroy the editable project, timeline, or source assets. Preserve the project and report the blocker with a practical alternative.

## 9. Thirty-day delivery alignment

The existing master schedule in [09 — MVP 30-Day Plan](09-MVP-30-DAY-PLAN.md) remains the schedule of record. This architecture map does not replace or silently revise it.

| Window | Focus | Demonstrable outcome |
|---|---|---|
| Days 1–3 | Baseline and scope lock | Repository/runtime baseline, first journey, acceptance criteria |
| Days 4–7 | Usable app shell | Navigable first app experience and clear preview states |
| Days 8–12 | Content workflow | Brief → research/outline → script → human review |
| Days 13–17 | Audio and subtitles | Reviewable audio and caption assets using a verified runtime |
| Days 18–22 | Composer and export | Scene composition and verified output path/playback |
| Days 23–26 | Persistence and resilience | Save/reopen project and safe failure recovery |
| Days 27–30 | Pilot and revenue readiness | User test, polish, small pilot package, completion measurement |

Thirty days is the maximum planning envelope; compress the schedule when evidence and dependencies allow. The MVP start date remains subject to the agreed foundation prerequisites and CEO checkpoint.

## 10. MVP exit criteria

The MVP is ready to be considered demonstrated when:

- One complete user journey works from start to finish.
- Script, storyboard, and production project remain editable.
- The project can be saved and reopened without silent data loss.
- Audio and captions can be reviewed and synchronized.
- The composer produces a real video file, or a verified export blocker and workable alternative are documented.
- The exported file's format and metadata are inspected and playback is verified independently.
- The interface is usable on Android-sized screens for the chosen journey.
- Failures are visible, recoverable, and documented.
- A pilot user can understand the workflow with minimal guidance.

## 11. Decisions still requiring evidence or approval

- Final visual, audio, animation, and rendering tool choices.
- Verified runtime and provider configuration.
- Exact implementation boundaries for each production module.
- Final pilot delivery and any commercial offer.
- Any repository/code changes, dependency installation, production data operation, or deployment beyond separately approved scope.

## 12. Related documents

- [Master Architecture](03-MASTER-ARCHITECTURE.md)
- [Engine Specifications](04-ENGINE-SPECIFICATIONS.md)
- [Media Production Pipeline](07-MEDIA-PRODUCTION-PIPELINE.md)
- [MVP 30-Day Plan](09-MVP-30-DAY-PLAN.md)
- [Work Packages & Acceptance](10-WORK-PACKAGES-ACCEPTANCE.md)
- [Verification & Decision Register](11-VERIFICATION-DECISIONS.md)

---

**Document intent:** a readable architecture map for collaborators and friends who want to understand the MVP's purpose, system structure, production workflow, evidence boundaries, and delivery target without opening the engineering repository or Codespace.
