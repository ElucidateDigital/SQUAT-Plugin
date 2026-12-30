---
name: maintain
description: SQUAT entry point for workspace maintenance, retention, exports, and cleanup review.
metadata:
  version: "0.56.9"
  build: "20261230.2"
---

# Workspace maintenance

Use this skill for a periodic tidy-up: after a release, when the squad grows,
when you ask what's stale, or about once a month. Normal work never waits on
it.

**Before you act, load the served method.** Invoke the MCP prompt `maintain`
if your app offers MCP prompts; otherwise call `methodology_get` with the slug
`mcp-prompt/maintain`. If neither is available, call `squat_help`. Follow the
served method; this page only says what the workflow does.

## What the sweep covers

The AI reads first, works through the list below in order, and gives you one
short summary at the end: what's clean, what needs your decision (by name),
and what's urgent. It changes nothing on its own.

1. **Squad members not used lately.** Named one by one, with how long since
   their last round. Retiring keeps the profile and history and can be undone.
2. **Persona depth and sources.** Names the gaps in each squad member's
   profile, and sources or reviews that are unclassified, withdrawn, stale or
   missing. It recommends a review or a rebuild; it never approves or
   withdraws anything on its own.
3. **Squad spread.** Notes when a squad's behavior range is narrow enough to
   make results look alike, with recruiting advice. It never guesses
   demographics from names or writing.
4. **Scenarios that no longer match the product.** Suggests editing one in
   place or retiring it. Retiring hides it from new rounds, keeps its history
   readable, and can be undone.
5. **Workspace notes.** Asks which active notes are still true. A retired note
   is no longer followed in later sessions; notes are never deleted.
6. **Invalidated rounds.** Flags any whose reason is vague or missing, and
   checks nothing was missed. An invalidation can't be undone, so this is for
   discussion.
7. **Issues.** Leads with regressed issues, then ones open a long time with no
   decision. Issue decisions and status changes stay with you (owner or
   admin).
8. **Support access** (workspace owner). Shows what SQUAT support can see and
   when each grant ends, and recommends ending access that's no longer needed.
   The sweep never grants access.
9. **Content protection.** Reports any problem with your workspace's automatic
   content protection in plain words. The AI never asks you for key material.
10. **Logins for live testing.** SQUAT doesn't store login credentials. The AI
    checks that each scenario's login settings are current and points you to
    preparing the browser session yourself. It never asks for a password,
    cookie or token.
11. **Trash and purge.** Lists deleted rounds and when each can be purged.
12. **Portable export.** Offers the workspace owner a readable copy of the
    workspace's research.

License keys are rotated outside SQUAT; when it matters, the AI points the
owner or admin to the separate license instructions.

## Where you decide

Each change waits for your yes, and the AI names the exact item first.

- **Retire a squad member, scenario or workspace note.** You confirm each by
  name. A retired squad member or scenario stays in your workspace, marked
  retired, and can be restored. A retired note stays on record but is no
  longer followed.
- **Change an issue's decision or status.** Owner or admin, on your word.
- **Delete round data ("start clean")** (owner or admin). Deleting one round moves it to the
  trash. Deleting a whole project's rounds, or every round, runs three checks
  in order: the AI shows how many rounds per project will move to the trash;
  it offers a portable export first and waits for your answer; then you type
  `DELETE ALL ROUNDS` yourself. Deleted rounds stay in the trash for 30 days
  and can be restored completely.
- **Purge the trash.** A purge is permanent. The AI shows
  the exact rounds to be purged and a link to a signed-in SQUAT page. The
  workspace owner opens that page, reads a six-digit code, and types it into
  the chat within five minutes. The AI never fetches, guesses or fills in that
  code. Afterwards it checks the purge status, tells you what was removed and
  what's still pending, and, once the purge is complete, runs a report-only
  integrity check.
- **Request a portable export.** The workspace owner only. SQUAT builds the
  file in the background; when it's ready the owner gets an email and a SQUAT
  message, signs in again on the account page, confirms a data-handling
  notice, and downloads it within 4 hours. Up to 5 exports in 24 hours. Trash,
  account, billing and support records, credentials, licenses and audit
  records aren't included, and the file lists what it leaves out. It is not a
  full recovery archive.

## What you can return to

Retired squad members and scenarios, which can be restored; retired notes in
the notes list; deleted rounds in the trash for 30 days; the purge's status;
and the export download on your account page.

## Before it starts

The AI reads your workspace notes and follows them. If SQUAT replies that this
workflow isn't available in this session (for example, the terms aren't
accepted yet, or the workspace is closed or on hold), the AI calls
`squat_help` and tells you what needs attention.

## SQUAT tools used

`workspace_notes_list`, `workspace_note_retire`, `squad_members_list`,
`ledger_summary`, `persona_set_retired`, `scenario_list`, `scenario_save`,
`scenario_set_retired`, `issues_list`, `issue_update`, `support_access_list`,
`trash_list`, `trash_purge_prepare`, `trash_purge_authorize`,
`trash_purge_status`, `integrity_check`, `round_delete`, `round_restore`,
`export_request`, `show_card`.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
