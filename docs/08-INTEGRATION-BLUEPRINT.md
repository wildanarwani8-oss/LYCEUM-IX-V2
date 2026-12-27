# 08 — Integration Blueprint

## 1. Integration principles

- Contract-first; avoid hidden cross-module coupling.
- Provider adapters isolate vendor-specific APIs.
- Long-running work runs asynchronously and exposes progress.
- Use request, task, run, and artifact IDs for traceability.
- Every external call has timeout, retry, rate-limit, and failure policy.
- No integration may bypass identity, ownership, or capability checks.

## 2. Domain integration map

| Producer | Consumer | Contract / payload | Guard |
|---|---|---|---|
| Learning | Progress store | experience ID, step, status | Verified principal + owner scope |
| Content Intelligence | Studio | brief, outline, script, citations | User review before production |
| Studio | Audio/TTS | approved narration + voice settings | Provider capability/quota |
| Audio/TTS | Subtitle | audio + script/timing | Asset ownership |
| Subtitle + Visual Assets | Composer | caption track + media refs | Type/format validation |
| Composer | Export | timeline + render profile | Resource/time limits |
| AINUN | Any tool adapter | scoped invocation | Capability gate; Founder approval for reserved/high-impact actions; CEO approval only within delegated executive authority |
| Backup | Local/server repositories | versioned snapshot | Explicit user action + conflict handling |

## 3. Event and artifact model

Suggested event envelope:
```json
{
  "eventId": "stable-id",
  "eventType": "studio.render.requested",
  "occurredAt": "ISO-8601",
  "actorId": "verified-principal-or-system",
  "correlationId": "workflow-id",
  "moduleId": "studio",
  "payloadVersion": 1,
  "payload": {}
}
```

Suggested artifact metadata: artifact ID, owner, module, media type, MIME type, byte size, checksum, source job, engine/provider version, created timestamp, retention class, and rights/provenance.

## 4. Failure handling

- Reject malformed payloads before queueing.
- Mark unavailable providers as unavailable; do not silently switch to a paid provider.
- Retry transient failures with bounded exponential backoff.
- Use dead-letter/failed state for exhausted jobs.
- Keep partial artifacts where safe and mark them incomplete.
- Prevent duplicate billing or duplicate publication through idempotency keys.
- Provide user-visible recovery instructions.

## 5. Observability

Minimum trace fields: request ID, task ID, run ID, job ID, module ID, engine ID/version, actor, permission decision, start/end time, outcome, retry count, and artifact references. Never log secrets or full private user content by default.
