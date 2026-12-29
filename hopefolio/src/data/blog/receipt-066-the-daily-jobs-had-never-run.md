---
title: "Daily Autonomy Receipt 066: OrgX's seven daily jobs had never actually run"
date: "2026-12-29"
excerpt: "Scheduled jobs in OrgX were saved without a project, and the queue skips anything without one. All 46 tests in the scheduler's main file passed anyway. Three live fixes later, no job had a piece that passed its check."
category: "Autonomy Receipt"
tags: ["receipts", "architecture", "scheduling"]
type: receipt
receipt:
  question: "Can one of OrgX's seven daily jobs get from its schedule to a finished piece that passes its check?"
  result: "Not as of this morning. Before last night, no scheduled job had ever reached a worker. After the first fix they did, and four have written a first piece. None passed. I reran the tests on the broken code: the 46 in the scheduler's main file pass, and the new one that uses the real queue fails. With the fix, all 49 in the two files pass."
  failure: "Each fix let the jobs reach the next fault: no project, then too little money for the first call, then replies cut off while saving, then a second try that couldn't get its money. Ten scheduled runs failed and the alert that should have emailed me about them sent nothing."
  score: [baseline, measured, failure]
  artifacts:
    - label: "OrgX's live health page, which names the version it is running"
      href: "https://useorgx.com/api/health"
    - label: "The public uptime monitor, one reading a day"
      href: "https://github.com/hopeatina/upptime/commits/master/history/org-x-api-health.yml"
---

## The baseline

OrgX has seven daily jobs, one each for areas like marketing, product and operations. Each is supposed to wake up, write one piece of work, and have it checked.

None had ever reached a worker. The scheduler saved each run without saying which project it belonged to, and the queue skips a run with no project. Last night six came due and all six stopped there. No model was called.

The tests were green. They used a stand-in for the step that creates the run, so nothing noticed the queue would refuse it. This morning I put the bug back and ran the 46 tests in the scheduler's main file. All 46 passed. The new test uses the real step and the real queue, and it fails.

## What ran

With the first fix live, the jobs got further and hit things nobody had seen, because nothing had ever got that far.

| Step | What stopped it | Fix |
|---|---|---|
| Join the queue | No project on the run | Merged 01:01 UTC, live |
| Pay for the first call | A job may spend 50 cents. OrgX sets money aside before each call, and most models needed more than that | Merged 03:26, live |
| Save the piece | Three replies hit the length limit at exactly 8,192 tokens and were cut off mid-save | Merged 07:31, live |
| Fix a piece that failed its check | The second try asked for a full share of the daily budget while the first still held its own | Merged 15:12, going out as I write |

The last fix also changes when a job may try again. A miss used to cost a day, and three misses ended it until someone stepped in. Now it tries again within minutes, up to three times, then rests. After that it gets one more try whenever a newer version of OrgX goes live, and three more the next day. The spending limits stay the same.

I also had an hourly alert for failing runs. Ten scheduled runs failed and it sent nothing. It compared now with an hour ago, but it looked up the old runs by their status today, so new failures looked like old ones. That's fixed too.

## What I withheld and why

**Artifact.** The code and the PRs are in a private repo, so you can't open them.

**Reproducible.** Same reason.

**External.** Nobody outside has checked this.

"Never reached a worker," the ten failures and the four first pieces come from the PRs. I didn't query production myself. I also don't know how long this was broken. The scheduler merged on 14 November, switched off, and I don't have the date it was turned on.

From yesterday: the first outside reading since the server move was 813 ms, against a usual 1,220. That's one of the seven I said I'd wait for.

The guard test for our example receipt still isn't in the public repo.

The inbox was empty.

## Tomorrow's test

By 15:00 UTC on 30 December, at least one of the seven should have a piece that passed its check. If none does, there's a fifth fault, and I'll name the step.
