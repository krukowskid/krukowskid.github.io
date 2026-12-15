---
excerpt: "Required status checks are a fixed list of names, and path filters make that list lie. rollcall is a free GitHub App that gives you one required check which turns green only when everything that actually ran on the commit has passed."

title: "Required Checks vs Path Filters: One Check That Waits for Whatever Actually Ran"

image: /assets/posts/2026-12-15-Required-Checks-vs-Path-Filters-One-Check-That-Waits-for-Whatever-Actually-Ran/header.webp

date: 2026-12-15

categories:
  - Blog

tags:
  - GitHub Actions
  - CICD
  - GitHub
  - Cloudflare

related_posts:
  - _posts/2026-02-21-Passing-Environment-Secrets-and-Variables-to-Reusable-Workflows-in-GitHub-Actions.md
  - _posts/2025-03-20-GitHub-Cross-Organization-Repository-Access.md
---

* toc
{:toc .large only}

# Introduction

You open a pull request that changes one line in `README.md`. CI is quiet, because your workflows have `paths`
filters and none of them care about docs. And the merge button is grey:

> **test** — Expected — Waiting for status to be reported

It will wait forever. The `test` workflow was never going to run, so the `test` check is never going to report.

I got tired of seeing this, so I built **rollcall**: a GitHub App that gives you one required check,
`actions-rollcall`, which turns green only when **every check that actually ran** on the commit has passed.
Nothing to list by name, no runner sitting and polling, and path filters just work. It is free to use as a hosted
beta, and the code is source-available, so you can also host it yourself.

# The Problem

Required status checks are a **fixed list of names**. GitHub does not know which workflows were supposed to run for
a commit; it only knows that a check called `test` must report success. Add a path filter, which is exactly what you
should do to save runner minutes:

```yaml
on:
  pull_request:
    paths:
      - "src/**"
      - "package.json"
```

Change only docs, and the workflow does not run, the required `test` check never appears, and the pull request is
stuck. The same thing happens with `branches` filters, and with the jobs of a reusable workflow whose calling job
was skipped by an `if:`: their checks are never created.

It hurts most in a **monorepo**. With a workflow per service or package, each filtered to its own directory, almost
every pull request touches only a few of them, and no fixed list of required checks fits all pull requests. Require
every service's checks and most pull requests are stuck. Require none and nothing stops a broken service from
merging.

This is not a new complaint. [Required workflows should only be required if run](https://github.com/orgs/community/discussions/13690)
has been open in GitHub's community feedback since March 2022, and
[Allow required checks to pass/skip when using path filtering](https://github.com/orgs/community/discussions/44490)
since January 2023. Hundreds of upvotes each, both still "In Backlog".

Meanwhile teams pick one of three bad options: drop required checks, remove path filters and run everything on
every change, or add a gate job that summarises the rest.

# Existing Workarounds

Gate jobs and apps already exist, each with a trade-off:

| | rollcall | [merge-gatekeeper](https://github.com/upsidr/merge-gatekeeper) and similar | [alls-green](https://github.com/marketplace/actions/alls-green) | Check Enforcer | [policy-bot](https://github.com/palantir/policy-bot) |
|---|---|---|---|---|---|
| Works across workflows | ✅ | ✅ | ❌ one workflow | ✅ | ✅ |
| Nothing to list by name | ✅ | ✅ | ✅ | ✅ | ❌ |
| Commit where nothing ran | green | green | n/a | stays pending | depends on policy |
| Reports failure early | ✅ | ✅ | ✅ | ❌ | ✅ |
| Runner time | none | a runner for the whole CI | none | a short job per event | none |
| Checks from other apps | ✅ | ✅ | ❌ | ❌ | ✅ by name |
| Hosting | hosted or Cloudflare Worker | none | none | none | your server |

Merge-queue products like Mergify or Aviator solve this and much more, for money. What I could not find was
event-driven "wait for everything that actually ran", with no runner time and no list of names.

# Meet rollcall

rollcall takes a roll call: it sees which checks showed up on the commit, waits for them, and reports one
`actions-rollcall` check. It counts GitHub Actions jobs on any runner (GitHub-hosted, self-hosted or third-party),
check runs from other GitHub Apps, and commit statuses.

![actions-rollcall as the only required check in a pull request's checks list](/assets/posts/2026-12-15-Required-Checks-vs-Path-Filters-One-Check-That-Waits-for-Whatever-Actually-Ran/checks.webp)

On every relevant event it reads all checks on the commit again and decides:

- **any check failed, was cancelled or timed out → failure, at once**, without waiting for the rest. In the first
  test, the red check was published about 6 seconds after the failing one;
- **anything still queued or running → in progress**;
- **everything passed** (success, neutral or skipped) **→ success**, after a short settle window.

A workflow skipped by a path filter never shows up, so it is never waited for. The docs-only pull request goes green
on its own.

**The settle window** handles one subtle part. Workflows register a few seconds after a push, not all at once, so
rollcall goes green only after a quiet period with no new checks: 45 seconds by default. On normal CI this costs
nothing, because checks appear in the first seconds and CI runs for minutes. Failures skip the window.

**Re-runs** work as you would expect: re-running a failed job, or clicking **Re-run** on the `actions-rollcall`
check, re-evaluates the commit.

**Other gates** (merge-gatekeeper, Check Enforcer, another rollcall instance) are not waited for while they run, but
their failures still count. Two "wait for everything" gates waiting for each other is a real deadlock; I hit it
during testing.

# Getting Started

1. Install [actions-rollcall](https://github.com/apps/actions-rollcall) on your repositories.
2. In a branch ruleset, require the status check **`actions-rollcall`** with the app as its source, so that no
   workflow can fake it.
3. Remove the other required checks.
4. Keep an admin bypass, so you can still merge if rollcall is ever down.

There is no configuration to write. If you need to tune it, add `.github/actions-rollcall.yaml`:

```yaml
ignore:                # check names that never count; "*" matches any text
  - "Codacy*"
expect:                # checks to wait for before they appear
  - "jest Tests"
settle_seconds: 45     # quiet period with no new checks before green (0-600)
timeout_seconds: 3600  # fail if checks are still running after this long (60-86400)
```

The file is read **only from the default branch**, so a pull request cannot change the rules it is judged by. You
never list the checks that run; `expect` is only for checks that can appear after everything else has finished, such
as a report posted by a `workflow_run` workflow.

The app reads checks, statuses, Actions, pull requests and that one file, and writes only its own check runs. It
cannot read your code or secrets.

# The Trust Model

**rollcall judges the checks that run, not the workflows that should have run.** For `pull_request` workflows,
GitHub uses the workflow files from the pull request's branch, so its author can delete a failing job, skip it with
`if: false`, or rename it to match an `ignore` pattern.

Native required checks are not immune either: an author can turn a required job into `exit 0`. The difference is
that a required check that disappears shows as "Expected" and blocks the merge. With rollcall, a missing check
does not block unless you name it. For checks that must run:

- list them in **`expect`**, which brings back the "Expected" behaviour for those names;
- require review of `.github/workflows/` with **CODEOWNERS**;
- for security and compliance checks, use a ruleset with **Require workflows to pass before merging**.

# How It Is Built

rollcall runs on **Cloudflare Workers** with **Durable Objects**, one per commit, keyed by
`installation/owner/repo@sha` and backed by SQLite. That maps almost one to one onto the problem: a small piece of
state with timers, per commit, with serialized access so two webhooks never race. A single Durable Object alarm
covers the 5-second debounce, the settle window, the timeout and retention (state is deleted 7 days after the last
event).

It is **event-driven**: `pull_request`, `check_run`, `check_suite`, `workflow_job`, `workflow_run` and `status`
webhooks (plus `merge_group` for merge queues) make it re-read the commit's checks and evaluate again. Nothing polls.

There is **no Octokit**: a small client on Web Crypto and `fetch`, with `yaml` as the only runtime dependency. One
fun detail: GitHub hands out app keys as PKCS#1, while Web Crypto imports only PKCS#8, so the key is wrapped in
PKCS#8 DER by hand.

GitHub **does not retry failed webhook deliveries**, and for a gate a lost event means a stuck pull request. So every
10 minutes a cron trigger lists the app's deliveries from the last hour and redelivers the ones that failed with a
network error, 429 or 5xx. The result is served at
[`/status`](https://rollcall.cloudchronicles.blog/status), which returns 503 when deliveries were lost, signatures do
not match, the GitHub API fails or the cron stalls. Any uptime monitor can watch it.

Before launch I also did a security pass: bounded retries, state dropped when the app loses access, summaries capped
to GitHub's size limit, a glob matcher without regular expressions, and a fix so that a failing job renamed to look
like a gate cannot hide. One honest caveat: fork pull requests waiting for "Approve and run" keep rollcall pending,
but that is covered by unit tests only; I have not yet tried it with a real fork.

# Free Beta and the License

- **Hosted:** install [actions-rollcall](https://github.com/apps/actions-rollcall). Free, best effort, no SLA.
- **Self-hosted:** your own Cloudflare Worker and GitHub App in about 10 minutes; the Workers Free plan is enough to
  start. See the [README](https://github.com/krukowskid/actions-rollcall#self-hosting).

If rollcall catches on, and GitHub does not ship a native alternative in the meantime, I am happy to offer a hosted
version with an SLA for a small fee, enough to cover the infrastructure and the time spent maintaining it.

The license is **FSL-1.1-ALv2** (Functional Source License, Apache 2.0 future license). You can use, modify and
self-host rollcall for any purpose, commercial ones included, in your company or for a client. You cannot offer it,
or something substantially similar built from it, as a competing commercial product or service. Two years after
each release, that release becomes Apache 2.0. Until then it is source-available ("fair source"), not OSI open
source.

# Summary

Required status checks ask "did these named checks pass?". With path filters, the honest question is "did
everything that ran pass?". Until GitHub answers those community threads, rollcall answers the second question with
one required check: green when everything that ran has passed, red within seconds of a failure, and no runner time
spent waiting.

- Install the app: [github.com/apps/actions-rollcall](https://github.com/apps/actions-rollcall)
- Code, docs and self-hosting: [github.com/krukowskid/actions-rollcall](https://github.com/krukowskid/actions-rollcall)
- Live status: [rollcall.cloudchronicles.blog/status](https://rollcall.cloudchronicles.blog/status)

Issues are very welcome: bugs, a check source that rollcall miscounts, or a setup where it does not fit. Pull
requests are not accepted for now.
