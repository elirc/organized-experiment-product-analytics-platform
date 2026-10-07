# `lib/server/privacy.ts`

## What This File Is For

This file implements privacy-related export and delete/anonymize behavior. It is a security- and compliance-sensitive domain service.

## Why This File Matters

Privacy code teaches a mature engineering lesson: deleting user data is rarely a single-row operation.

This file forces you to think about:

- multiple representations of identity
- raw versus processed data
- auditability
- safe anonymization instead of blind deletion

## Key Exports / Main Units

- `exportPersonData(projectId, distinctId)`: returns the person and matching processed events.
- `deletePersonData(projectId, distinctId, actorUserId?)`: anonymizes or redacts data across multiple collections and records an audit event.

## How It Works

`exportPersonData()` is straightforward:

- find the person by project and identifier
- collect matching processed events

`deletePersonData()` is more important:

- rewrite matching processed events to anonymized `distinctId`s
- redact sensitive fields in event properties
- rewrite matching raw events and `$set` payloads
- rewrite matching person records to anonymized identifiers and mark them `optedOut`
- append an audit entry

The intent is to update every place where identity appears; see "Verified Notes" below for the collections it actually misses.

## How It Connects To Other Files

- Privacy API routes call this file.
- `lib/server/store.ts` provides the mutation boundary.
- `lib/types.ts` defines the records being rewritten.
- Project settings UI eventually triggers these routes.

## Important Design Choices

- The implementation anonymizes in place rather than hard-deleting everything.
- Raw events and processed events are both updated, which preserves consistency across write-side and read-side data.
- An audit record is always added, which is good operational hygiene.

## Things A Junior Dev Should Notice

- This function is very easy to under-update. Missing one collection means privacy behavior becomes inconsistent.
- The function treats email and phone specially, but it does not generically scrub every arbitrary property key.
- `exportPersonData()` returns processed events keyed by `distinctId`, while delete logic also considers raw payload identifiers. That difference matters.

## Code Review Lens

- Does the change update every identity-bearing collection that should be affected?
- Are audit trails preserved?
- Is the new redaction logic too narrow or too broad?
- Could the change accidentally break future joins between person and events?

## Common Change Scenarios

- Expanding redaction to more keys: inspect retention policy behavior and all places sensitive fields can appear.
- Switching from anonymization to hard delete: inspect analytics correctness, audit needs, and downstream references.
- Adding group-level privacy operations: inspect how group identifiers are stored during ingest.

## Suggested Exercises

- List all collections touched by `deletePersonData()`.
- Identify one privacy-related edge case not currently covered by tests.
- Explain why updating only `persons` would be insufficient.

## Observed Facts vs Inference

### Observed from code

- The file rewrites processed events, raw events, and person records.
- It marks people as `optedOut` and records an audit entry.

### Inference / likely intent

- The implementation is prioritizing consistent anonymization over aggressive deletion.
- The current redaction model is intentionally narrow and would likely need expansion in a production system.
## Verified Notes (correction)

"The function updates every major place where identity appears" is not accurate. Checked against `lib/server/privacy.ts:61-128` and `lib/types.ts`:

| Collection | Holds identity? | Touched by `deletePersonData()`? |
| --- | --- | --- |
| `events` | `distinctId`, `properties`, `userProperties` | `distinctId` and `properties.email/phone` only; `userProperties` kept |
| `eventsRaw` | `payload.distinct_id`, `user_id`, `$set` | yes, but only rows whose *incoming* id equals the given id (`:81-83`) |
| `persons` | `canonicalDistinctId`, `identifiers`, `properties` | yes |
| `personAliases` | `alias`, `canonicalDistinctId` (`lib/types.ts:80-86`) | **no** |
| `sessionsIndex` | `distinctId` (`lib/types.ts:97-103`) | **no** |
| `featureFlagEvaluations` | `distinctId` (`lib/types.ts:218-225`) | **no** |
| `audits` | the deleted id itself, in `metadata` (`privacy.ts:119-125`) | adds one |

Two behaviours to know before running it on real data:

- Events are stored under the person's canonical id (`lib/server/ingest.ts:233`). Calling delete with an *alias* anonymises the person (matched with `identifiers.includes`) but none of their events, because events are matched with `event.distinctId === distinctId` (`privacy.ts:64`).
- `exportPersonData()` has the same exact-match rule (`privacy.ts:57`), so an export by alias returns the person and no events.

**Check (run).** Copying the events mapping from `privacy.ts:63-77` into a scratch test and deleting `u1` from `{ properties: { email, name }, userProperties: { email } }` produced `{"distinctId":"anon_e1","properties":{"name":"Ann"},"userProperties":{"email":"a@x.io"}}`.
