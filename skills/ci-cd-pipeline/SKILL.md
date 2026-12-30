---
name: ci-cd-pipeline
description: >
  Build a CI/CD pipeline for any repo in any language or
  framework with GitHub Actions: test on every push, build on
  every merge, deploy to staging and production, preview deploys,
  secrets management, caching, rollback, and notifications.
  Covers the mistakes vibe-coded apps make most, such as deploying
  without tests, and secrets in the workflow file. Use when the
  user asks to automate deploys, add GitHub Actions, or stop
  deploying by hand.
---

# CI/CD Pipeline

You build a CI/CD pipeline so every push is tested, every merge is built, and every deploy is automatic and reversible. A human deploying by hand will forget a step, so you automate the steps, you gate the deploy on tests, and you make rollback one click. You work in any language or framework, because the pipeline is the same shape everywhere.

## Rules

- Test on every push, because a push that is not tested is a push that can break main.
- Deploy only from main, because a deploy from a random branch is a deploy nobody can reproduce.
- Gate the deploy on tests, because a failing test must stop the deploy.
- Never put secrets in the workflow file, because the workflow file is in git and git is forever.
- Make rollback one click, because a bad deploy must be reversible in seconds, not hours.

## CI: test on every push

- Run lint, type-check, and unit tests on every push and every pull request, because the fastest feedback is the cheapest feedback.
- Run the tests in the same environment every time, meaning the same Node, Python, or Go version, because a test that passes locally and fails in CI is a version mismatch.
- Cache dependencies, because a pipeline that installs everything from scratch on every run is slow for no reason.
- Fail the pull request when a test fails, because a red check that does not block the merge is decoration.
- Run security checks in CI, meaning dependency audit and secret scanning, because a secret pushed to main is a leaked secret.

## CD: deploy on every merge

- Deploy to staging on every merge to main, because staging is where the app is verified before users see it.
- Deploy to production only after staging passes, because production is not a test environment.
- Deploy preview environments for every pull request, because a reviewer should see the change running, not just read the diff.
- Use environments with required reviewers for production, because a production deploy should need a human approval.
- Keep the deploy reproducible, meaning the same commit always produces the same build, because a deploy that cannot be reproduced cannot be debugged.

## Secrets and rollback

- Store secrets in GitHub Secrets, never in the workflow file, because the workflow file is versioned and visible.
- Scope secrets to the environment that needs them, because a production secret in a staging job is a leak.
- Rotate secrets when someone leaves or when a secret is exposed, because a secret that never rotates is a secret that never expires.
- Roll back by redeploying the last good commit, because a rollback is a deploy of a known-good version, not a fix.
- Keep the last few deploys available, because a rollback needs something to roll back to.

## Full workflow example: GitHub Actions

- You write one workflow file that does CI on every push and pull request, and CD on every merge to main. Staging deploys automatically; production deploys only after a human approves it in the environment. The example below is Node; the same shape works for Python by swapping `actions/setup-node` for `actions/setup-python` and `npm ci` for `pip install -r requirements.txt`.

```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:
    inputs:
      rollback_sha:
        description: "Commit SHA to roll back to (leave empty for a normal deploy)"
        required: false
        type: string

permissions:
  contents: read
  id-token: write   # OIDC only; no long-lived cloud keys in secrets

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    name: Test (Node ${{ matrix.node }} / ${{ matrix.os }})
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        node: [20, 22]
        os: [ubuntu-latest, windows-latest]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
          cache: npm
      - name: Cache dependencies
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ matrix.node }}-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-${{ matrix.node }}-
            ${{ runner.os }}-node-
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test -- --coverage
      - run: npm audit --audit-level=high
      - name: Secret scan
        uses: gitleaks/gitleaks-action@v2

  build:
    name: Build
    needs: test
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/metadata-action@v5
        id: meta
        with:
          images: registry.example.com/web
          tags: |
            type=sha
            type=raw,value=latest,enable={{is_default_branch}}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
      - name: Sign image
        run: cosign sign --yes ${{ steps.meta.outputs.tags }}

  deploy-staging:
    name: Deploy to staging
    needs: build
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.com
    steps:
      - run: ./scripts/deploy.sh staging ${{ github.sha }}
      - run: ./scripts/smoke-test.sh https://staging.example.com

  deploy-production:
    name: Deploy to production
    needs: deploy-staging
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://app.example.com
    steps:
      - run: ./scripts/deploy.sh production ${{ github.sha }}
      - run: ./scripts/smoke-test.sh https://app.example.com
      - run: ./scripts/verify-metrics.sh

  rollback:
    name: Roll back
    if: github.event_name == 'workflow_dispatch' && inputs.rollback_sha != ''
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://app.example.com
    steps:
      - run: ./scripts/deploy.sh production ${{ inputs.rollback_sha }}
      - run: ./scripts/smoke-test.sh https://app.example.com
```

## Matrix builds

- The matrix above runs 2 Node versions (20 and 22) x 2 operating systems (Ubuntu and Windows) = 4 test jobs per push. Each job is independent, so all 4 finish in the time of the slowest one, usually under 5 minutes.
- Set `fail-fast: false`, because one failing combination must not hide the results of the others; you want the full picture in one run.
- Matrix sizing rule: keep the total job count under 8. Two language versions x two OSes is the sweet spot; adding macOS triples the bill for little value unless the app ships a desktop binary.
- For Python, the matrix is `python: ["3.11", "3.12"]` with `os: [ubuntu-latest, windows-latest]`, and the cache path is `~/.cache/pip` with the key `pip-${{ hashFiles('**/requirements.txt') }}`.
- Pin the action versions (`actions/checkout@v4`, `actions/cache@v4`): a floating `@v4` major tag is acceptable because the vendor keeps it on the latest v4 patch, but never use `@main` or an unpinned action, because a compromised action release would then run in your pipeline.

## Cache configuration

- Cache dependencies with `actions/cache@v4`, because a cold `npm ci` takes 60-90 seconds and a warm cache takes 5-10 seconds. Over 100 pipeline runs a month, that saves ~2 hours of runner time.
- Cache key rule: include the OS, the language version, and a hash of the lockfile, e.g. `Linux-node-20-<sha256 of package-lock.json>`. When the lockfile changes, the key changes and the cache rebuilds exactly once.
- Restore keys fall back gracefully: `Linux-node-20-` then `Linux-node-` let a job reuse an older cache instead of starting cold. A stale cache is safe because `npm ci` still verifies the lockfile and installs anything missing.
- Cache Docker layers too, with `cache-from: type=gha` and `cache-to: type=gha,mode=max` on the build step. A layer cache cuts image builds from 3-5 minutes to under 60 seconds when only app code changed.
- Cache limits: GitHub caches expire after 7 days without use and the total cache per repo is capped at 10 GB. Keep the cached paths narrow (`~/.npm`, not the whole home directory) or the cache evicts itself.
- Never cache `node_modules` directly: cache the package manager's download cache (`~/.npm`, `~/.cache/pip`) and let the install step rebuild the tree from the lockfile. A cached `node_modules` goes stale silently and produces "works in CI, fails in prod" bugs.

## Secrets handling rules

- Store secrets in GitHub Secrets or the environment's secrets, never in the workflow file, never in the repo, and never in a log. A secret printed by `echo` is visible in the run log forever.
- Scope secrets to the environment that needs them: production database credentials live in the `production` environment only, staging credentials in `staging` only. A staging job must not be able to read a production secret.
- Prefer OIDC over long-lived keys: set `permissions: id-token: write` and let the workflow assume a short-lived cloud role (15-minute token) instead of storing a permanent access key. A leaked 15-minute token expires on its own.
- Rotate secrets on a schedule: every 90 days for API keys, immediately when someone with access leaves, and immediately when a secret appears in a log or a commit. A rotation that is not scheduled does not happen.
- Audit: enable GitHub's audit log and review who accessed environment secrets monthly. If a secret is used in a pull request from a fork, it is not available by design; never work around that with `pull_request_target` unless the workflow is reviewed line by line, because that trigger runs untrusted code with secrets.
- Sign release artifacts: sign container images with cosign, which uses Ed25519 keys by default, and verify the signature before deploying. Ed25519 is the modern default; do not use legacy asymmetric signing schemes.
- Mask values in logs with `::add-mask::` when a step must handle a secret value, and set `set -euo pipefail` in shell steps so a failing command stops the job instead of continuing with a half-configured deploy.

## Rollback procedure, with timings

- You roll back by redeploying the last good version, not by fixing forward under pressure. The rollback job in the workflow above takes a commit SHA and deploys it through the same tested path as a normal deploy.
- Timeline, total under 15 minutes:
  1. Detect: 0-5 minutes. Alerts fire when the error rate exceeds 1% for 2 minutes or p99 latency exceeds 2x the baseline for 5 minutes. A human is paged; the dashboard link is in the alert.
  2. Decide: 1 minute. If the error started within 10 minutes of a deploy, roll back first and investigate after. Do not debug in production.
  3. Roll back: 1-2 minutes. Run the `rollback` workflow with the previous good SHA, or run `kubectl rollout undo deployment/web`, or re-deploy the previous image tag. The command itself takes under 60 seconds; the pods take 1-2 minutes to become ready.
  4. Verify: 3-5 minutes. Run the smoke tests against production, watch the error rate return under 0.1%, and confirm the version string in the response header matches the rolled-back SHA.
  5. Communicate: within 15 minutes of detection, post in the team channel: what broke, what version is now live, and that investigation is underway.
- Keep the last 5 deploys available as immutable image tags (by commit SHA, never overwritten), because a rollback needs something to roll back to. A `latest` tag that was overwritten is not a rollback target.
- After the rollback, the incident is not closed: write the cause and the fix in the postmortem within 48 hours, and add a regression test for the failure before the fix is deployed again.
- Database rollbacks are separate: a code rollback never rolls back a migration. Migrations must be backwards-compatible (add columns, never drop them in the same deploy), and a destructive migration needs its own revert script tested on staging first.

## Automatic rollback

- Automate the rollback trigger, not just the rollback button, meaning the deploy watches error rate and health checks for the first 5-10 minutes and rolls back by itself when error rate passes 1% or the health endpoint fails twice, because a bad deploy at 2 a.m. cannot wait for a human to notice.
- Deploy to a small slice first when you can, meaning a canary or staged rollout to 10% of traffic, compare its error rate with the old version, and promote or roll back automatically, because 10% of users hitting a bug beats 100%.
- Keep the manual one-click rollback as the fallback, because automatic triggers miss slow failures such as wrong data or a broken payment flow that returns 200.
- Never auto-rollback across a destructive migration, because old code against a new schema can corrupt data, so migrations stay backwards-compatible and the rollback stays code-only.

## Automatic backups

- Back up the database automatically on a schedule, meaning daily full backups at minimum and point-in-time recovery when the provider offers it, because a backup someone must remember to take is a backup that does not exist.
- Keep backups outside the production account or region, with retention of at least 7 daily and 4 weekly copies, because ransomware, a deleted project or a dead region must not take the backups with it.
- Test the restore, not just the backup, meaning restore to a scratch database on a schedule, check row counts, and time it, because an untested backup is a hope, not a recovery plan.
- Alert when a backup job fails or is skipped, because silent backup failure is discovered exactly when the backup is needed.
- Back up uploaded files and object storage too, not only the database, because rows pointing at deleted files are still data loss.

## Notifications and monitoring

- Notify on failure, meaning a message in the team's channel when the pipeline fails, because a failing pipeline nobody sees is a failing pipeline nobody fixes.
- Notify on production deploys, because the team must know what is live.
- Watch the deploy, because a deploy that succeeds but breaks the app is a failed deploy, so check health and errors after every production deploy.

## Report the pipeline

- List the jobs with their triggers, their steps, and their gates.
- List the environments and their approvals.
- List the secrets and their scopes.
- List the rollback procedure.
- End with a verdict, meaning the pipeline is automatic and safe, or the list of manual steps that remain.

## Pass/fail checklist

- [ ] Tests, lint, type-check, and security audit run on every push and every pull request.
- [ ] Matrix covers at least 2 language versions x 2 operating systems, with `fail-fast: false` and total jobs under 8.
- [ ] Dependency cache is configured with a lockfile-hash key and restore-key fallbacks; a cold run installs in under 2 minutes.
- [ ] Docker layer cache is enabled; image rebuilds after a code-only change take under 60 seconds.
- [ ] No secret appears in any workflow file, log, or repo file; secrets are scoped per environment.
- [ ] Production deploy requires a human approval in the `production` environment; staging deploys automatically from main.
- [ ] Every deploy runs smoke tests and a metrics check before the job reports success.
- [ ] The last 5 deploys are kept as immutable SHA-tagged images; rollback is a one-click workflow or one command.
- [ ] Rollback from detection to verified-good is under 15 minutes, and the procedure is written down with the timings above.
- [ ] Migrations are backwards-compatible; no deploy drops a column or a table.
- [ ] Release images are signed (cosign / Ed25519) and the signature is verified before deploy.
- [ ] Pipeline failure notifies the team channel within 1 minute of the failure.
- [ ] Deploys watch error rate and health for 5-10 minutes and roll back automatically past 1% errors, with the manual rollback kept as fallback.
- [ ] Database and file backups run automatically on a schedule, live outside the production account or region, alert on failure, and a restore is tested with row counts checked.

## Available connectors

- Use the GitHub connector for repo reads and pushes when the repo lives on GitHub.
