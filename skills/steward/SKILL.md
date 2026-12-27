---
name: steward
description: SQUAT entry point for an intent-based steward review of a live product.
metadata:
  version: "0.56.4"
  build: "20261227.1"
---

# Steward sweep

Use this skill when the operator asks for a steward sweep, an intent review, or an expert review of the live product.

## Load the method first

Before you act, load the served method. Invoke the MCP prompt `steward` if your app offers MCP prompts; otherwise call `methodology_get` with slug `mcp-prompt/steward`. Follow it and every document it names. If the method can't be loaded, or the session is restricted, call `squat_help`, tell the operator what needs attention, and don't run the sweep from memory.

## What a sweep is

A squad member asks, "Can I figure this out?" The steward asks, "Is this what we meant?" It reviews the product as your proxy, judges each surface against your recorded intent, and recommends a fix for every finding. The steward is not a persona: it has no backstory and doesn't play a character. It looks only at the product as a user sees it and at your recorded intent, never at source code or internals.

## Before the first sweep

- **Workspace notes and intent.** The steward reads your workspace notes and your project's recorded intent (one short, testable ruling each, such as "no vendor names anywhere a user can see"). It also reads the project's product context if there is one.
- **Thin or empty intent.** The steward asks you a few questions, one ruling at a time. It reads each ruling back to you and saves it when you confirm. Three good rulings are enough to start. To change a ruling, it saves a new one that replaces the old; both stay on record.
- **Setup on first use.** If they don't exist yet, the steward creates its own reviewer and, in the project, a scenario named "Steward sweep", without asking. Afterwards it tells you by name what it created and that both are reserved for steward sweeps. If more than one "Steward sweep" scenario exists, it asks which to use.
- **Line-up.** If the project has a default line-up, load it and check whether it includes Steward. If it does, follow the served method. If Steward is missing, check the signed-in operator's effective role for this workspace with `workspace_bootstrap_get` (`sessionUser.effectiveRole`). Owners and admins have `manageSquads`; runners can run sweeps.
  - With `manageSquads`, ask: “Use Steward for this sweep only, or add Steward to the default line-up for this and future sweeps?”
  - If the operator can run a sweep but cannot edit line-ups, ask: “Use Steward for this sweep only?” Explain the edit permission if they ask to change the default. If permission to run is absent or cannot be verified, stop and explain what needs attention.
  - Before asking for confirmation of a one-time sweep, say: “Your default line-up stays as it is. Only returning members can be compared with earlier rounds. For a new member, their history starts with this sweep.” After confirmation, use the project and the one-time Steward cast with the served method's alternate-cast confirmation when starting the round.
  - If the operator confirms adding Steward to the default, use `squad_save` on that exact line-up as a new version, keeping its current name and members and adding Steward. Verify the saved line-up before proceeding with the sweep. If the save fails, tell the operator and wait for their direction.
  - If the operator declines or has not confirmed a choice, leave the line-up alone and wait before starting a sweep.
- **Scoring framework.** A sweep is recorded as a round, so the steward picks a framework the project can use.
- **How the sweep runs.** Before `round_start`, get the scored choices from
  `round_readiness_get` under `approachGuidance.methodChoices` and ask the
  operator to choose, with nothing preselected. Start only after that choice.
  Send `methodChoice: {methodId, operatorConfirmed: true}` with the chosen ID
  alongside the normal Steward round arguments.

## During the sweep

- The steward opens your product in the connected browser tool and reviews each surface in scope, taking screenshots as evidence and measuring color contrast where it's in question.
- When the browser tool can run scripts, it runs the open-source axe-core accessibility checker on each page in scope, loaded from a copy hosted by SQUAT. If the page blocks the script, the steward says so and checks readability by eye. Many hits on one pattern become one finding with a count.
- With no browser tool connected, the steward works from what you describe or share, and says the sweep is narrative, not directly observed.
- It may suggest a Lighthouse audit when performance looks like a concern. It doesn't run one by default.

## What you get

1. **Findings.** Each finding has a severity based on observed impact and a concrete recommended fix. Findings are recorded through the normal round, so they become tracked issues like any other round's findings.
2. **A report card.** A compact summary of the sweep, saved with the round, that you can compare sweep over sweep.
3. **Questions for you.** Where intent is unclear or a judgment call is yours, the steward asks you directly about that surface. Your answer, once you confirm the wording, becomes a new recorded ruling for the next sweep.

## Where you decide

- Confirming each new or changed intent ruling before it's saved.
- Which "Steward sweep" scenario to use, if there are several.
- Answering the steward's open questions about intent.
- Approving a capture gap, if part of the sweep couldn't be recorded.
- Feedback to SQUAT: the steward may ask, "May I provide that feedback?" and sends only on yes, with nothing from your project in it.

## What SQUAT stores

Your intent rulings and their history, the steward reviewer and the "Steward sweep" scenario, and the sweep round with its findings and report card. SQUAT protects all of this automatically.

## Records you can return to

The intent list, the round and its report card (the steward card), and tracked issues.

## SQUAT tools used

`intents_list`, `intent_get`, `intent_save`, `workspace_notes_list`, `context_get`, `workspace_bootstrap_get`, `projects_list`, `project_get`, `squad_get`, `squad_save`, `persona_save`, `persona_get`, `scenario_list`, `scenario_save`, `round_readiness_get`, `round_start`, `dialogue_coordinator_acquire`, `dialogue_turns_record`, `result_submit`, `round_complete`, `show_card`, `feedback_submit`, `methodology_get`, `squat_help`.

**Outside capabilities:** a connected browser tool (directly observed sweep); a browser tool that can run scripts (axe-core checks); a strong model for the review.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
