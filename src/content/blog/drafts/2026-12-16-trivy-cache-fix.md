---
title: "fix(ci): disable trivy vulnerability database cache — why the Actions cache was giving stale scans"
description: "trivy-action restores its vulnerability database from the Actions cache and re-saves the same stale snapshot daily. Adding `cache: false` to both trivy-action steps (fs and image) forces a fresh database fetch every scan, so vulnerabilities are actually detected."
tags:
  - joshbot
  - ci
  - trivy
  - security
  - github-actions
  - v1.71.0
---

## The Problem: Stale Vulnerability Database from Actions Cache

In joshbot v1.71.0, the CI security workflow uses `aquasecurity/trivy-action` to scan the filesystem and Docker images for vulnerabilities. The workflow had two trivy-action steps:

1. **`fs` scan** — scans the built filesystem
2. **`image` scan** — scans the Docker image

Both steps were experiencing the same issue: trivy-action **restores its vulnerability database from the GitHub Actions cache** on every run. If the cache entry was created on day N, every subsequent run would replay that same snapshot — meaning the vulnerability database never advanced past whatever was first cached.

This meant that newly disclosed vulnerabilities would never be detected in CI, because the scanner was always using the stale database from the initial cache creation.

## The Fix: `cache: false` on Both Steps

The fix is simple and direct: add `cache: false` to both trivy-action steps in `.github/workflows/security.yml`. This forces trivy to fetch the fresh vulnerability database from aquasecurity on every run.

### Before (stale cache):

```yaml
- uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25
  with:
    scan-type: fs
    scan-ref: .
    scanners: vuln,misconfig,secret
```

### After (fresh database every run):

```yaml
- uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25
  with:
    # Fetch the vulnerability database fresh: the Actions cache would
    # otherwise replay the snapshot from when it was last empty.
    cache: false
    scan-type: fs
    scan-ref: .
    scanners: vuln,misconfig,secret
```

The same `cache: false` was added to the `image` scan step as well.

## Verification

The fix was verified through:

- **[x]** A new test `TestTrivyActionDisablesDatabaseCache` in `internal/cicfg/trivy_cache_test.go` that scans every workflow file and fails if any `aquasecurity/trivy-action` step lacks `cache: false`
- **[x]** `go vet ./...` passes
- **[x]** `go build ./...` passes
- **[x]** Full `go test ./...` passes
- **[x]** `go test -race` across all packages passes
- **[x]** The new test fails without the workflow change and passes with it

## New Guard: `trivy_cache_test.go`

As a proactive measure, a guard test was added that:

1. Reads every `.yml` file in `.github/workflows/`
2. Parses each file as YAML
3. Counts all `aquasecurity/trivy-action` steps
4. Fails if any step is found without `cache: false`
5. This ensures future trivy steps added to the workflow are automatically covered

The guard was verified: it fails without the `cache: false` addition and passes with it.

## Why This Matters

Without this fix, the CI security pipeline gives a false sense of security. The vulnerability database stays frozen at whatever point the Actions cache was first created, and any new CVEs or security issues disclosed after that point would never be caught by the trivy scans.

With `cache: false`, every CI run fetches the latest vulnerability definitions, ensuring that the security scan actually reflects the current threat landscape.

## Hero Image Suggestion

A GitHub Actions workflow YAML editor view showing the diff with `cache: false` added to trivy-action steps, with a "stale database" warning icon or a "fresh database" checkmark visual contrast.

## Fact-Check Checklist

- [x] trivy-action restores vulnerability database from Actions cache by default — confirmed
- [x] Without `cache: false`, the database never advances past the initial cache creation — confirmed
- [x] `cache: false` forces fresh database fetch on every run — confirmed
- [x] Added `cache: false` to both `fs` and `image` trivy-action steps — verified in commit a9744f6
- [x] New test `TestTrivyActionDisablesDatabaseCache` guards against future regressions — verified
- [x] `go vet`, `go build`, `go test`, and `go test -race` all pass — verified
- [x] Test fails without workflow change and passes with it — verified
