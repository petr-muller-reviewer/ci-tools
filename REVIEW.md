---
pr: openshift/ci-tools#5114
title: "prowgen: use preset for registry pull credentials volume"
head_sha: 04e95bad7a4ee2a7988fcada9a33635b02126e1f
base: main
reviewed_at: 2026-12-23T15:37:16Z
verdict: request-changes
refresh_log:
  - at: 2026-12-01T12:36:46Z
    old_sha: d0e58991134414f79504e9a11d9be165b1c28e39
    new_sha: 8b274c7d8aba6fd0931e652348ad056c57cec667
    summary: "Force-push addressed the controller-fixture finding: tests now use the real DefaultPeriodic with a shared preset-aware test config, so the injected pull-secret volume/mount is asserted."
  - at: 2026-12-23T15:37:16Z
    old_sha: 8b274c7d8aba6fd0931e652348ad056c57cec667
    new_sha: 04e95bad7a4ee2a7988fcada9a33635b02126e1f
    summary: "Rebase kept the PR-level diff and production implementation unchanged, but the prpqr test now references a removed prowConfig field; added a blocking compile finding and changed the verdict to request-changes."
---

# Review

## Verdict

Request changes: the production change remains small and correctly targeted, but the rebased head `04e95bad` does not compile its prpqr reconciler tests.

The preset exists in `openshift/release` main with the exact label/mount/secret contract (re-applied in #78007), and the config-mirroring bug that dropped `presets` when rewriting Prow config was fixed in #5020 and is present at HEAD. Every producer of prowgen-based ProwJobs either loads presets via `prowconfig.Load` (`defaultPresubmits`/`defaultPeriodics`) or calls `DefaultPeriodic` explicitly (prpqr, multi-pr, ephemeralcluster), so the removed inline mount is re-injected at defaulting time. The earlier test-fidelity gap was addressed at `8b274c7`, but the December 23 rebase removed the prpqr test case's `prowConfig` field while leaving an assignment to it. The package now fails compilation before any test can run.

## What this PR does

- Adds `presets.ci.openshift.io/registry-pull: "true"` to every `JobBase` built by `NewProwJobBaseBuilder`, so presubmits, postsubmits, periodics and promotion jobs all match the new preset.
- Removes the hardcoded `pull-secret` volume and `/etc/pull-secret` mount from `defaultPodSpec`, while keeping the `--image-import-pull-secret=/etc/pull-secret/.dockerconfigjson` argument inline (presets cannot inject args).
- Regenerates the prowgen unit fixtures, controller fixtures and integration outputs to match.

Since previous review (`d0e58991` -> `8b274c7`):

- Adds `pkg/testhelper/prow/config.go` (`ConfigWithRegistryPullPreset`) mirroring the release-side preset.
- multi-pr and prpqr test getters now return the real `*prowconfig.Config` from `Defaulter()`, and their fixtures show the preset-injected `/etc/pull-secret` mount and `pull-secret` volume.
- Expected Prow defaulting side effects now appear in those fixtures (`cluster: default`, `prowjob_defaults.tenant_id: GlobalDefaultID`).

Since previous review (`8b274c7` -> `04e95bad`):

- The author force-pushed a single rebased commit onto current `main`. The PR-level diff remains 243 files with 619 insertions and 1655 deletions, and the production preset implementation is unchanged.
- The rebase introduced a compile error in `pkg/controller/prpqr_reconciler/prpqr_reconciler_test.go:464`: the per-case `prowConfig` field was removed while a private-repo branch still writes to it.
- Activity since December 1: two `/test e2e` requests, a non-required `ci/prow/breaking-changes` failure at the old SHA, and hector-vido's December 23 `/lgtm`, which the force-push then cleared.

## Findings

### [blocking] Rebased prpqr test no longer compiles

where: `pkg/controller/prpqr_reconciler/prpqr_reconciler_test.go:33-38`, `pkg/controller/prpqr_reconciler/prpqr_reconciler_test.go:463-465`

- excerpt: |
    if strings.HasPrefix(tc.name, "private repo") {
        tc.prowConfig.Plank.DefaultDecorationConfigs = artifactTestConfig().Plank.DefaultDecorationConfigs
    }

- concern: The test case struct at lines 33-38 no longer declares `prowConfig`, but the private-repo branch still assigns to `tc.prowConfig`. This is a compile-time failure: `go test ./pkg/controller/prpqr_reconciler -run '^$'` at `04e95bad` exits 1 with `tc.prowConfig undefined`. Restore the per-case config and apply the registry-pull preset to it, or otherwise preserve the private decoration defaults before constructing `fakeProwConfigGetter`.

### [nit] Magic label string with an unclear TODO

where: `pkg/prowgen/jobbase.go:88-91`

- excerpt: |
    Labels: map[string]string{
        // TODO(muller): inline for now to avoid triggering all image build, move to a named constant later
        "presets.ci.openshift.io/registry-pull": "true",
    },

- concern: This is an inline literal whose TODO does not explain what "avoid triggering all image build" means. Now that `pkg/testhelper/prow.ConfigWithRegistryPullPreset` also hardcodes the label, the key exists in three places (release preset, jobbase, test helper); a documented constant for the ci-tools copies would reduce typo risk and make the contract discoverable.

### [question] Rollout order and regenerating openshift/release

where: `pkg/prowgen/jobbase.go:88`, `pkg/prowgen/podspec.go:23-25`

- excerpt: |
    // /etc/pull-secret mount provided by registry-pull preset in Prow config
    "--image-import-pull-secret=/etc/pull-secret/.dockerconfigjson",

- concern: This makes the preset a hard runtime dependency for every generated job (and for dynamically created multi-pr/prpqr/ephemeralcluster/rehearse jobs). `ci/prow/breaking-changes` will fail until `openshift/release` jobs are regenerated with this prowgen; that check is non-required, so the failure is expected. Confirm the intended order is: merge this, then immediately run `make jobs` / `make update` in `openshift/release` (the preset itself is already in release main).

## Resolved

### [should-fix] Controller fixtures no longer model a runnable pod

Resolved at `8b274c7` (`d0e58991` -> `8b274c7`).

where (original): `cmd/multi-pr-prow-plugin/server_test.go:856-866`, `pkg/controller/prpqr_reconciler/prpqr_reconciler_test.go:598-608`

- concern (original): The fake `DefaultPeriodic` was a no-op, so the multi-pr and prpqr fixtures showed ProwJobs with `--image-import-pull-secret` but neither the mount nor the preset label; the tests did not prove the preset dependency.
- resolution: `fakeProwConfigGetter.Defaulter()` now returns the real `*prowconfig.Config`, and both suites seed it with `prowtest.ConfigWithRegistryPullPreset()`. The regenerated fixtures include `/etc/pull-secret` and the `pull-secret` volume, so the contract is now exercised end to end. `go test` for both packages passes at the new head. The December 23 rebase retains this setup but introduces a separate compile regression in the prpqr test, tracked as a blocking finding.

## Checked

- Compile check at `04e95bad`: `go test ./pkg/controller/prpqr_reconciler -run '^$'` fails at `prpqr_reconciler_test.go:464:8` because `tc.prowConfig` is undefined. The check ran against an archived copy of the PR head.
- The release preset matches the removed inline definition exactly: label `presets.ci.openshift.io/registry-pull: "true"`, `volumeMounts: /etc/pull-secret` (`readOnly: true`), `volumes: pull-secret -> secret registry-pull-credentials` (`openshift/release` #78007).
- The test-side preset in `pkg/testhelper/prow/config.go` mirrors those fields exactly, so the controller fixtures now assert the same injected mount/volume the release preset provides.
- The earlier rehearsal breakage is addressed: `private-prow-configs-mirror` now marshals the full `*prowconfig.Config`, preserving `JobConfig.presets` (#5020); `determinize-prow-config` already does the same, and `sanitize-prow-jobs` preserves labels.
- All ProwJob producers are covered: static configs get presets merged by `prowconfig.Load`; prpqr, multi-pr and ephemeralcluster call `DefaultPeriodic`; rehearse (`pkg/config/release.go:146`) and prow-job-runner load through Prow defaulting; `config-change-trigger` and `cvp-trigger` operate on already-defaulted jobs.
- `periodic.Labels` still carries the preset label in the controllers (it comes from `GeneratePeriodicForTest` -> `JobBase.Labels`), so `DefaultPeriodic` does inject the mount in production.
- Promotion and release-controller postsubmits/periodics go through the same `NewProwJobBaseBuilder`, so they receive the label.
- No prowgen mutator adds extra containers, and neither ci-tools nor Prow decoration uses a `pull-secret` volume name, so the preset merge will not hit a duplicate-volume error for generated jobs.
- Tests pass at `8b274c7`: `go test` for `pkg/prowgen`, `pkg/controller/ephemeralcluster`, `pkg/controller/prpqr_reconciler`, `cmd/multi-pr-prow-plugin`, `cmd/ci-operator-prowgen`, `cmd/repo-init`, `pkg/rehearse`, `cmd/prow-job-runner`, `cmd/prow-job-dispatcher`, `cmd/cvp-trigger`, `cmd/config-change-trigger`, `pkg/controller/promotionreconciler`, plus the touched controller suites at that head. `gofmt` and `go vet ./pkg/prowgen/...` were clean.

## Open questions

- Should multi-pr and prpqr copy `periodic.Labels` onto the ProwJob metadata (instead of only their synthetic labels)? It is not required while `DefaultPeriodic` merges the spec, but it would make the ProwJob self-describing and match what ephemeralcluster and rehearse already do.
- Is the inline-label TODO intended as a blocker before the follow-up compositional presets land? If so, a tracking issue would make that explicit.
