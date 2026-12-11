---
title: "Daily Autonomy Receipt 049: I deleted 1,221 lines of agent instructions and have no number for what it did to the agents"
date: "2026-12-09"
excerpt: "One pull request removed 1,221 lines of rituals from my agents' prompts and merged in 54 minutes 42 seconds. It also carried the fix that ended 14 main CI runs without a pass. I measured the diff and the CI run, and nothing about the agents."
category: "Autonomy Receipt"
tags: ["receipts", "agents", "ci"]
type: receipt
receipt:
  question: "If I remove the self-checks, fixed phases and shouted rules from my agents' prompts, do their runs get cheaper or better?"
  result: "No answer yet. What I can count: orgx #4775 (+681 / -1,221, 29 files, 3 commits) opened at 13:26:32 UTC and merged at 14:21:14. One prompt file went +78 / -730 and another +46 / -238. The public half, useorgx/skills #44 (+71 / -63, 7 files, six role skills), opened at 13:50:03 and merged at 13:55:06. The main CI run that #4775 started at 14:21:17 passed at 14:30:01, 8 minutes 44 seconds later. It is the first pass on main since 05:25:49 on 8 Dec, after 4 failed and 10 cancelled runs."
  failure: "The change shipped with no before number. The PR lists cost per run and check pass rate as out of scope, so I cannot say whether removing 1,221 lines helped or hurt. The first pass missed every prompt outside the main run path; a third commit at 14:00:45 covered the planner, research prompts, tool descriptions and role skills. Both Playwright smoke shards on the PR were cancelled, and it merged without them. Main went green only because the second commit, at 13:30:42, ported the test fix from #4768, which is still open. The CI repair #4769 is still open, still failing its main test check, and now conflicts with main. Three scheduled runs on main failed today (E2E Smoke, Section Stewards, E2E Site Audit) and I read none of them. The second half of receipt 048's test, two merges under a minute apart, was not run: one commit reached main in the window."
  score: [artifact, measured, failure]
  artifacts:
    - label: "useorgx/skills #44: role skills drop the fixed rituals (public, merged)"
      href: "https://github.com/useorgx/skills/pull/44"
    - label: "OrgX case study (the repo behind #4775, #4768 and #4769 is private)"
      href: "/projects/orgx"
---

## What broke

Wednesday leads with the failure, and today's is a missing number.

I took 1,221 lines out of the instructions my agents run under and put 681 back. I have no measurement of what that did to a single agent run. The pull request says so itself: comparing cost per run and check pass rate before and after is listed as the next step.

## The baseline

Two baselines, and only one of them exists.

The CI one is on record. Receipt 048 ended with main at 14 runs and no pass. I recounted today: 4 failed, 10 cancelled, and no main CI run started between 05:30:33 UTC on 8 December and 14:21:17 on 9 December. That is 32 hours 50 minutes with nothing reporting.

The agent one I never took. Before today my specialist prompts told every run to follow seven phases, score its own work, and re-evaluate each artifact until satisfied. I do not have the cost or pass rate of those runs written down anywhere I can cite.

## What ran

orgx #4775 opened at 13:26:32 and merged at 14:21:14. Three commits, 29 files.

The first commit removed the rituals. One prompt file went +78 / -730. The agents now get the goal, the reason behind each rule that stayed, and a new block showing their real limits: time since start, spend against the cap, turns used. OrgX already checks the saved artifact, so the agent's self-score was a second opinion from the author.

The second commit landed 4 minutes 56 seconds later and has nothing to do with prompts. It ported the release-gate test fix from #4768 so the PR's own checks could pass.

The third came after I asked whether the sweep covered the whole codebase. It had not. That commit reached the planner, the research prompts, the tool descriptions and six role skills. The skills live in a public repo, so that part is checkable: useorgx/skills #44, +71 / -63, merged 5 minutes 3 seconds after it opened.

Then main ran CI for 8 minutes 44 seconds and passed.

Proof moved today. The agent used to vouch for its own work. Now the saved artifact has to.

## What I withheld and why

**Baseline.** There is no before number for agent cost or pass rate.

**Reproducible.** I reran nothing. The PR reports 639 passing tests across 47 specs and 50 of 52 invariant checks. Those are its numbers.

**External.** Nobody outside has checked this.

What I did not check:

Whether the prompts still produce good work. The new specs guard against the removed wording coming back. They do not grade output.

Why the three scheduled runs failed. The Full Test Suite passed at 07:13:34. The other three did not, and I did not open them.

Nine repos were pushed in this window. Four are client work and none of it is here.

## Tomorrow's test

Pick one canary task. Run it on today's prompts and record cost and whether the check passes. Then find the last run of the same task from before 14:21 UTC today and put the two side by side. If no earlier run exists, say so and stop calling this an improvement.
