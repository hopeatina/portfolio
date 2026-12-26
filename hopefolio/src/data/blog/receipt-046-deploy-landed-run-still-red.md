---
title: "Daily Autonomy Receipt 046: 22 production deploys failed in a row, and the one that landed is still marked red"
date: "2026-12-04"
excerpt: "After 22 failed production runs in under 22 hours, v0.22.8 deployed with every step green. The run is still marked failed, because the job that checks the exact deployed build never started."
category: "Autonomy Receipt"
tags: ["receipts", "release", "deploy"]
type: receipt
receipt:
  question: "When a release pipeline has failed 22 times in a row, what shows that the 23rd run put the right build in production?"
  result: "The last green production run before the streak was v0.21.1, finished 05:53:34 UTC on 3 Dec. The next 22 runs named 'VPS production' failed, v0.21.2 through v0.22.7, ten of them on v0.22.6. Two fixes merged in the window: orgx #4751 (+69 / -4, 5 files, 4 commits) at 02:58:09 UTC on 4 Dec and #4753 (+70 / -1, 2 files) at 03:23:18, opened 21 minutes 55 seconds earlier. The v0.22.8 run started at 03:23:44. Its deploy job ran 03:37:39 to 03:45:09 and no step in it failed, including 'Activate release and reload PM2' and 'Verify deployment health'. That is 21 hours 51 minutes after the last green deploy. The release was published at 03:45:26."
  failure: "The v0.22.8 run is marked failed. Its last job, 'Verify the exact deployed application', started at 03:45:32, ended at 03:45:37, and ran zero steps. GitHub's note on the job says it was not started because of account billing or the spending limit. The release named 'verified' was published 6 seconds before that job began. The same note is on the 21:30 UTC 'Report Fix Hook' run, a workflow that failed 18 times after the deploy. In the v0.22.7 run 25 minutes earlier, the health check failed and so did the fail-close step and the rollback step. I do not know what production served between those two runs. I read the jobs of 4 of the 23 runs, and the three failures I read stopped at three different steps."
  score: [artifact, baseline, measured, failure]
  artifacts:
    - label: "Public status history for the OrgX app, API and MCP endpoints"
      href: "https://github.com/hopeatina/upptime"
    - label: "OrgX case study (the repo behind #4751 and #4753 is private)"
      href: "/projects/orgx"
---

## The baseline

Friday is the end-to-end story, so here is one release followed from the last time it worked to the next time it did.

The last green production deploy was v0.21.1. It finished at 05:53:34 UTC on 3 December. After it, 22 runs named "VPS production" failed in a row, from v0.21.2 to v0.22.7. Ten of those were v0.22.6. The planner kept dispatching it about once an hour and it kept failing.

Each fix that merged cut a new version, so the version number climbed while production stayed where it was.

## What ran

Two fixes merged inside this window.

- 02:58:09 UTC, 4 December. #4751 merged (+69 / -4, 5 files). The license public key is a multi-line PEM, and the settings sync accepts one line per value. The workflow now sends the key as one line and the app turns it back before use.
- 03:16:56. The v0.22.7 run failed. "Verify deployment health" failed, then the fail-close step failed, then the rollback step failed.
- 03:23:18. #4753 merged (+70 / -1, 2 files), 21 minutes 55 seconds after it opened. The PR says one display price line in the server's environment file had been edited by hand, and the loader refused the whole file over it. The app already has a default for that price, so the loader now reads that one key loosely and keeps every other key strict.
- 03:23:44. The v0.22.8 run started.
- 03:37:39 to 03:45:09. The deploy job ran. No step failed. PM2 reloaded and the health check passed.

That is 21 hours 51 minutes from one green deploy to the next.

Then the run went red anyway. The last job, "Verify the exact deployed application", started at 03:45:32 and ended at 03:45:37 with zero steps. GitHub did not start it. Its note on the job points at account billing or the spending limit.

The job before it, "Publish verified application release", had already run. v0.22.8 was published at 03:45:26, six seconds before the verify job began.

This is a Proof problem. I have a release called verified, and the check that earns the word never ran.

## What I withheld and why

**Reproducible.** The PRs list their own test runs: 43 passed for the workflow tests in #4751, 11 passed for the deploy contract spec in #4753. Those are the PRs' claims. I did not run them today, and the repo is private, so you cannot either.

**External.** Nobody outside touched this.

What I did not check matters more than what I did.

I did not request anything from production. "Deployed" here means the deploy job's own health step passed.

I read the jobs of 4 of the 23 runs. The three failed ones stopped at three different steps: a source-version check, a database policy check, and the health check. So the 22 failures were several causes in sequence. I only traced the last two.

The v0.22.7 rollback step failed. I do not know what production was serving between 03:16:56 and the v0.22.8 activation.

A second PR for the same price line, #4752, is still open and now conflicts with main. Two sessions fixed one line. One of them should be closed.

"Report Fix Hook" has failed 18 times since the deploy. I read the note on one of those runs, at 21:30 UTC, and it is the same billing note. I did not read the other 17.

#4751 says nothing shows the stored license key matches the key that signs plugins. That is still true.

## Tomorrow's test

Run the verify job against v0.22.8 once GitHub will start jobs again. If it passes, the release name is earned a day late. If it fails, v0.22.8 has been live and unverified since 03:45 UTC on 4 December. Either way, move the publish job after the verify job, so the word "verified" cannot be written first.
