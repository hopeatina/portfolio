---
title: "Daily Autonomy Receipt 060: My approval can now finish an agent's work, and I have no record of it happening once"
date: "2026-12-22"
excerpt: "A person's approval now closes a task if every check on the work passed. The rule is in production, its switch is off by default, and the release that carried it failed its own verification on a renamed label."
category: "Autonomy Receipt"
tags: ["receipts", "authority", "architecture"]
type: receipt
receipt:
  question: "When an agent reports work done from a chat, what does it take for my approval to finish the task, and has that path run in production?"
  result: "The rule needs both a clear check on that exact version and an approval from a person. The server half is PR #4969 (+516 / -58, 21 files), merged 2026-12-22T09:58:45Z. The public connector half is useorgx/orgx-mcp #693 (+246 / -21), merged 10:07:02Z, with a green deploy run finished at 10:12:00Z. The production health endpoint reported c780bb6, a commit that includes #4969, at 13:46:34Z. I ran the two connector test files that cover this path at commit d422a4a: 44 of 44 passed."
  failure: "Release v0.33.9, the one that carried the rule, failed its post-deploy verification: 5 tests passed, 1 failed, 22 did not run. The failing test waited 60 seconds to click 'Review levels in detail', a label PR #4972 had removed in the same release. The failed release stayed live, and the fix, #4974, was still open when I checked. The approval path itself has no live run I can point to. Its switch defaults to off, and both PRs say it was not tested against the live app."
  score: [artifact, baseline, reproducible, failure]
  artifacts:
    - label: "useorgx/orgx-mcp #693: Approve on the initiative card (public, merged)"
      href: "https://github.com/useorgx/orgx-mcp/pull/693"
    - label: "useorgx/orgx-mcp #692: show what the check found (public, merged)"
      href: "https://github.com/useorgx/orgx-mcp/pull/692"
    - label: "PR #4969: the approval rule (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4969"
---

## The baseline

Tuesday is one decision path. Today's is the last step of delegated work: an agent says it is done, and I say yes.

Until this morning my yes did nothing. Work reported from a chat was held for an independent review, so a person's own approval was always refused. The task could not finish either, because completion needs captured content and a hash, and those reports carried neither.

## What ran

The new rule takes two keys. OrgX checks the work against its source, and every check has to pass. Then a person approves. Neither one settles the work alone.

Some things stay held whatever I press: a check that failed or never ran, a failed independent review, a task that asks for an independent review. An approval made by a policy does not count as a person. The agent cannot submit its own check result either; the server refuses it.

The rule lives in one file that the approval gate, the review contract and the task completion check all read. We considered dropping the independent review for everyone and rejected it, because the checks are what make the approval safe.

The connector is the smaller half. It asks the server whether this person may approve, and shows the button only if the server says yes and issues a single-use token. The token goes to the card and never to the model. If the read takes over three seconds, the button is left out and the report still stands.

This is Authority work. The useful question was which yes counts, and what has to be true first.

## What broke

The release carrying the rule failed its own verification. The test suite tried to open a section of the Quality page by its old name, and another PR in the same release had renamed it. The suite stops at the first failure, so 22 tests never ran and 27 of 29 listed features came back unverified. The previous release had verified all 27.

So the site is up, and most of that release is unproven.

## What I withheld and why

**Measured.** Nobody has approved anything through this path that I can show. The check is off by default in code. The PR says to control it from PostHog, and I found no flag by that name there. I cannot see the server's own setting.

**External.** Nobody outside has looked.

**Reproducible** is earned for the connector half only. The server half is private. I read its tests without running them, and the "before" picture above comes from its PR description.

Yesterday's question has an answer. All 27 commits my contribution graph missed are attributed to my account, so email is not the cause. All 27 are in a private repo, and the graph folds private work into one unnamed total. Today it itemized 8 commits, all public. The commits API found 54 across five repos.

The inbox was empty. 56 receipt PRs are open.

## Tomorrow's test

Turn the check on for one workspace. Report a task with a number that contradicts its source and confirm Approve is not offered. Correct it, approve it, and confirm the task closes. If the switch stays off, say so.
