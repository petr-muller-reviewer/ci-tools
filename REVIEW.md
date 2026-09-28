---
pr: openshift/ci-tools#5441
title: "TRT-2972: update release logic and disruption query"
head_sha: ab0128455fa78a693ab88c8dd97ac70822e8b98c
base: main
reviewed_at: 2026-09-28T16:03:53Z
verdict: needs-discussion
---

# Review

## Verdict

Needs discussion on whether historical disruption rows can have a null `UpgradeType`.

The release parser matches the current Sippy response and the focused Go tests pass. The SQL's new exclusion of multi upgrades is reasonable for populated values, but its behavior for null values may conflict with the stated goal of retaining legacy non-upgrade baselines. I could not inspect the BigQuery table's historical values.

## What this PR does

- Limits the disruption baseline query to default features, IPv4, and supported upgrade types.
- Chooses one disruption row per Origin key, preferring non-upgrade rows with recorded master-node status.
- Reads Sippy release attributes and selects the latest started OCP development release.
- Adds release-selection and duplicate-key unit tests.

## Findings

### [question] Confirm whether null upgrade types occur in legacy baseline rows
- where: `pkg/jobrunaggregator/jobrunaggregatorlib/ci_data_client.go:125-127`
- concern: `UpgradeType != "multi"` evaluates to SQL `NULL` when `UpgradeType` is null, so the `WHERE` clause excludes that row before the legacy fallback at line 127 can use it. If legacy non-upgrade rows have null upgrade types, this silently removes their baselines. Can the table data or view definition confirm that these rows always have a populated `UpgradeType`? Otherwise the predicate needs explicit null handling.
- excerpt: |
    AND UpgradeType != "multi"
    AND (
        (IFNULL(FromRelease, "") = "" AND (MasterNodesUpdated = "N" OR MasterNodesUpdated IS NULL))

## Checked

- `CONTRIBUTING.md` review guidance and the changed Go code: no actionable standards findings.
- Current Sippy `/api/releases` uses `release_attrs`, date-only `development_start`, and `product: "OCP"`. The PR description's "OPC" appears to be a typo.
- `go test ./pkg/jobrunaggregator/jobrunhistoricaldataanalyzer ./pkg/jobrunaggregator/jobrunaggregatorlib` passed.
- The PR's row partition matches the disruption `GetKey()` fields for populated `FromRelease` values.

## Open questions

- Do historical non-upgrade rows in `BackendDisruptionPercentilesByDateV5` ever have a null `UpgradeType`? If so, should they be retained by this query?
