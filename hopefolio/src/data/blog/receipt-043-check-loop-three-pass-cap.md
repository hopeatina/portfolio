---
title: "Daily Autonomy Receipt 043: My check loop stopped at three passes while the work was still improving"
date: "2026-11-30"
excerpt: "Run bf66053b went from 8 failing checks to 3 in two passes, then stopped because a counter said three. The new stop rule merged today, and the release carrying it failed its own verify step."
category: "Autonomy Receipt"
tags: ["receipts", "orgx", "evals"]
type: receipt
receipt:
  question: "When my check loop stops revising, has the work stopped improving, or has a counter run out?"
  result: "Baseline from the production run history cited in orgx PRs #4556 and #4560: run bf66053b (29 Nov) went from 8 failing checks that matter to 3 in two passes, then stopped at a fixed 3-pass cap set on 13 Nov. The same run was told three times to drop a contact address the request never gave, and wrote it back each time. Seven PRs merged to orgx main in the window (+1,847 / -36 by their own counts). #4556 (+178 / -11, 6 files) turns the cap into a ceiling of 6, stops after 2 revisions in a row without gain, and sends a check that still fails after two edits to the person. #4564 (+303 / -4, 5 files) holds an agent's 'done' until the checks pass; one landing-page task had been marked done four times by four runs, each pointing at a first draft that never passed. #4565 (+229 / -2, 6 files) shows a directly started run the checks it will be held to; of 8 runs that recorded a readiness in 14 days, all six sales-agent runs went out not_ready. #4547 from Receipt 042 merged on 29 Nov (+237 / -14, 13 files)."
  failure: "No run has gone through the new stop rule, so 8-to-3 is a before number with no after. The release carrying these changes (VPS production v0.19.4, run 46371995360) built and deployed, then its 'Verify the exact deployed application' job failed 4 seconds after it started; I could not retrieve that job's log. The scheduled production check at 14:02 UTC (run 46434633117) reported 14 claims, 2 proven, and failed with 'Feature observations are not qualified without exact deployment and runtime bindings.' Scheduled Full Test Suite and Deploy to Vercel (Production) runs on the same commit also failed. A second PR for the same cap (#4560) was opened 29 minutes after #4556 merged and closed unmerged 5 minutes later. Receipt 042's test is still open: I have not re-counted refused saves."
  score: [artifact, baseline, failure]
  artifacts:
    - label: "orgx PR #4556: stop on no gain, hand a twice-failed edit to the person (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4556"
    - label: "orgx PR #4564: an agent's done counts only once the checks pass (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4564"
    - label: "orgx PR #4565: a directly started run is shown its checks (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4565"
    - label: "Release run 46371995360: v0.19.4 deployed, verify job failed (private repo)"
      href: "https://github.com/hopeatina/orgx/actions/runs/46371995360"
    - label: "Production check 46434633117: 14 claims, 2 proven (private repo)"
      href: "https://github.com/hopeatina/orgx/actions/runs/46434633117"
---

## The baseline

On 29 November, OrgX run bf66053b saved a sales document and went into the check loop. Its first version failed 8 checks that matter. Two passes later it failed 3. Then the loop stopped, because `MAX_CHECK_PASSES` was 3.

I set that number on 13 November when I built the loop, and the code gives no reason for it. It was never a budget. It was the stop rule, and it stopped a run that was still getting better.

The same run showed the opposite problem too. It was told three times to drop a contact address the request never gave, and it wrote the address back in every time. More passes would not have fixed that. Only I could.

Two more facts from production sat next to this one. A landing-page task was marked done four times, by four runs, each pointing at a first draft that never passed its checks. And of the 8 runs that recorded a readiness in the last 14 days, all six sales-agent runs were sent out `not_ready`: the agent never saw what it would be judged by.

This is a Proof problem. A "done" that arrives before the checks pass proves nothing.

## What ran

Seven PRs merged to orgx main in the window, +1,847 / -36 by their own counts. Three carry the story:

- **[#4556](https://github.com/hopeatina/orgx/pull/4556)** (+178 / -11, 6 files). The loop runs while revisions improve, up to a ceiling of 6. It stops after 2 revisions in a row without gain. A check that still fails after two edits goes to the person.
- **[#4564](https://github.com/hopeatina/orgx/pull/4564)** (+303 / -4, 5 files). When an agent marks checked work done, the completion is held. It lands only if the checks pass, with the passing version as evidence.
- **[#4565](https://github.com/hopeatina/orgx/pull/4565)** (+229 / -2, 6 files). A directly started run gets its check plan pinned before it starts, and reads it in the brief.

The other four: the task aim an owner signs (#4553, +844), the refused-save feedback from Receipt 042 (#4547), a skip where an evaluation tool had failed 37 calls across 29 runs (#4563), and a price re-verification written to unblock main CI (#4555).

## What I withheld and why

**Measured.** 8-to-3 is a before number. No run has reached a fourth pass under the new rule. I also owe Receipt 042 its after number, and I have not re-counted refused saves.

**Reproducible.** The release went out as v0.19.4. Build and deploy passed, then "Verify the exact deployed application" failed 4 seconds in, and I could not pull its log. The scheduled production check at 14:02 UTC reported 14 claims, 2 proven. Test counts in the PRs come from their descriptions. I did not run them.

**External.** Private repo. Nobody outside has touched this path.

One more thing I would rather not print: #4560, a second fix for the same cap, was opened 29 minutes after #4556 had already merged. It was closed 5 minutes later.

## Tomorrow's test

Get the v0.19.4 verify job to pass, or find out why it dies in 4 seconds. Then watch the next run that is still improving at pass 3: its check history should show a fourth entry, and its task should stay open until the checks pass. If a task is marked done on a failing draft again, the hold does not work.
