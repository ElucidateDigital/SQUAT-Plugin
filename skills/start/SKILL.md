---
name: start
description: SQUAT front door for workspace, project, squad, persona, scenario, and connection questions.
metadata:
  version: "0.56.6"
  build: "20261229.1"
---

# SQUAT front door

Use this skill when you are new to SQUAT or unsure what to do next, or when you
ask about your workspace, projects, squad, personas, scenarios, scoring
frameworks, templates, seats or connection.

## Load the method first

Before you do anything else, load the current SQUAT method for this workflow:
invoke the `start` MCP prompt if your app lists it, or call `methodology_get`
with the slug `mcp-prompt/start`. Follow what it returns. If neither loads,
call `squat_help`, follow any notice it gives, and do not run this workflow
from memory.

If SQUAT says this workflow isn't available in this session, the AI calls
`squat_help` and tells you what needs attention first, such as accepting the
terms, or a workspace that is closed or on hold.

The AI calls SQUAT's tools itself and leads with workspace, project, squad,
persona and scenario names. An ID appears only as a labeled extra when it
helps tell two records apart.

## What this workflow does

- **Reads where things stand.** It lists your projects, reads the working
  project's setup list, and reads your workspace notes once and follows them.
  It never starts a round just to check status.
- **Shows a card, then a short menu.** The card shows status, roster and
  setup; the AI adds a sentence or two and two to four next moves. In an app
  without cards you get the same content as text with a numbered list. Every
  menu includes **Ask the concierge**.
- **Leads with the fix.** If something required is missing (no project, no
  scenario, no squad), fixing it is the first and only main move.
- **Follows a simple build order**, and lets you jump to any step:
  1. Set up your product: create the project and record its target and core
     features. In an empty workspace you can also try a practice round with
     the free SQUAT tutorial pack.
  2. Add a scenario: describe one or import a starter.
  3. Recruit or assemble the squad from existing personas, new interviews, or
     both.
  4. Run a round. Before the first scored round, it offers a starter scoring
     framework if you have none.
- **Selects a project.** When you have more than one, it asks you to choose by
  name and keeps that choice for the task at hand. Another app can work in a
  different project at the same time.
- **Answers status questions from the live workspace**: where a project
  stands, whether a scenario has reached any testers, whether a round is open
  or complete, whether a proposed panel is ready. These are reads only.
- **Imports templates** (personas, scenarios, scoring frameworks) as new
  version-1 copies in your workspace. If your plan doesn't include a template,
  it tells you which plan does.
- **Offers a concept interview** as an optional move when your goal is first
  impressions, onboarding, trial intent, concept understanding or early
  usability.
- **Shows a squad member's card**, and points deeper roster work to the
  `squad` skill.
- **Explains connection and workspace questions.** It confirms the connection
  and who is signed in. On the SQUAT site you’re using,
  open **Account → Install** and choose your app. On ChatGPT desktop, install the full plugin. On ChatGPT
  web, connect your workspace and install the skills separately. In Claude,
  install the plugin and connect SQUAT on its Connectors tab. Sign in when
  prompted, then open a new session. The AI does not edit config files or handle sign-in
  tokens for you.
- **Switches workspaces.** It lists the workspaces your account owns or holds a
  seat in and can switch between them. The switch takes effect on your next
  connection, not in this session, so reconnect SQUAT in your app afterwards.

## Where you decide

- **Each setup item.** The AI drafts a missing item (target, product context,
  core features, default squad, scenario, scoring framework, model policy,
  workspace note, minimum cast) from your project's own material, shows it,
  and asks: save it as shown, change it, or leave it for later. Approving one
  item never approves the next. A skipped item stays on the list.
- **Workspace notes.** When the AI learns a specific fact about running this
  project, such as a login wall or a staging build that is slow to warm up, it
  shows you the proposed note and saves it only on your yes. With no such
  fact, it saves nothing.
- **A custom scoring framework.** The AI drafts it, shows a preview, and saves
  only when you choose Save. Saving creates a new version; earlier rounds keep
  the version they used. Owners and admins only.
- **Installing a content pack**, including the free tutorial pack. An owner or
  admin approves the exact pack version first.
- **Recording an issue decision or status.** Owners and admins only; deeper
  review and triage live in the `review` skill.

Accepting the terms and granting support access are always your own explicit
choice.

## What SQUAT stores

Projects and their setup, scenarios, personas, line-ups, scoring frameworks,
templates you import, and workspace notes. Personas, scenarios and scoring
frameworks keep their version history. Sensitive content is protected on the
server automatically; you do no setup for it. Local `.squat/` files stay on
your device and do not get that protection.

## Where to go next

- `recruit`: add a squad member.
- `squad`: manage members, line-ups and learnings.
- `run-round`: run a round; it asks whether you want a scored round or a panel
  when that is unclear. `run-uat` is the scored round; `run-panel` is the
  panel.
- `review`: results, findings, summaries and reports.
- `playbook`: turn goals and evidence into a staged research program.
- `steward`, `maintain`, `concierge`: product sweeps, workspace upkeep, and
  help with multi-step or stuck jobs.

## SQUAT tools used

`projects_list`, `project_uat_status`, `project_get`, `project_save`,
`workspace_notes_list`, `workspace_note_save`, `show_card`,
`scenario_usage_get`, `round_get`, `round_readiness_get`, `template_browse`,
`template_import`, `framework_save`, `framework_history`, `knowledge_resolve`,
`issue_update`, `persona_get`, `squad_members_list`, `workspace_info`,
`workspace_bootstrap_get`, `workspace_list`, `workspace_switch`,
`methodology_get`, `squat_help`.

SQUAT's method is its licensed content. Your personas, scenarios, results and
learnings are yours, and the AI shows them in full when you ask.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
