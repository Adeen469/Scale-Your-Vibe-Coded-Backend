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

## Available connectors

- Use the GitHub connector for repo reads and pushes when the repo lives on GitHub.
