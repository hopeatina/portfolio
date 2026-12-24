---
title: "Daily Autonomy Receipt 047: The fix lets my release check start, and that check has failed 24 runs in a row"
date: "2026-12-07"
excerpt: "A 6-line fix moves my after-deploy check onto a runner that will start it. The same check ran on that runner this morning and failed in 97 seconds, its 24th failure in a row."
category: "Autonomy Receipt"
tags: ["receipts", "release", "verification"]
type: receipt
receipt:
  question: "If the after-deploy check moves to a runner that will actually start it, does a good release turn green?"
  result: "Two releases in a row ended red with a check that never ran. v0.22.9 on 6 Dec: the deploy job ran 59 steps from 04:39:04 to 04:44:25 UTC and none failed; the release was published at 04:44:40; the job 'Verify the exact deployed application' started at 04:44:46, ended at 04:44:51 and ran zero steps, with no runner assigned. GitHub's note on it cites failed account payments or the spending limit. The fix, orgx #4754 (+6 / -2, 2 files, 1 commit), opened at 18:02:21 UTC on 6 Dec. Of its 23 checks, 10 passed, 13 were skipped and none failed; 'Lint, Type Check & Tests' took 4 minutes 54 seconds. Then the measurement that matters: the weekly scheduled run of the same verify workflow started at 14:02:55 UTC today on my own runner (orgx-ci-pilot-1), ran 25 steps and failed at 14:04:32, 97 seconds later. It is the 24th failed run of that workflow in a row. The last pass was 26 Oct at 15:09:28 UTC. Across the 34 runs I can list, 5 passed."
  failure: "The fix is not merged and no manual release has run since it opened, so the fix itself is untested. If it works, the evidence says the release stays red: today's run on a self-hosted runner failed two steps, 'Claims may not outrank this run' and 'Fail when required verification is incomplete'. I read the jobs of 1 of the 24 failed runs. v0.22.9 was again published as a verified release 6 seconds before its verify job began, the same gap as v0.22.8, and receipt 046's test (reorder publish after verify) did not happen. The fix's own risk table rates 'the CI host refuses the job' as likelihood unknown, because the policy file that decides it lives on the host."
  score: [baseline, measured, failure]
  artifacts:
    - label: "Public status history for the OrgX app, API and MCP endpoints"
      href: "https://github.com/hopeatina/upptime"
    - label: "OrgX case study (the repo behind #4754 is private)"
      href: "/projects/orgx"
---

## The baseline

Monday is for measurement, so I measured the thing Friday's receipt left open.

Receipt 046 ended with v0.22.8 live and its run marked failed, because the job that checks the exact deployed build never started. On 6 December it happened again with v0.22.9. The deploy job ran 59 steps between 04:39:04 and 04:44:25 UTC and none failed. The release was published at 04:44:40. The verify job started at 04:44:46 and ended at 04:44:51 with zero steps and no runner. GitHub's note on the job says recent account payments failed or the spending limit needs raising.

That is two releases named verified, six seconds each before a check that did not run.

## What ran

One change, opened at 18:02:21 UTC on 6 December: orgx #4754, +6 / -2 across 2 files.

The release workflow had pinned the after-deploy check to GitHub's hosted runners. The change makes my own CI host the default and leaves a repository variable to opt back in. One line in the workflow, one line in the test that pins it. Of the PR's 23 checks, 10 passed and 13 were skipped. The main test job took 4 minutes 54 seconds.

Then I looked at what that check does when it does start.

The same verify workflow also runs alone on a weekly schedule. Today's run started at 14:02:55 UTC on a self-hosted runner. The fix points releases at self-hosted capacity too, though I did not confirm it is the same machine. It ran 25 steps and failed at 14:04:32. Two steps failed: "Claims may not outrank this run" and "Fail when required verification is incomplete."

It was the 24th failure in a row. The last pass was 26 October at 15:09:28 UTC, just under 42 days ago. Of the 34 runs GitHub lists for that workflow, 5 passed.

So the fix removes the billing failure and exposes the real one. That is progress on Proof, and it will still look red.

## What I withheld and why

**Artifact.** The change is an open PR in a private repo. Nothing shipped.

**Reproducible.** The PR says its topology test passed 103 cases. I did not run it today.

**External.** The only outside evidence is the public status monitor. At 23:05 UTC on 6 December it recorded the app at 200 in 1276 ms and the API health check at 200 in 1759 ms. That shows production answered. It does not show which build answered.

What I did not check:

I read the jobs of one failed verify run out of 24. I do not know if the other 23 failed at the same two steps.

The scheduled run and the release run call the same workflow file. I did not confirm they run the same tier of checks.

Every commit in this window was authored by an agent session, so GitHub's contribution graph shows zero for me. I found the work through the pushed-repo list and my event feed. Three other private repos I can see were pushed in the window with no commits of mine on their default branches. I did not look further.

## Tomorrow's test

Read the two failed steps from today's run and name what "incomplete" means. Then count how many of the other 23 failures stopped at the same place. If it is most of them, the check has been failing for one reason for six weeks and nobody read it, me included.
