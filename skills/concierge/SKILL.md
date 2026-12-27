---
name: concierge
description: SQUAT entry point for multi-step setup, migration, import, recovery, artifact reuse, support, and troubleshooting.
metadata:
  version: "0.56.4"
  build: "20261227.1"
---

# SQUAT concierge

Use this skill whenever you're unsure what to do next or how to get something
done, at setup or long after. Every SQUAT menu offers **Ask the concierge**.

**Before you act, load the served method.** Invoke the MCP prompt `concierge`
if your app offers MCP prompts; otherwise call `methodology_get` with the slug
`mcp-prompt/concierge`. If neither is available, call `squat_help`. Follow the
served method; this page only says what the workflow does.

## How it works

The AI reads your workspace and your workspace notes, follows the notes, and
then tells you in a sentence or two where things stand and asks what you
want to do. For a job with several steps it shows a short numbered plan, named
by what you get, and waits for your go-ahead. If the plan changes, it says so
and asks again. It makes the SQUAT calls itself. If a job belongs to one other
workflow, such as a recruiting interview or a hygiene sweep, it hands you
there.

## Jobs it handles

- **First-time setup.** Project first: the product you're testing, its target
  and context, then scenarios, then squad members and a squad, then a first
  round. It offers the free SQUAT tutorial pack for a practice round.
- **Finishing a project's setup.** It drafts each missing setup item from your
  own material, shows you the draft, and saves it only after you approve that
  item.
- **Content packs.** Browse ready-made packs, install or update one, turn one
  off, or add the free avatar pack.
- **Bringing in what you already have.** A persona document goes through the
  recruiting import. Past rounds are added to your ledger with their original
  dates, after each old persona and scenario is matched to one in SQUAT.
  Use the app’s own file access for the non-secret source material you select.
  Never read credential files. Record the project, persona and scenario matches
  and the rounds you plan to import. Review the matches with the operator.
  Before adding a past round, ask the operator how it was run, with nothing
  preselected. Use the scored choices from `round_readiness_get` under
  `approachGuidance.methodChoices`. Send `{methodId, operatorConfirmed: true}`
  as `methodChoice` in the round file or direct `round_backfill` call.
  If the operator says they truly don't know, send
  `{methodUnknown: true, operatorConfirmed: true}` for that round. Resolve
  missing choices before submitting any rounds.
  For each individual import, save a fresh `idempotencyKey` before calling
  `round_backfill`. Send the key and omit the file-only `format` field.
  If the reply is lost, call `round_backfill_receipt_get` with that key.
  If the status is `saved`, stop. If it is `no-receipt`, retry only with the
  same key and unchanged content. If a call is refused, identify the affected
  round and check what was already saved.
- **Reusing files.** Choose an existing project artifact or use the app’s
  supported upload flow. Retrieve hosted artifacts up to 5 MiB with
  `artifact_content_get`. For items over 5 MiB and up to 25 MiB, call
  `artifact_resource_link_get` followed by authenticated `resources/read`
  on a host that can safely attach the file. Pause if the host cannot
  deliver the exact content.
- **Resuming an interrupted round.** Keep the original files on the device.
  Never paste a private journal or coordinator credentials into chat.
  For an older open panel with client-assigned IDs, proceed only with
  authorized access to the original portable transcript. Stop if its source
  is uncertain or required evidence is missing. Verify the current coordinator
  and check what SQUAT saved. Before the first import, stop unless the
  transcript’s `roundId` and `expectedHead` match the round and its last
  confirmed turn. Use `dialogue_import` with
  `action: "import_panel"`, the original `roundId`, `importId`, `expectedHead`
  and all `turns` in their original order. Supply the coordinator separately.
  Omit the file-only `format` field. Only if the reply was lost, retry the
  identical batch with the original ID and head. Never resend just part of it.
  Verify the receipt and the last saved turn before continuing.
  For newer rounds with server-assigned IDs, check `asOf` in
  `dialogue_get`. A turn missing from that view may still be saving.
  If you’re unsure whether a turn was saved, pause and report it.
  Resume from the last turn SQUAT confirmed. Rerun a turn only after
  confirming it was never saved. Never reconstruct turns from memory.
- **Editing a scoring framework.** Done in conversation: the AI drafts the
  criteria and anchors, shows a preview, and saves only when you choose Save.
- **Support cases.** It lists your newest support cases or opens one with its
  conversation, and closes a case when you ask.
- **Errors and stuck sessions.** It translates the error, names the cause and
  the one next step, and offers to do it. If SQUAT isn't connected to this
  session at all, it gives you the steps to connect SQUAT in your AI app's
  settings; you make that connection yourself, often in a new session.
- **Deleting round data.** See "Where you decide" below.
- **Tutorials.** When a short SQUAT tutorial matches your job, it can offer
  one link, after doing the job if you asked it to.

## Where you decide

- **Saves.** The AI shows a draft and asks before saving anything you author or
  approve: a persona, a scenario, a scoring framework, a project setup item, a
  summary or a report. It also asks before importing rounds into your ledger,
  retiring anything, changing a scenario's login settings, or archiving a
  project. Routine recording inside a round you started just happens, and the
  AI tells you what it saved.
- **Always your explicit choice:** accepting the terms, granting SQUAT support
  access, and any attestation.
- **Content packs.** Before installing or updating, the AI tells the owner or
  admin the pack's name, version, what it adds and its license information,
  and asks. If the choice changes, it asks again. Turning a pack off stops
  future installs and updates and keeps what's already installed.
- **Past rounds.** You review how old personas and scenarios are matched to
  SQUAT records before any round is added. An inferred date gets a note, and
  an unclear status is your call.
- **Closing a support case.** You give the case reference and one reason:
  `solved-it-myself`, `no-longer-needed`, `filed-by-mistake`,
  `validated-resolved`, or `other`. Use `validated-resolved` when the user has
  checked support's fix and confirms it works. You can add a short
  explanation. Only the account that opened the case, or a workspace owner or
  admin, can close it. Duplicate and spam cases can't be closed, and closing a
  case that's already closed changes nothing.
- **Which SQUAT you're working in.** When more than one SQUAT connection could
  be in play, the AI checks which one this session is using before an import,
  export, deletion or protection change. If it isn't the one you mean, or it
  can't tell, it stops and asks.
- **Deleting round data** (owner or admin). Deleting one round moves it to the
  trash for 30 days, and it can be restored completely. Deleting a project's
  rounds, or all rounds, runs three checks in order: how many rounds per
  project will move to the trash; an offer of a portable export, which the AI
  waits on; then you type `DELETE ALL ROUNDS` yourself.
- **Purging the trash.** A purge is permanent. The AI shows
  the exact targets and a link to a signed-in SQUAT page; the workspace owner
  reads a six-digit code there and types it into the chat. The AI never
  fetches, guesses or fills in the code. Afterwards it reports what was
  removed and what's still pending.
- **Feedback about SQUAT.** If something in SQUAT itself was unclear, the AI
  may suggest a note for the SQUAT team. It shows you the exact text, asks
  whether it may send it, and sends only on your yes, with nothing from your
  project in it.

## Logins and credentials

Login details for the product you're testing never go into the chat, SQUAT,
transcripts or findings. Use dedicated test accounts, never personal or
production ones. Logins are set up on your own computer; if you have to type a
password into the browser yourself, the AI pauses browser actions and
recording while you do.

## What you can return to

Your saved projects, personas, scenarios and frameworks; rounds in your ledger
(imported rounds are marked but count fully); deleted rounds in the trash for
30 days; your support cases and their conversations; and any export on your
account page.

## If SQUAT can't continue

If SQUAT replies that this workflow isn't available in this session (for
example, the terms aren't accepted yet, or the workspace is closed or on
hold), the AI calls `squat_help` and tells you what needs attention.

## SQUAT tools used

`workspace_info`, `workspace_bootstrap_get`, `projects_list`,
`project_uat_status`, `squad_members_list`, `issues_list`,
`workspace_notes_list`, `project_save`, `context_save`, `scenario_save`,
`persona_get`, `content_pack_browse`, `content_pack_install`,
`content_pack_revoke`, `round_readiness_get`, `round_backfill`,
`round_backfill_receipt_get`, `artifact_content_get`, `artifact_resource_link_get`,
`dialogue_get`, `dialogue_import`, `dialogue_turns_record`, `framework_save`,
`framework_history`, `knowledge_resolve`, `scenario_usage_get`, `round_get`,
`ledger_summary`, `round_delete`, `round_restore`, `export_request`,
`trash_purge_prepare`, `trash_purge_authorize`, `trash_purge_status`,
`integrity_check`, `support_case_view`, `support_case_close`,
`feedback_submit`, `show_card`.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
