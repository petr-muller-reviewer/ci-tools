---
pr: openshift/ci-tools#5370
title: "lease: retry Boskos operations on 5xx errors with exponential backoff"
head_sha: 63d50a3e02cc782e9ae6867249748879965cdf8f
base: main
reviewed_at: 2026-08-24T17:20:48Z
verdict: approve
refresh_log:
  - old_sha: 8745c90069fedf3f96701d7379e04c790879d3d4
    new_sha: 63d50a3e02cc782e9ae6867249748879965cdf8f
    summary: Force-push addressing both blocking findings and the should-fix/nit; also fixed a lock regression in Release/ReleaseAll and a retry-deadline timing bug surfaced by CodeRabbit.
  - old_sha: 63d50a3e02cc782e9ae6867249748879965cdf8f
    new_sha: 63d50a3e02cc782e9ae6867249748879965cdf8f
    summary: No code changes; CI retest (ci/prow/images) triggered and passed. No findings affected.
---

## Summary

- Adds `pkg/lease/retry.go`: hand-rolled exponential backoff (`retryConfig`, `retryOnServerError`) that retries only on 5xx errors matched via regex on the error string (`isRetryableServerError`).
- Adds `pkg/lease/retrying_client.go`: `retryingBoskosClient` wraps every `boskosClient` method (`Acquire`, `AcquireWaitWithPriority`, `UpdateOne`, `ReleaseOne`, `ReleaseAll`, `Metric`) with the retry logic, each call getting its own `context.WithTimeout(context.Background(), cfg.maxTotalTime)` (default ~5 min).
- `pkg/lease/client.go` now goes through the wrapped client for all Boskos calls, including inside `Heartbeat()` and `AcquireIfAvailableImmediately`.
- Integration tests added in a separate commit for the retry behavior.
- Stated goal: survive transient Boskos 5xx blips without failing CI jobs immediately.

## Findings

No open findings. All four items from the initial review were resolved in the force-push (`8745c90` → `63d50a3`); see Resolved below. Two additional issues surfaced by CodeRabbit in the interim were also fixed.

### [question] maxTotalTime rationale
- where: `pkg/lease/retry.go:29-40`
- concern: Still open — no incident/requirement was cited for choosing ~5 minutes as `maxTotalTime`; now moot for the two blocking findings since Heartbeat/Release/AcquireIfAvailableImmediately bypass retry entirely via `boskosDirect`, but worth asking for context on the remaining retrying paths (`Acquire`, `UpdateOne` via `AcquireWaitWithPriority`, `Metric`).

## Resolved (as of 63d50a3e0)

### [blocking→fixed] Heartbeat held client lock for up to N*5min during an outage
- where: `pkg/lease/client.go:177-189`
- resolution: `Heartbeat()` now calls `c.boskosDirect.UpdateOne()` (unwrapped client) instead of the retry-wrapped one, so the lock is never held for retry duration. Existing `updateFailures`/`c.retries` mechanism still tolerates transient failures.

### [blocking→fixed] AcquireIfAvailableImmediately's non-blocking contract was broken
- where: `pkg/lease/client.go:158-166`
- resolution: Now calls `c.boskosDirect.Acquire()` to preserve the documented non-blocking contract.

### [should-fix→fixed] Hand-rolled backoff duplicates k8s.io/apimachinery/pkg/util/wait
- where: `pkg/lease/retry.go:29-40`
- resolution: Not replaced, but justified with a comment: retry loop is bounded by wall-clock time (`maxTotalTime`) rather than a fixed step count (`wait.Backoff.Steps`), and needs a fake-clock interface (`nowFunc`/`sleepFunc`) for deterministic unit testing. Accepted as adequate rationale.

### [nit→fixed] context.WithTimeout + defer cancel boilerplate repeated 4x
- where: `pkg/lease/retrying_client.go:27-33`
- resolution: Extracted into `retryWithTimeout(operation, fn)` helper method on `retryingBoskosClient`, used by `Acquire`, `UpdateOne`, `ReleaseOne`, `ReleaseAll`, `Metric`.

### [blocking→fixed] Release/ReleaseAll held the lease lock across retrying release calls (found by CodeRabbit after initial review)
- where: `pkg/lease/client.go:205-227`
- resolution: Both now use `c.boskosDirect.ReleaseOne()` (unwrapped), matching the Heartbeat pattern. Boskos Reaper handles orphaned leases if a release fails without retry.

### [should-fix→fixed] Retry deadline was started after the initial call, not before (found by CodeRabbit after initial review)
- where: `pkg/lease/retry.go:84-89`
- resolution: `deadline := cfg.nowFunc().Add(cfg.maxTotalTime)` moved before the first `fn()` call, so the wall-clock budget includes the initial attempt.

## Checked
- `isRetryableServerError` regex correctly scopes to 5xx only (4xx, connection errors, sentinel errors like `ErrNotFound` pass through unretried) — verified against the documented upstream error string formats in retry.go's comments.
- `AcquireWaitWithPriority` correctly threads the caller's own `ctx` into `retryOnServerError` rather than creating a fresh background context, unlike the other four methods.
- Integration tests (separate commit) cover retry-then-succeed and retry-exhausted paths at the client wrapper level.

## Open questions
- Is there a specific incident or requirement (e.g. observed Boskos 5xx blip length) that motivated 5 minutes as `maxTotalTime` for the remaining retrying paths (`Acquire`, `AcquireWaitWithPriority`, `Metric`)?
