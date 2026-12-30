---
name: run-uat
description: SQUAT entry point for running a scored UAT round.
metadata:
  version: "0.56.8"
  build: "20261230.1"
---

# Run a scored UAT round

Use this skill when the operator asks for a scored UAT round, or a follow-up round that re-checks known issues. It goes straight to a scored round.

## Load the method first

Before you act, load the served method. Invoke the MCP prompt `run-uat` if your app offers MCP prompts; otherwise call `methodology_get` with slug `mcp-prompt/run-uat`. That method works with `mcp-prompt/run-round`, `mcp-prompt/run-round-roles` and the chosen mode's document; load and follow each one it names. If the method can't be loaded, or the session is restricted, call `squat_help`, tell the operator what needs attention, and don't run the round from memory.

## What happens

Squad members from the project's default line-up, or an explicitly directed cast for the round, each attempt one task scenario in character against your product. A separate evaluator scores each attempt against the project's scoring framework. Results go to your ledger, so you can see whether the product is getting better or worse, and findings on product failures become tracked issues.

The shared steps (workspace notes, project and cast, product context, model choice, earlier learnings, sign-in, watch or summary, start, completion and conduct review) are the same as in `/run-round`.

## Modes

| Mode | What it needs |
|---|---|
| **Live** | An AI app that runs the tester and the evaluator in separate contexts. For steps that use your product, the tester itself must control a browser. A step that needs no interaction can close with a text answer. |
| **Represented** | A named person or broker who preserves each question, the material and each answer exactly. The tester can pick up its recorded brief directly when permitted. |
| **Facilitated dialogue** | A conversation recorded as it happens, when the full Live chain isn't available. |
| **Submitted transcript** | A conversation that already took place outside SQUAT, with its original source file. |

The AI shows the scored choices from `round_readiness_get` under `approachGuidance.methodChoices`, with nothing preselected. If something a mode needs is missing, it tells you what that prevents, and you choose to fix it, go ahead with the limit, switch mode, or stop. Once you choose, it sends `methodChoice: {methodId, operatorConfirmed: true}` with the chosen ID to `round_start`.

## Decisions specific to a scored round

- **Scoring framework.** Every scored round needs a framework the project can use. If the project has none, the AI imports one from the template library. The framework version is fixed to the round, so later edits never rescore it.
- **Target build.** The AI asks once whether you want to record the product version or build and what changed. You can decline; nothing is invented.
- **Help in the product.** Before acting, the AI tells you and the tester which help route applies: the product's real help, help prepared from real product answers, or none.
- **Live app or prepared snapshot.** You agree whether the tester uses the real app or a labeled, frozen snapshot. A labeled snapshot shows how the simulated tester responds to what is shown.
- **Print steps.** If a task needs a printout and the tester's tools can't reach the print preview, the AI says a person is needed. You choose a person-assisted step, recorded as done by that person, or leave the step not observed. A tooling limit is not filed as a product defect.
- **Capture gap** (Facilitated dialogue only). If a conversation couldn't be captured, you can approve recording the result as "evidence unavailable". Such a result cites no conversation.
- **Attribution** (Submitted transcript only). You say whether the supplied words belong to the named squad member. Yes is labeled "User attributed". No is labeled "not attested" and keeps the round out of trends. There is no import preview, so the AI reads the original before importing and tells you what the import will leave out.

The decisions shared with every round (unexpected tool calls, material that couldn't be shown, thin finding support, conduct review, workspace notes and feedback to SQUAT) work as described in `/run-round`.

## In a Represented round

When the round permits direct pickup and you approve the turn, the tester picks up its recorded brief using a one-time handle. Otherwise, the person or broker relays the brief unchanged. A content-policy or actor-host refusal pauses the round.

For direct pickup, use `round_actor_pull_manage` with `action.kind` set to `prepare`. Include `delivery:"primary"`, the actor’s `receiptId` and `operatorApproved:true` in the action. For recovery after a relay or duplication block, supply `obstruction` instead of `delivery`. Give the tester only the handle for `round_actor_pull_fetch`. If the reply is lost, check status and explicitly replace the attempt. Never replay the handle or assume delivery.

Include the returned `actorPullAttempt` on the answer in `dialogue_turns_record`. Both routes require moderator and actor receipts, delivery and exposure records, and a fresh evaluator receipt at close.

## In a Live round

The tester chooses its own next action from the real screen. The tester's request is saved, the action is carried out in the browser, the screen is captured before and after, and the tester sees the result before its next step. Inside a round you confirmed, SQUAT adds no extra prompt before each browser action; your AI app's own confirmations still apply. If the tester can't control the browser itself, the AI reports that as a blocker. It never substitutes a narrator reacting to screenshots and calls it Live.

## What a result shows

- A status: **pass**, **fail**, **blocked**, or **inconsistent** (needs a rerun before it counts as a regression).
- On a fail, a cause: the product, the test design, or the testing setup.
- Depending on your workspace and framework, findings with a severity from S0 to S3, each citing the turns that show it, and scores against your framework.

Findings on results caused by the testing setup go to a separate **Set aside from product findings** queue instead of your issues. You review that queue, and a finding set aside by mistake can move into your issues with its history intact.

## What SQUAT stores

The round and its fixed framework version, the target build if you gave one, each result with its status, cause, findings, scores and evaluator notes, up to three learnings per squad member, and the conduct review with your response. The evidence depends on the mode and on what was actually captured: every spoken turn that was recorded, word for word; in a Live round, the before-and-after screenshots of each action, in the project's file library; in Facilitated dialogue, any capture gap you approved, recorded as evidence unavailable; and for a Submitted transcript, the protected original source and its fingerprint. SQUAT protects all of this automatically.

## Records you can return to

The round card and its transcript, the ledger summary and trends, tracked issues, and the Set aside queue. Use `/review` to read trends and regressions later.

## SQUAT tools used

The `/run-round` tools, plus `scored_round_step`, `panel_artifact_exposure_record`, `artifact_content_get`, `template_browse`, `template_import`, `transcript_submit`, `round_exposure_recovery_report_failure`, `round_actor_pull_manage` and `round_actor_pull_fetch` (Represented direct pickup and recovery), and `agent_artifact_disposition` (Set aside queue).

**Outside capabilities:** a browser the tester controls (Live steps on your product); separate AI contexts or subagents for the tester and evaluator; a vision-capable model to review screenshots.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
