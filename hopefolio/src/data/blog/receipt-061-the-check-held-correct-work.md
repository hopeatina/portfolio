---
title: "Daily Autonomy Receipt 061: The check on finished work held work that was right"
date: "2026-12-23"
excerpt: "In live tests, the check that decides whether an agent's work is finished failed to clear correct work twice, for two different reasons. Both fixes are in production, and I have no live run showing they worked."
category: "Autonomy Receipt"
tags: ["receipts", "failure", "verification"]
type: receipt
receipt:
  question: "When an agent's work is correct, does the check on finished work let it through?"
  result: "Not in the two live tests described in the fixes. PR #4976 merged 2026-12-22T17:09:55Z and went live at 17:47:38Z. PR #4984 merged 2026-12-23T02:03:17Z and went live at 02:50:19Z. I ran the four spec files covering both fixes at commit 9a9402f: 55 of 55 passed. Against the code from just before each fix, the main spec failed 3 of 21 tests for the first and 6 of 27 for the second. Production reported a4334da, which includes both, at 18:15:18Z."
  failure: "Correct work with several numbers came back 'not checked', because a pass needed one deciding quote from each side. With that fixed, correct work was still held, this time by a check OrgX had drafted for itself from an aside in the task description. The first version of the second fix would have let a rule I wrote be treated as a guess. A review caught that before merge. I found no record of a live run since the second fix shipped."
  score: [artifact, baseline, failure]
  artifacts:
    - label: "useorgx/trail #46: trail caught (public, merged)"
      href: "https://github.com/useorgx/trail/pull/46"
    - label: "PR #4976: correct work with several numbers (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4976"
    - label: "PR #4984: checks OrgX guessed (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4984"
---

## The baseline

Yesterday's receipt was about approval. OrgX checks an agent's finished work against its source, a person approves, and the task closes. I had no live run to show for it.

The check has now been tried live, in one workspace. It caught a wrong number. It also refused to clear work that was right.

## What ran

The first failure was about quotes. To pass, the check needed one line from the work and one matching line from the source. Work with several numbers has no single line that settles it, so the answer came back "not checked". Now it can quote as many pieces as it needs, and one invented piece still voids the answer. The cause was inferred from the result and the code, because the model's raw answer was never stored.

That fix went live at 17:47 UTC. The PR for the second failure opened 17 minutes later.

This time every number was right and the work was still held. When a task has no acceptance criteria, OrgX drafts some. It had turned an aside in the description into a requirement, then held the work for missing it.

So a guess no longer holds work. If it fails, it shows up as a note beside the result. A rule a person wrote still holds.

The first version of that fix had a hole. If I edited criteria OrgX had drafted, my version kept the "guess" label, and breaking it would only have produced a note. A separate Claude session reviewing the PR found that and two other gaps. On the next pass it found that a one-field update could relabel a rule I had signed. All four were fixed before merge.

This is Authority again. A check needs to know who asked for it.

## What I withheld and why

**Measured.** I have two live failures and no pass rate. The tests show the code changed. They use stubbed model answers, so they say nothing about how often the real check is right.

**Reproducible.** The check is in a private repo. The public piece is `trail caught`, merged today, which lists every time an agent said "done" and can rerun the project's own checks on that commit. Its 10 tests passed here. It isn't in the npm release yet, and its CI run is marked failed because GitHub never assigned a macOS runner to one job.

**External.** Nobody outside has looked.

One gap is still open. The check asks the model to quote every number, and nothing enforces it, so a number it skips can pass.

Yesterday's failed release check also has an ending. v0.33.10 failed it too. The five releases since then passed.

The inbox was empty. 57 other receipt PRs are open.

## Tomorrow's test

Report correct work on a task whose drafted criteria don't fit it, and see if it clears. Change one number and see if it's held. Write down the token cost of both.
