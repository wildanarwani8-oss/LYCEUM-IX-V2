# 07 — Media Production Pipeline

## 1. Purpose

The Studio pipeline turns a learning/content brief into a reviewed media artifact. The first target is a short, usable video of approximately three minutes. Longer 5- or 10-minute formats are optional later, not MVP blockers.

## 2. End-to-end flow

```mermaid
flowchart LR
  A[Brief & Audience] --> B[Research / Outline]
  B --> C[Script & Scene Plan]
  C --> D[Voice / TTS]
  C --> E[Visual Assets]
  D --> F[Subtitle / Timing]
  E --> G[Timeline Composer]
  F --> G
  G --> H[Preview & QA]
  H --> I{Export verified?}
  I -->|Yes| J[MP4 / Deliverable]
  I -->|No| K[Save project + report blocker]
```

## 3. Pipeline stages and contracts

1. **Brief:** topic, audience, learning outcome, tone, duration, rights constraints.
2. **Research:** sources, evidence notes, factual review, citations.
3. **Script:** narration, scenes, on-screen text, pronunciation notes.
4. **Voice:** TTS provider/runtime, voice ID, language, speed, audio format.
5. **Visual assets:** user assets or generated/approved visuals with provenance.
6. **Subtitles:** caption text, timestamps, language, editable track.
7. **Composition:** ordered segments, durations, transitions, audio mix, aspect ratio.
8. **QA:** duration, missing assets, clipping, subtitle sync, audio peaks, render integrity.
9. **Export:** file type, codec/container, resolution, frame rate, size, checksum, playback test.

## 4. Current evidence boundary

The project context reports that audio/TTS and subtitle tooling exists. Gemini TTS has quota/cost limitations. Kokoro/Piper runtime availability is not verified. A segment-based Video Composer and browser export path have been reported, but successful, repeatable MP4 output is not yet verified.

Therefore:
- Do not claim Kokoro/Piper is installed or operational.
- Do not claim MP4 export is reliable until a real file is produced and playback-checked.
- Treat provider choice and render backend as open technical decisions.
- Preserve editable project/timeline data even if rendering fails.

## 5. FREE-FIRST evaluation criteria

Compare candidates by license, offline support, Indonesian voice quality, model size, CPU/RAM needs, output format, latency, reproducibility, Android compatibility, and export reliability. A free tier with quotas is not equivalent to unlimited free operation.

## 6. Media acceptance criteria

- Script and scene list are editable.
- Audio asset can be replayed and is linked to its source script.
- Captions are editable and synchronized within an agreed tolerance.
- Timeline preview matches intended segment order.
- Export creates a real file with declared format and metadata.
- Exported file opens and plays in at least one independent player.
- Failed render preserves project and reports actionable cause.
