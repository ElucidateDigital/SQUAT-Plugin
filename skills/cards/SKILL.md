---
name: cards
description: Show SQUAT workspaces, rounds, and results as visual cards (Markdown fallback for plain clients).
metadata:
  version: "0.56.8"
  build: "20261230.1"
---

# SQUAT cards

Cards are how SQUAT shows one result at a time: your workspace, a project, a
squad member, a round, a Round Summary, a report, an issue, a playbook, a live
panel's conversation, your messages or a menu of next steps.

**Before you show a card, load the card method.** This skill has no MCP
prompt, so call `methodology_get` with the slug `methodology/cards`. If that
call is unavailable, call `squat_help`. Follow the served method; this page
only says what cards do.

## What you see

- One card per reply. Long explanations, transcripts and anything you will
  want to copy stay in the conversation.
- Most cards are drawn by SQUAT from your saved records and carry the label
  **SQUAT authoritative**. The steward report and the steering menu are laid
  out by the AI and carry the label **Agent-composed view**: a useful working
  view, not a SQUAT record.
- Apps that support MCP Apps draw the card. Every other app gets the same
  facts and next steps as text, with the next steps numbered.
- Names and titles come first. Record IDs stay hidden until you turn on
  **Record IDs** in the card's gear.

## What the buttons do

- **Most buttons send a chat message for you**, worded as if you had typed it.
  The AI then does the work in the conversation. Pressing a button is never
  the confirmation itself: for example, **Run a round** on a project card
  leads to the full selection (project, squad, scenario and, for a scored
  round, the scoring framework) for you to confirm before anything starts.
- **On the messages card**, **Got it** opens **Remind me later** and
  **Dismiss**. Where your app lets the card call SQUAT directly, your choice is
  saved right away and the card refreshes; otherwise it goes to the AI as a
  chat message.
- **On the file library card**, **Preview** fetches that one file to show it.
  Nothing is fetched until you press it.
- **On a saved Round Summary or Research Report**, display controls such as
  density, record IDs, severity pills and severity labels change only your own
  view. When the card offers **Save view**, it shares those settings for that
  exact version with other readers. It never changes the content. **Reset to
  original** removes them.
- **On a persona card**, the card may ask whether an owner or admin wants to
  add a picture for the squad member: upload one, or choose the SQUAT avatar
  pack. Adding the avatar pack asks for its own confirmation first. Later, the
  card's gear lets you add, change or remove the picture. SQUAT never makes up
  a picture from a member's name or traits; the fallback is the member's
  initials.
- No button ever carries a delete or purge confirmation. Those always need
  their own separate step.

## What never goes on a card

Passwords, license keys and other credentials; transcripts, screenshots and
evidence; a squad member's full profile beyond the bio SQUAT shows; and any
confirmation phrase. If a result would include sensitive text, the AI shows it
as text in your conversation instead of on a card.

## SQUAT tools used

The AI calls `show_card`, `render_artifact_library_card` and
`render_live_panel_viewer`. Card controls call `message_ack`,
`artifact_content_get`, `display_preferences_update`,
`display_preferences_get`, `persona_picture_set`, `workspace_avatars_list`
and `content_pack_install` (avatar pack only, after its confirmation).

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
