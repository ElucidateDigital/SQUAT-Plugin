---
name: squad
description: "SQUAT entry point for managing the squad: members, roster, named line-ups, a project's default line-up, and persona learnings."
metadata:
  version: "0.56.5"
  build: "20261227.2"
---

# Manage the squad

Use this skill when you want to see a squad member, keep the roster current, build or retire a line-up, set which line-up a project uses, or look at what members have learned from rounds.

## Load the method first

Before you do anything else, load the current SQUAT method for this workflow: invoke the `squad` MCP prompt if your app lists it, or call `methodology_get` with slug `mcp-prompt/squad`. Follow what it returns. If neither loads, call `squat_help`, follow any notice it gives, and do not run this workflow from memory.

If SQUAT replies that this workflow is not available in this session, call `squat_help` and tell the operator what needs attention first, such as accepting the terms or a workspace that is closed or on hold.

Call the SQUAT tools yourself. Recruiting a new member is the `recruit` skill; running a round is `run-round`; project setup is `start`.

## What this workflow does

- Reads the workspace notes once at the start and follows them, then reads the member, line-up or project in question before proposing a change.
- **Shows a member** with their card and a written portrait in the conversation: their goals and motivations, how they behave under friction, what they don't know, how they communicate, and a short note on the sources or other basis for the portrait. Notes about what might make them leave or delight them are optional; include each only when relevant and supported by the source. Profile details stay in the conversation, not on the card.
- **Lists the roster**, active members only or the full history.
- **Retires a member.** Retiring keeps the member's profile, versions, sources and history, frees a persona slot, and keeps them out of new rounds. Nothing is deleted.
- **Brings a member back**, which needs an open persona slot. At your limit, SQUAT can retire one member and bring back another in one step.
- **Saves named line-ups**, such as "Mobile squad" or "Checkout crew." Each save is a new version; the earlier one is kept. A line-up that is an active project's default cannot be retired until the project uses another.
- **Sets a project's default line-up**, the starting cast for scored rounds and panels. The operator may explicitly direct a different cast for one round without changing the default. An owner or admin can save a new line-up version to change the default for future rounds.
- **Archives or restores a project.**
- **Shows learnings.** In scored rounds and panels, the evaluator can save learnings about a member. They are shown with the member, newest first, with the round each came from. Before each later round you choose which earlier rounds' learnings each member brings, or none. If a learning contradicts the member's profile, the profile stands, and the conflict becomes a question for the member's next interview.
- **Offers to rebuild a member** when SQUAT updates how testers are built. Rounds already run keep the version they used.

## Where you decide

- **Retiring a member.** The AI names the member and asks you to confirm before each retirement.
- **Rebuilding a member.** The AI offers it; you decide whether to go ahead.
- **Which learnings come into a round.** You choose before each round; the AI never chooses for you.

Only owners and admins can change the roster, line-ups or projects. If you have another role, the AI tells you that an owner or admin makes the change.

## What SQUAT stores

- Each member's status (active or retired) and every version of their profile.
- Every version of each line-up, and which line-up is each project's default.
- Learnings, each tied to the round it came from.

You can return to any member's card, line-up or project afterwards, and earlier line-up versions are kept.

## Content protection

SQUAT protects sensitive workspace content on the server. The AI never asks you for key material and never handles encryption keys in the chat. Questions about protection or removing someone's access go to the `maintain` skill.

## Afterwards

After a line-up is saved, if something in SQUAT was unclear, the AI may show you a short suggestion for the SQUAT team and ask "May I provide that feedback?" It sends only on your yes, and the text never includes anything from your project.

## SQUAT tools used

`workspace_notes_list`, `show_card`, `squad_members_list`, `persona_set_retired`, `persona_swap`, `squad_save`, `squads_list`, `squad_get`, `squad_retire`, `project_save`, `project_set_retired`, `persona_get`, `feedback_submit`, `methodology_get`, `squat_help`.

This method is SQUAT's licensed content. Your personas, line-ups, scenarios, results and learnings are yours and are shown on request.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
