---
name: playbook
description: SQUAT entry point for turning pasted evidence or a short interview into a staged research program.
metadata:
  version: "0.56.4"
  build: "20261227.1"
---

# SQUAT playbook

Use this skill when you want a research program built from what you already
have, such as support emails, NPS exports, error logs, comment cards or
earlier research, or from a question you want answered.

## Load the method first

Before you do anything else, load the current SQUAT method for this workflow:
invoke the `playbook` MCP prompt if your app lists it, or call
`methodology_get` with slug `mcp-prompt/playbook`. Follow what it returns. If
neither loads, call `squat_help`, follow any notice it gives, and do not run
this workflow from memory.

If SQUAT replies that this workflow is not available in this session, call
`squat_help` and tell the user what needs attention first, such as accepting
the terms or a workspace that is closed or on hold.

Call the SQUAT tools yourself.

## What this workflow does

- **Reads the workspace first.** Projects and readiness, rounds already run,
  saved Round Summaries and Research Reports, open issues, the project's
  target and scenarios, your recorded rulings, any saved playbook, and the
  workspace notes, which it follows. The program builds on what the workspace
  shows, even when that differs from what you expected, and the AI tells you
  what it found in a sentence.
- **Two ways in, or both.**
  - *Interview:* Ask one question at a time about the decision you face, the
    assumptions or concerns you want to examine, the evidence you have, who is
    affected, and what you have tried. Ask what evidence could support or change
    your current view, or leave it unresolved. Reflect the questions and
    uncertainty back so you can correct them. No single risk ranking or
    agreement is required.
  - *Pasted evidence:* you paste or attach the pile; the AI reads all of it,
    groups it into themes with the exact excerpts behind each, and says which
    questions the pile can't support.
- **Offers concept-interview guidance** when your goal is first impressions,
  onboarding, trial intent, concept understanding or early usability. That
  study stays a neutral conversation: it isn't turned into a score, and your
  research question stays yours.
- **Drafts the playbook** as a document you keep: what we know, research
  questions with the evidence behind each (anything without evidence is
  labeled an assumption to test), a recommended cast (existing squad members
  by name, with gaps as recruiting suggestions), a staged plan where each
  stage says what must be true to start it and what result passes or fails
  it, the decisions only you can make with a recommendation for each, and a
  note on spend. Order research questions and stages by their relevance to
  the decision and the uncertainty they address, not by a presumed worst case.
- Treats panel stages as what the simulated testers indicate, never as
  research with real people.

## Where you decide

- **The plan.** The playbook proposes; you decide. The AI asks you one open
  decision at a time and records who decided and when, using the name and
  date you give.
- **Keeping your evidence.** The AI may offer to save pasted evidence to the
  project's file library so later rounds and reports can cite it. Optional.
- **Each piece it sets up.** After you have seen the playbook, the AI offers
  to set up its parts and asks before saving each one:
  - the project's standing question and the product brief the squad reads
    (it shows you the change before overwriting either);
  - each scored scenario;
  - each panel guide, in the selected project or, if you choose, the
    workspace library.
- **The cast.** Recommending a cast never creates personas. New testers go
  through the `recruit` skill; line-ups from existing members are saved only
  on your yes.
- **Saving the playbook.** On your yes, SQUAT saves it as a versioned record.
  Each later save is a new complete version; earlier versions stay readable.
  Saving a playbook never starts a round.
- **Running a stage.** Only when you say go, the AI hands that stage to
  `run-round`. It never starts a round on its own.

## What SQUAT stores

- The playbook, every version, optionally tied to one project, with a count
  of decisions still waiting on you.
- Any scenarios, panel guides, project standing question, product brief or
  evidence files you approved.

Afterwards you can return to the playbook's card or ask for the full document
at any time; it is yours.

## SQUAT tools used

`workspace_bootstrap_get`, `ledger_summary`, `round_summaries_list`,
`research_reports_list`, `issues_list`, `workspace_notes_list`, `project_get`,
`scenario_list`, `intents_list`, `squad_members_list`, `knowledge_resolve`,
`artifact_set_create`, `project_save`, `context_save`, `scenario_save`,
`moderator_instrument_save`, `squad_save`, `playbook_list`, `playbook_get`,
`playbook_save`, `show_card`, `methodology_get`, `squat_help`.

SQUAT's method is proprietary. Your evidence, your playbook and your results
are yours and are shown in full whenever you ask.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
