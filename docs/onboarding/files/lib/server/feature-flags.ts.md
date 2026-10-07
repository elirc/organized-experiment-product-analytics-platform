# `lib/server/feature-flags.ts`

## What This File Is For

This file evaluates feature flags. It is a domain rule engine for rollout behavior.

## Why This File Matters

Feature flag code teaches an important engineering lesson: rollout logic is business logic, not just configuration lookup.

This file shows:

- validation of rollout definitions
- stable hashing for deterministic bucketing
- property-based rule matching
- variant assignment

## Key Exports / Main Units

- `evaluateFlag(...)`: the main entry point.

Important internal helpers:

- `assertValidFlag(...)`
- `stablePercent(...)`
- `matchesCondition(...)`
- `assignVariant(...)`

## How It Works

The flow is:

1. validate the flag definition
2. return disabled if the flag is inactive
3. if there are no filters, assign a default variant
4. otherwise find the first matching condition
5. assign either the condition’s explicit variant or a stable variant based on hashing

The stability comes from hashing the flag key and user identity into a number between 0 and 99.

That matters because users should not bounce randomly between variants from request to request.

## How It Connects To Other Files

- `app/api/feature_flags/evaluate/route.ts` calls `evaluateFlag()` and records the evaluation.
- `lib/types.ts` defines the flag, condition, variant, and person shapes involved.
- `tests/platform.test.ts` verifies stable evaluation behavior at a basic level.

## Important Design Choices

- Rollout validation lives close to evaluation, which keeps invalid flag definitions from being silently used.
- Hash-based bucketing is deterministic and stateless.
- Conditions can combine property filters with rollout percentage checks, which is a common flag-system pattern.

## Things A Junior Dev Should Notice

- Variant totals cannot exceed 100, but they do not have to sum to exactly 100.
- `assignVariant()` falls back to the first variant if the rollout percentages do not fully cover 100.
- `matchesCondition()` checks person properties only if `propertyKey` exists; missing person context changes behavior.

## Code Review Lens

- Is the rollout math still deterministic?
- Could invalid definitions slip through?
- Does the matching order matter, and is that order stable?
- If new condition fields are added, are they actually used by evaluation?

## Common Change Scenarios

- Adding a new targeting field: inspect both `FeatureFlagCondition` and `matchesCondition()`.
- Changing variant assignment semantics: inspect evaluation persistence and any analytics based on variant keys.
- Supporting group-based rollout: inspect how person and group context would be passed through the route.

## Suggested Exercises

- Explain why random assignment on every request would be a bug.
- Identify one edge case involving empty variants.
- Propose a test where a property-targeted condition should fail because the person record is missing.

## Observed Facts vs Inference

### Observed from code

- Flag evaluation uses SHA-256-derived bucketing through `stableHash`.
- Condition matching supports person-property checks and rollout percentage checks.

### Inference / likely intent

- The file aims to model production-like rollout behavior while staying small enough to understand in one sitting.
- More advanced targeting dimensions were probably left out intentionally to keep the evaluation logic teachable.
## Verified Notes (this revision)

**Check (run).** `assignVariant()` (`:43-58`) and `stablePercent()` (`:18-21`), with `stableHash` from `lib/server/ids.ts:11-13`, were copied into a scratch test:

- the same user and key always got the same variant;
- with two variants at 30% each (total 60%), 10,000 synthetic users split `{ a: 7067, b: 2933 }`. Users whose bucket falls past the last cursor get `variants[0]` (`:57`), so the first variant silently absorbs the unallocated 40%.

`assertValidFlag()` (`:5-16`) rejects totals above 100 but accepts totals below 100 and does not reject negative percentages. A stricter check would require the variant total to equal 100 when variants exist.

Rule matching uses strict equality on person properties (`:30-33`), so a person property stored as the number `1` does not match a condition value of the string `"1"`.
