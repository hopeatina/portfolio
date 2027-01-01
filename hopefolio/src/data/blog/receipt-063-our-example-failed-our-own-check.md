---
title: "Daily Autonomy Receipt 063: OrgX's example receipt fails OrgX's own check"
date: "2026-12-26"
excerpt: "OrgX gives agents a sample work receipt to copy, and OrgX's checker refuses it. The sample went into the code on 9 October. I put the mistake back into the open fix and 5,331 tests passed without noticing."
category: "Autonomy Receipt"
tags: ["receipts", "open-source", "proof"]
type: receipt
receipt:
  question: "If an agent copies OrgX's published example receipt exactly, does OrgX accept it?"
  result: "No. On 2026-12-26 the live example failed both the live OrgX checker and the public npm validator (0.3.1), with the same single error: a finished action with no completion time. The example in open PR #705 passes the npm validator."
  failure: "The example has been wrong in the repo since 2026-10-09. A test called 'shows schema-valid examples' passes with the mistake in place because it never runs the receipt check. The open fix corrects the example and adds no test for it: with the mistake put back, 5,331 tests passed and none caught it. The fix isn't merged, so the live example is still wrong."
  score: [artifact, baseline, measured, reproducible, failure]
  artifacts:
    - label: "useorgx/orgx-mcp #705: fix the example receipt (public, open)"
      href: "https://github.com/useorgx/orgx-mcp/pull/705"
    - label: "@useorgx/agent-work-receipt: the public validator"
      href: "https://www.npmjs.com/package/@useorgx/agent-work-receipt"
    - label: "The commit that added the example, 9 October"
      href: "https://github.com/useorgx/orgx-mcp/commit/570d0ee"
---

## The baseline

OrgX has a public endpoint that hands agents examples. No account needed. One of them is a work receipt, the record an agent hands over to say what it did and how it was checked.

An agent that has never made one will probably copy ours.

Ours gets refused. The example says an action is completed and never says when. The receipt rules require a time on anything finished.

## What ran

I fetched the live example this afternoon and ran it through the public validator. Then I sent the same receipt to the live OrgX checker. Both gave the same answer: "A terminal action must record completed_at."

You can run it too. This needs `jq` and Node:

```bash
curl -s https://mcp.useorgx.com/public \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"orgx_public_tool_examples","arguments":{"tool_name":"orgx_validate_work_receipt"}}}' \
  | jq '.result.structuredContent.examples.orgx_validate_work_receipt.arguments.receipt' > example.json

npx -p @useorgx/agent-work-receipt@0.3.1 awr-verify example.json
```

Once the fix ships, it should pass.

The example arrived on 9 October. The same commit added a test named "shows schema-valid examples for every current model operation". It checks that each example has the right fields in the right shape. The rule about finished actions depends on two fields together, so the test passes and the example is wrong.

PR #705 adds the missing time. It also puts the rule in the field's description, so an agent can read it before the first try.

Then I took the fix and put the mistake back. 5,331 tests passed. Nine browser test files couldn't run on my machine, and they fail the same way without the mistake. Nothing noticed the example was broken again.

This is the Proof part of OrgX, and we hadn't run it on ourselves.

## What I withheld and why

**External.** Nobody outside has reported this, and I can't say nobody hit it. The connector didn't record which rule a refused receipt broke. #705 starts recording that, without the receipt's contents.

I also don't know when the 9 October code reached production, so I'm only claiming how long it's been in the repo.

I didn't rerun the 20 tasks from the last receipt. That test is still owed.

The inbox was empty. 59 other receipt PRs are open.

## Tomorrow's test

Add one test that sends the example receipt through the real validator. Put the mistake back. If the test doesn't fail, it isn't testing anything.
