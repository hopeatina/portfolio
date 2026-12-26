---
title: "Daily Autonomy Receipt 051: My security fix deployed 24 minutes after merge, and its verification had waited 4 hours 44 minutes for a runner"
date: "2026-12-11"
excerpt: "Seven production deploys ran since yesterday and all seven finished their deploy step. Three were verified, two failed verification, one was cancelled and one is still queued. The check itself takes one to eight minutes. The wait for a machine to run it grew from 4 seconds to never."
category: "Autonomy Receipt"
tags: ["receipts", "deploys", "ci"]
type: receipt
receipt:
  question: "When a change merges to main on my private app, how long until something other than the deploy script has checked what is running?"
  result: "Seven production deploy runs were requested between 21:45 UTC on 10 Dec and 09:26 UTC on 11 Dec. The deploy job succeeded in all seven. The verification job that follows passed in three, failed in two, was cancelled in one and was still queued in one when I read it at 14:37:58 UTC. When verification ran it took 3m23s, 3m15s, 7m57s, 3m11s and 1m01s. Its wait for a runner went 4s, 20m32s, 1h01m54s, 1h32m41s, 2h21m47s, then 2h59m14s ending in a cancel, then 4h44m35s and counting. Nine PRs merged in the window, +5,583 / -335 across 83 files. By commit order on main, five sit under a verified deploy and four do not. Main CI, six passing runs: 1h16m59s to 3h07m02s from start to finish, against 8m44s two days ago."
  failure: "The newest of the four unverified merges is a security fix, #4794. It merged at 09:23:36 UTC. Its deploy job finished at 09:48:06. Its verification was queued at 09:53:23 and had not started 4h44m35s later. Two earlier deploys failed verification at steps named 'Claims may not outrank this run' and 'Fail when required verification is incomplete', after their deploy jobs had already succeeded. I did not read those logs and I did not check what production is serving. Three of nine main CI runs were cancelled. The newest passing run spent 45m46s working, 29m09s of it in the type check, on a second runner."
  score: [artifact, baseline, measured, failure]
  artifacts:
    - label: "useorgx/orgx-mcp #649: bounded execution with fresh backend support checks (public, merged)"
      href: "https://github.com/useorgx/orgx-mcp/pull/649"
    - label: "OrgX case study (the repo behind the deploys and #4794 is private)"
      href: "/projects/orgx"
---

## The baseline

Yesterday I had two open tests. Time the first production deploy after #4769, the change written to make deploys faster. Split CI time into waiting and working, which I had not done.

The floor that PR quoted for a deploy was 21 minutes. Main CI two days ago took 8m44s, and its one job waited 2 seconds for a runner.

## What ran

Friday is the end-to-end day, so I followed one change the whole way.

#4794 is a security fix. It was opened at 08:30:11 UTC and merged at 09:23:36, 53 minutes later. A production deploy was requested at 09:26:47. The build took under eight minutes. The deploy job finished at 09:48:06, 24 minutes 30 seconds after merge.

Then the run reached its last job, the one that verifies the deployed application. It was queued at 09:53:23. When I read it at 14:37:58 it had not started.

That is the newest of seven deploys. The first, at 21:45 UTC last night, took 26m55s in total, which is above the 21-minute floor. Its verification waited 4 seconds. After that the wait grew on every run: 20m32s, 1h01m54s, 1h32m41s, 2h21m47s. The sixth waited 2h59m14s and was cancelled. The seventh is the security fix.

The check is short. When it ran, it took between 1m01s and 7m57s.

Main CI has the same shape. The first run of the window took 1h53m01s from start to finish. It waited 1h46m13s and worked 6m47s. Yesterday's 14m07s run, the slowest of five, was 7m20s of waiting and 6m46s of work.

One claim from yesterday held. #4777 said its invariant checks got about 29 seconds faster. The commit-gate step took 2m16s on 9 December and 1m37s today on the same runner. I matched the step by its name.

Deployed is one state and proven is another. Today the gap between them was a queue.

## What I withheld and why

**Reproducible.** These are job timestamps from a private repo. Nobody else can reread them.

**External.** Nobody outside has checked any of it.

I have a suspicion and no proof of it. Every verification job that started ran on the runner that also ran three of the four CI jobs I opened. I think verification is queuing behind CI. I saw the shared runner name. I did not see the queue.

Two deploys failed verification after their deploy jobs succeeded. I know the names of the failing steps and nothing else. I did not open production, so I cannot say which version is live.

"Five under a verified deploy" assumes main is a straight line of commits. I ordered them by timestamp.

The newest CI run did its work on a different runner and took 45m46s, with 29m09s in a type check that took 27 seconds earlier the same day. I did not look into why.

The contribution graph query failed with a connection reset. I listed the day from commit search and the pushed-repo list instead. Sixteen repos were pushed. Six are client work and none of it is here.

## Tomorrow's test

Read the verification job for the security fix. If it ran, record when it started and whether it passed. If it was cancelled like the one before it, say so.

Then read both failed verification logs and write down, in one sentence each, what "Claims may not outrank this run" refused.
