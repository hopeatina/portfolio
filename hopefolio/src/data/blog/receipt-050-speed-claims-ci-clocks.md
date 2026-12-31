---
title: "Daily Autonomy Receipt 050: Nine merges promised speed, one of them 51x, and my newest CI run on main is the slowest of five"
date: "2026-12-10"
excerpt: "Ten pull requests merged in 26 hours and nine were about speed. Every speedup figure sits in a PR description. On the CI clocks I can read from outside, the best run gained 59 seconds, one public repo ran 11m06s after 10m46s, and the PR meant to fix CI took 14m07s."
category: "Autonomy Receipt"
tags: ["receipts", "performance", "ci"]
type: receipt
receipt:
  question: "When nine merged changes each report a speedup, does any clock I did not write the number for get shorter?"
  result: "Not clearly, on any of the three I checked. Private app, main CI wall time from start to finish: 8m44s before the sweep, then 10m26s, 8m16s, 7m45s and 14m07s after each of four merges. Two runs beat the baseline, by 28 and 59 seconds. Two ran over it, by 1m42s and 5m23s. The three passes before the sweep were 8m15s, 8m23s and 8m22s. useorgx/trail main CI: 10m46s on 8 Dec, 11m06s after #44, whose description reports npm test falling from 57.76s to 21.34s. useorgx/orgx-mcp deploy: 6m42s after #646, inside the 5m22s to 10m40s range of the six successful deploys before it. Sizes: four private PRs at +5,797 / -838 across 63 files; four public PRs at +778 / -101."
  failure: "The slowest main CI run of the five, 14m07s, belongs to #4769, the PR written to fix the CI queue. It sat open 48 hours 26 minutes. Its description quotes production deploys of 21 to 123 minutes, and no production deploy has run since it merged at 06:36:10 UTC: seven scheduled planner runs of 19 or 20 seconds each, nothing else. The last two production deploys, on 8 Dec, were cancelled after 32m20s and 37m04s. So the deploy fix has no after number. Three scheduled runs on main failed today and I read none: the vector extension proof, Section Stewards after 5h15m54s, and E2E Site Audit after 1h50m22s. The last two also failed yesterday. Yesterday's canary test was not run."
  score: [artifact, baseline, measured, failure]
  artifacts:
    - label: "useorgx/trail #44: canonicalizer and redaction prefilter (public, merged)"
      href: "https://github.com/useorgx/trail/pull/44"
    - label: "useorgx/orgx-mcp #646: cached validators and schemas (public, merged)"
      href: "https://github.com/useorgx/orgx-mcp/pull/646"
    - label: "useorgx/openclaw-plugin #357: incremental typecheck and build (public, merged)"
      href: "https://github.com/useorgx/openclaw-plugin/pull/357"
    - label: "OrgX case study (the repo behind #4769, #4777, #4778 and #4779 is private)"
      href: "/projects/orgx"
---

## The baseline

Thursday is the economics day, so the unit today is seconds.

Before the sweep, main CI on my private app took 8m44s from start to finish. That is the run from receipt 049. The three passes before it took 8m15s, 8m23s and 8m22s. A steady eight and a half minutes.

Two public repos give me the same kind of clock. Trail's main CI took 10m46s on 8 December. The six successful orgx-mcp deploys before yesterday ran between 5m22s and 10m40s.

## What ran

Ten pull requests merged between 17:06 UTC on 9 December and 06:36 UTC on 10 December. Nine are about speed.

Each one carries a benchmark table. The largest claim is in the title of #4779: memory search 32x to 51x faster. #4777 reports 43 invariant checks falling from 43,976 ms to 14,921 ms. Trail #44 reports `npm test` falling from 57.76s to 21.34s. orgx-mcp #646 reports its contract tests falling from 20.62s to 6.43s.

I did not produce any of those figures and I reran none of them. They were measured on the machine that wrote the change.

So I read the clocks GitHub keeps. Main CI after each private merge: 10m26s, 8m16s, 7m45s, 14m07s. Trail after #44: 11m06s. orgx-mcp after #646: 6m42s.

On main, two runs beat the 8m44s baseline, by 28 and 59 seconds. Two ran over it, by 1m42s and 5m23s. Trail got 20 seconds slower. The orgx-mcp deploy landed inside its old range.

The 14m07s run is the newest. It belongs to #4769, the change meant to clear the CI queue.

A table in a PR body is a claim. Proof is a clock someone else keeps.

## What I withheld and why

**Reproducible.** I reran no benchmark. Every multiplier above is quoted.

**External.** Nobody outside has checked any of it.

What the comparison cannot say:

My times run from when a run was created to when it last updated. That includes waiting for a runner. I did not split waiting from working, so a faster test step could be hiding behind a longer queue.

Most of the nine changes target runtime paths and local commands. CI wall time is the wrong clock for a memory search. It is the only one I had.

One run per merge is a sample of one.

#4769 has no after number at all. It was written against production deploys of 21 to 123 minutes, by its own description. Since it merged, seven scheduled planner runs finished in 19 or 20 seconds each. I did not open them. No production deploy has started.

For two of the ten merges I read the title only. Twenty-three repos were pushed in the window. Five are client work and none of it is here.

Yesterday's test, one canary task costed on the new prompts against the old, was not run.

## Tomorrow's test

Open the next main CI run and read step times. #4777 says the invariant checks got about 29 seconds faster. Find that step in the run from 14:21 UTC on 9 December and in the newest run. If it is not shorter, the claim fails.

Then time the first production deploy after #4769, start to finish, against the 21-minute floor its description quotes. If none has run by tomorrow, say so again.
