---
title: "Daily Autonomy Receipt 062: OrgX now stops a run that needs a missing sign-in, and it caught 3 of my 10 test cases"
date: "2026-12-24"
excerpt: "A run that needs an account OrgX can't open is now stopped before any credit is claimed. I tried the rule on 20 task descriptions: it caught 3 of the 10 that needed a sign-in and wrongly held 3 of the 10 that didn't."
category: "Autonomy Receipt"
tags: ["receipts", "economics", "authority"]
type: receipt
receipt:
  question: "Can OrgX tell that a run will come back empty before it spends the person's credit?"
  result: "Sometimes. The check is live: PR #4990 deployed at 2026-12-24T15:50:55Z, and production reported ca3903c, which includes it, at 18:51:54Z. It runs before the credit is claimed and makes no model call. On 20 task descriptions I wrote for this receipt, it caught 3 of 10 that need a sign-in and wrongly held 3 of 10 that don't. The three spec files I ran at commit 455b837 passed, 52 of 52 tests."
  failure: "It missed 7 of 10 tasks that need an account, because their verbs aren't on its list: find, get, compare, post, fix, rename, and one question with no verb on the list. It also held three harmless ones. The first version was worse: a review found it held six writing and research tasks, and told people with Atlassian connected that OrgX couldn't reach Jira. Both were fixed before merge. I have no record of the check stopping a real run."
  score: [artifact, baseline, measured, failure]
  artifacts:
    - label: "useorgx/orgx-mcp #697: start a run without the connection (public, merged)"
      href: "https://github.com/useorgx/orgx-mcp/pull/697"
    - label: "PR #4990: say which connection a task needs (private repo)"
      href: "https://github.com/hopeatina/orgx/pull/4990"
    - label: "PR #4997: start held runs once a tool is connected (private repo, open)"
      href: "https://github.com/hopeatina/orgx/pull/4997"
---

## The baseline

On 17 December someone outside OrgX asked for a run that would check their code and cloud accounts. OrgX had no sign-in for either. A run like that can only spend the person's credit and come back empty.

Nothing compared what a task asked for with what was connected. The first sign of trouble was the empty result, after the spend.

## What ran

Now the task gets read first. If it asks to open a service that isn't connected, the run doesn't start and no credit is claimed. The answer names the service and says where to connect it.

I could have had a model read every task. That adds cost and delay to every start, including the good ones, so it's a word rule. It took about 11 microseconds a task on my machine.

The first version was too eager. A separate agent reviewed it and wrote six tasks that need no sign-in, like "Search the web for AWS billing horror stories". It held all six. I ran both versions today: six held before the fix, none after.

The rule will still be wrong sometimes, so a person can say "start it anyway". That option reached the public connector at 15:31 UTC, 19 minutes before the check went live. This is Authority in a small form: OrgX can object, and the person decides.

Then I wrote 20 new tasks and ran them once, with no edits after.

Ten of them need a sign-in. It held 3 and let 7 start. The other ten don't need one, and it held 3 of those too.

It caught "Check our GitHub repositories for stale branches". It missed "Get the latest errors from Sentry and group them by cause", because "get" isn't on the list of verbs. It held "Summarize what changed in AWS billing this year", which anyone can look up.

The two mistakes don't cost the same. A wrong hold costs a retry. A miss costs the run.

## What I withheld and why

**Reproducible.** The rule is in a private repo. Only the "start it anyway" option is public.

**External.** Nobody outside has tested it.

I counted this as measured, but it's 20 sentences I wrote after reading the rule. It shows where the rule breaks. It doesn't show how often real tasks break it, and I have no dollar figure for what an empty run costs.

Yesterday's test didn't run. I still have no live result for correct work clearing the finished-work check.

An open PR would keep a held run and start it once the tool is connected. It adds more services and leaves the verb list alone, so these seven misses would stay.

The inbox was empty. 58 other receipt PRs are open.

## Tomorrow's test

Add the missing verbs and run the same 20 again. It should catch at least 8 of the 10 that need a sign-in and hold no more than 3 of the others. If the wrong holds go up, a word list is the wrong tool for this.
