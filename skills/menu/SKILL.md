---
name: menu
description: SQUAT menu — your status and the moves that make sense next.
metadata:
  version: "0.56.3"
  build: "20261222.3"
---

# SQUAT menu

Use this skill when you ask for the menu, your status, or what you can do next
while work is already under way. It is the SQUAT front door without the
welcome.

**Before you act, load the served method.** Invoke the MCP prompt `menu` if
your app offers MCP prompts; otherwise call `methodology_get` with the slug
`mcp-prompt/menu`. If neither is available, call `squat_help`. The menu method
loads the front-door method in turn. Follow them; this page only says what the
workflow does.

## What it does

- The AI reads your projects and the status of the one you're working in, and
  reads your workspace notes and follows them. It keeps the project you
  already chose this session and doesn't ask again.
- It shows one card: the project you're working in, or the whole workspace if
  no project is selected or you ask for the overview. Your app draws the card,
  or shows the same facts as text.
- If something is blocking you, the fix is the first move offered, in plain
  words.
- Every menu has two to four moves, including **Ask the concierge**, and a way
  to wrap up when that fits.

## Where you decide

You pick a move. The AI then hands you to the workflow that does it:
recruiting, running a round, review, a steward sweep, maintenance, or the
concierge for multi-step or stuck jobs. If a project setup item is missing,
the AI drafts it, shows it to you, and saves it only after you approve that
item.

## Switching workspaces

Ask to switch and the AI lists the workspaces your account can reach: the ones
it owns and the ones where it holds a seat. When you choose one, SQUAT points
your account at it. The switch takes effect the next time your AI app connects
to SQUAT, so reconnect SQUAT in your app afterwards; the current session stays
in the workspace it started in.

## If SQUAT can't continue

If SQUAT says this workflow isn't available in this session, for example
because the terms aren't accepted yet or the workspace is closed or on hold,
the AI checks with SQUAT and tells you what needs attention first.

## SQUAT tools used

`projects_list`, `project_uat_status`, `workspace_notes_list`, `show_card`
(project, workspace and steering cards), `workspace_list`,
`workspace_switch`.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
