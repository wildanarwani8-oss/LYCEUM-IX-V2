# 10 — Work Packages & Acceptance

## 1. Work package map

| WP | Package | Deliverable | Gate |
|---|---|---|---|
| WP-01 | Repository/runtime baseline | Evidence-backed inventory and build/test baseline | No implementation assumptions |
| WP-02 | Product shell & visual system | Responsive navigation, tokens, screen states | Visual/UX review |
| WP-03 | Core workflow contracts | Brief, project, task, artifact schemas | Contract tests |
| WP-04 | Content intelligence | Research/outline/script flow | Human factual review |
| WP-05 | Audio/TTS + subtitles | Reproducible audio and caption assets | Real runtime test |
| WP-06 | Composer/export | Timeline preview and real media export | Independent playback verification |
| WP-07 | Persistence/recovery | Save/reopen, versioning, restore/conflict behavior | Data integrity tests |
| WP-08 | Pilot readiness | Usability, accessibility, release notes, pilot package | Founder acceptance, informed by AINUN CEO's operational recommendation |

## 2. Definition of ready

- Scope and owner are explicit.
- Dependencies and risk are known.
- Acceptance criteria are testable.
- Data/security implications are reviewed.
- Required Founder approval is obtained for institutional, reserved, or consequential scope decisions; AINUN CEO approval applies to executive actions within the delegated mandate.

## 3. Definition of done

- Code or artifact is present in the correct repository.
- Tests and manual checks are recorded with evidence.
- No secrets or unlicensed assets are introduced.
- Failure states and rollback/recovery are considered.
- Documentation matches actual behavior.
- No production action is implied by a local/preview test.

## 4. Test layers

- Unit: pure functions, validators, policy decisions.
- Contract: API and module boundaries.
- Integration: adapter + persistence + queue behavior.
- UI: responsive, accessibility, keyboard/touch behavior.
- End-to-end: complete user journey.
- Media: format inspection and independent playback.
- Recovery: cancellation, retry, crash/reopen, backup restore.
- Security: authorization, ownership, input validation, secret handling.

## 5. Governance gates

No commit/push/merge/deploy/production migration without explicit Founder authorization or a separately documented delegation covering the exact action. A work package authorization must specify repository, branch/environment, permitted files/actions, forbidden actions, and verification expected.
