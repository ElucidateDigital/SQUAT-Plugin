---
name: journey
description: SQUAT wayfinding — see where you are in workspace setup, preparing a research round, or a panel round, and the next step.
metadata:
  version: "0.56.8"
  build: "20261230.1"
---

# SQUAT journey

Use this skill when you ask where you are, what comes next, or for a map of a
round in progress.

**Before you act, load the served method.** Invoke the MCP prompt `journey`
if your app offers MCP prompts; otherwise call `methodology_get` with the slug
`mcp-prompt/journey`. If neither is available, call `squat_help`. Follow the
served method; this page only says what the workflow does.

## What it does

The AI shows a map: the steps already done, where you are, and the one step
it suggests next, with two to four moves to choose from, the suggested step
first. SQUAT builds the map from your live records each time you ask; it is
never a saved tutorial position. Your app draws the map as a card, or shows it
as text.

Maps it can show:

- **Workspace setup** (the default): from a connected workspace through your
  project, squad members, line-up, scenarios, a first round and reviewed
  results.
- **Round preparation**: when you say you want to run a round that doesn't
  exist yet. It shows what a round needs before it can start: a project, a
  cast, what to test, and a scoring framework for a scored round. It can also
  say whether your AI app supports a Live round.
- **A round**: for a named round, or the one in progress. It covers both
  panels and scored rounds. For a Submitted transcript round, the interview
  step is submitting the transcript.
- **After a round**: completing it, writing it up, working through its
  findings and an optional Research Report.
- **One persona's recruitment**: from a new record through sources,
  communication range and approval to an active squad member.
- **Findings on the map**: which scenario and which squad member produced
  each finding in a round.

If several rounds are open and you haven't named one, the AI asks which, by
round name.

## Where you decide

The map only shows position. It reads and never changes anything. When you
pick the next step, the AI hands you to the workflow that does that work
(setup, recruiting, running a round, review, a steward sweep, maintenance, a
playbook, or the concierge). If the map lists a missing project setup item,
the AI offers to draft it for your approval in that workflow; nothing is saved
from the map.

## Before it starts

The AI reads your workspace notes and follows them. If SQUAT says this
workflow isn't available in this session, for example because the terms
aren't accepted yet or the workspace is closed or on hold, the AI checks with
SQUAT and tells you what needs attention first.

## SQUAT tools used

`journey_get`, `show_card` (journey and journey-findings cards),
`workspace_notes_list`.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
