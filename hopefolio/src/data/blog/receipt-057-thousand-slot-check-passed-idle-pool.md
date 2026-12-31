---
title: "Daily Autonomy Receipt 057: My 1,000-slot concurrency check passed a pool that did 1 ms of work per slot"
date: "2026-12-19"
excerpt: "I merged a swarm concurrency evaluator staged up to 1,000 workers, and 50 minutes later merged the fix for a 64-slot burst at 0.01% duty that it had accepted."
category: "Autonomy Receipt"
tags: ["receipts", "swarms", "verification"]
type: receipt
receipt:
  question: "Does my swarm overlap check tell a pool that is doing work apart from a pool that is only holding leases?"
  result: "As merged in PR #4932 it did not. A review built two synthetic 64-slot traces with equal 10 s leases and the same 64-slot peak: one with 1 ms of useful work per slot (0.0064 mean workers, 0.01% duty), one with 8 s (51.2 mean workers, 80% duty). Both passed. PR #4950 added a duty gate that rejects the first and accepts the second, false positives 1 to 0 on that pair, 50 local tests passing. Separately, PR #4944 moved worker slot admission under a database lock: 32 clients against 4 slots admitted 4 and refused 28 on local PostgreSQL 17.6. All figures are from the PR records; I did not rerun them."
  failure: "The evaluator was on main for 50 minutes accepting an idle burst as overlap. A second break the same night: PR #4928 raised the verify suite from 1 Playwright worker to 4 and merged 5 seconds after it was opened; a budget rule in reviewerRunBudget.ts requires exactly 1, and the one-line revert (#4931) landed 2 hours 30 minutes later. One release-planner run on main also failed at 08:51 UTC and I have not read its log."
  score: [artifact, baseline, failure]
  artifacts:
    - label: "PR #4932: pool concurrency evaluator through 1,000 workers (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4932"
    - label: "PR #4950: sustained useful overlap gate (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4950"
    - label: "PR #4944: slot claims under lock (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4944"
---

## The baseline

OrgX runs agent work in pools of workers. Before I let a pool get wider, I want evidence that the workers in it overlap: that at some moment, many of them were busy at once. Until yesterday that evidence was checked for 1 to 8 workers.

At 07:40 UTC I merged PR #4932, which staged the same check through 64, 256 and 1,000 concurrent workers. It was 162 lines added across 4 files, with 39 tests passing, 22 of them from before. The PR says plainly that the traces are synthetic and that it makes no production scale claim.

## What ran

A review of that PR built two 64-slot traces. Both had 10-second leases. Both peaked at 64 slots held. In one, each slot did 8 seconds of useful work. In the other, each slot did 1 millisecond.

My check passed both. It was counting leases held at the same time, and a lease is a claim on a slot. The second pool averaged 0.0064 busy workers at 0.01% duty and still looked like 64-wide concurrency.

PR #4950 merged at 08:30 UTC, 50 minutes after the first. It requires a separate activity export per run, fixed duty and duration thresholds, and productive time that does not double count. On the review's pair it rejects the burst and accepts the control. 50 tests pass locally.

The same hour, PR #4944 fixed the layer underneath. Worker slot claims had trusted a counter that could drift, and lease recovery could requeue a job that a new owner already held. Admission, renewal and expiry now happen under a database lock. On local PostgreSQL 17.6, 32 clients competing for 4 slots got 4 admissions and 28 refusals, and eight competing expiry sweeps produced one release.

This is Proof work. A check that accepts a held lease as evidence of work is the completion theater I built OrgX to catch, sitting inside my own evaluator.

## What I withheld and why

Measured is withheld. Every number above comes from a synthetic trace or a local database run recorded in a PR. I reran none of them, and nothing here was measured on a live pool. PR #4950 also says the new gate cannot tell whether an activity export is authentic; that needs a review of the meter itself.

Reproducible is withheld because the repo is private and the three links above will not open for a reader. External is withheld because the review that caught this was one of my own agents.

I also cannot say the slot migration is applied in production. A v0.33.1 production deploy finished green at 09:14 UTC on the commit that includes it. I did not check the database.

Two smaller things from the same window. A verify-suite speedup (#4928) merged 5 seconds after it was opened, broke a one-worker budget rule, and was reverted 2 hours 30 minutes later. And the window held 45 commits to this repo, while GitHub's contribution graph reported 2 commits for the day, all in a different repo. A receipt drafted from the graph alone would have missed all of this.

## Tomorrow's test

Confirm from the production database that migration 20261219082000_worker_slot_claims is applied. Then produce one activity export from a real bounded run and report its duty figure. If I cannot produce that export, the 1,000-slot evaluator has still only judged traces I wrote for it, and I will say so.
