---
name: run-panel
description: SQUAT entry point for running a qualitative panel round, such as a design panel.
metadata:
  version: "0.56.3"
  build: "20261222.3"
---

# Run a panel

Use this skill when the operator asks for a design panel, a concept panel, or a follow-up panel. It goes straight to a panel.

## Load the method first

Before you act, load the served method. Invoke the MCP prompt `run-panel` if your app offers MCP prompts; otherwise call `methodology_get` with slug `mcp-prompt/run-panel`. That method works with `mcp-prompt/run-round`, `mcp-prompt/run-round-roles`, the chosen mode's document and the design panel moderation guidance; load and follow each one it names, and moderate with the full guidance. If the method can't be loaded, or the session is restricted, call `squat_help`, tell the operator what needs attention, and don't run the panel from memory.

## What happens

Before something is built, squad members from the project's default line-up, or an explicitly directed cast for the round, react in character to a design: a wireframe, mockup, redesign proposal or copy draft. A moderator asks the questions from a saved panel guide, one squad member at a time, and every spoken turn is saved word for word. A design panel is the one kind of panel today. It never replaces a round on the live product once the thing exists.

When writing a new panel guide or an explicitly approved guide revision, use an open first question such as: “What stood out to you in what you saw or experienced? You can describe what you noticed, thought, felt, inferred, or sensed intuitively, in your own words.” These are examples, not boxes to fill. In an active or pinned round, ask the saved canonical question; do not add this example as an extra opener or rewrite a pinned question. Accept a participant’s own report of no particular reaction without suggesting that answer. After the first response, moderators may ask one optional, neutral follow-up at a time. When relevant to the research question, ask, “Was anything surprising?” Ask, “Was anything delightful?” only when the research question calls for it or the participant has already raised it. Keep these questions separate; do not imply that either reaction occurred. “What else stood out to you?” remains an open follow-up. Do not presume a problem or coach a solution. Participants may offer a suggestion or desired change; record it as their input. The evaluator may derive recommendations from the evidence, and the operator or product owner decides. A panel has no pass or fail result, stays out of scored trends, and does not turn findings into tracked issues automatically.

The shared steps (workspace notes, project and cast, model choice, earlier learnings, sign-in, watch or summary, start, completion and conduct review) are the same as in `/run-round`.

## Modes

| Mode | What it needs |
|---|---|
| **Live** | An AI app that runs each squad member and the neutral reviewer in contexts separate from the moderator, and can show each question's material to the squad member exactly. |
| **Facilitated dialogue, one question at a time** | The AI asks each squad member one saved question, saves the answer, then asks the next, and SQUAT checks the order as it goes. It needs an app that sends each question to the squad member on its own. Use it when the full Live chain isn't available. Older panels with no declared mode ran this way. |

Represented and Submitted transcript are for scored rounds only.

**You choose how a new panel runs.** Before a new panel starts, the AI shows you both ways it can run, with nothing preselected, and marks each one "Works in this app" or "Not confirmed in this app". For a way that's not confirmed, the AI says which apps can run it and links to help. The badge only says whether this app can run it that way. SQUAT's checks, and the pause when something goes wrong, work the same in every app. You choose; the AI never chooses for you. If you say "just run it", the AI asks again: "I need you to choose how it runs before I start. It decides what SQUAT checks." SQUAT won't start a new panel without your choice. The AI uses `round_readiness_get` to find the panel choices in `approachGuidance.methodChoices` and sends `methodChoice: {methodId, operatorConfirmed: true}` with the chosen ID to `round_start`. Your choice is saved with the round.

If something a mode needs is missing, the AI tells you what that prevents, and you choose to fix it, go ahead with the limit, switch mode, or stop.

## Decisions specific to a panel

- **Panel guide.** The AI reuses a saved guide only when its purpose fits yours. Otherwise it agrees the purpose with you and creates a named guide with its questions. One guide per research purpose; a different purpose is a different panel. A guide from the workspace library is copied into the project, with its material attached, before use.
- **Material.** You confirm the files, their labels, their order and which question each one goes with. The AI reuses a matching saved version from the project's file library or uploads new files, then fixes that version to the panel.
- **Ready check.** The AI checks the setup before starting and names anything that blocks it. It continues only when the check passes.

During the panel:

- Each question's material is shown to the squad member, in order, before the question is asked: images as images, audio as audio, text as text. A file name or description doesn't count. If the AI can't deliver a required item, it stops instead of asking for an imagined reaction.
- **Before materials are sent, the AI checks with you.** It shows you who will receive them and the images in the order they will be shown, for example: "Next: question 3 for Maya. She will see 2 images, in this order: 1. Home screen, 2. Checkout. Send them?" It waits for your yes before sending anything. If you change the person, the images or the order, it shows the new plan and asks again.
- **After materials are sent, the AI reports what happened.** It tells you the result for each item: shown, failed, or not sure. For anything that failed or is not sure, it says what it will do next, for example "Checkout did not load; I'll send it again" or "I'll stop before the question and ask you". It doesn't ask the question until every item is shown.
- In Facilitated dialogue, each squad member gets one question at a time, in the guide's order, and answers it before the next question is sent. Each question reaches the squad member through SQUAT's brief for that question only. If a squad member won't answer a question, you can skip it for them with a reason, and the skip is kept.
- In a Live panel there is no skipping a required question. If material can't be shown, you choose to retry or end the panel. If you end it, the AI follows **A bad session** in `/run-round`. It can offer a new Facilitated dialogue panel if you want to continue another way.
- The moderator may follow an unexpected topic with a few neutral follow-ups that stay within the question and its material. Each one is saved with the answer that prompted it.
- The AI tells you progress by name, for example which squad member is on which question and that the previous exchange is safely saved.

The decisions shared with every round (unexpected tool calls, thin finding support, conduct review, workspace notes and feedback to SQUAT) work as described in `/run-round`.

## If the method goes wrong

The AI may realize partway through that it made a method mistake: for example, it sent a question before the previous answer was saved, or the app turned out not to send each question to the squad member on its own. When that happens, it stops, tells you plainly what went wrong and whether later questions may already have reached the squad member, and reports it to SQUAT. SQUAT pauses the panel, the same way in every app, and you choose, with nothing preselected:

- **Fix and continue:** a fresh conversation with the affected squad member, from the next unanswered question.
- **Switch method:** this round stops and a new round, linked to it, starts with the other method.
- **Keep going out of method:** with your reason. The round is labeled Out of method and can't be accepted as Facilitated dialogue.
- **Stop:** saved answers stay readable, and the round is marked Stopped.

Your choice and reason are saved with the round. If the whole round went wrong, the AI stops and follows **A bad session** in `/run-round`. It offers a new round only after a workspace owner or admin has invalidated this one and you choose to continue. Any new round is clearly labeled as a restart of the earlier one, and the AI tells you both round names. The AI never restarts, switches method or carries on past a mistake silently.

## After the panel

A neutral reviewer reviews each squad member’s conversation. Once every squad member has a recorded reaction, the AI completes the round. A separate synthesis then presents shared reactions and meaningful differences, including positive, negative, mixed, and uncertain views. It preserves evidence-backed dissent and surprise or delight without letting one response stand for a pattern or implying prevalence among real users. Price and preference comments are hypotheses, not proof of what real people would pay.

The AI then drafts a Round Summary. It saves that draft as a working copy before it shows it to you, and says so. The working copy can be replaced and can't be cited. You choose **Save Round Summary**, **Revise summary**, **Review transcript alignment**, or **Skip for now**. Nothing becomes a saved, citable summary version until you choose Save. After a save, the AI can offer to add it to a Research Report, which it saves only on your explicit approval.

If a squad member's recorded reaction misstates what they said, the AI can propose a corrected version with a reason and saves it with your approval. The original stays as version 0.

## What SQUAT stores

The round, its panel guide version and its fixed material version; the method you chose and, if the method went wrong, the pause and your choice; every spoken question, follow-up and answer word for word with how fully it was captured; a note of what material was shown at each question; one reaction per squad member and any concrete findings; the conduct review and your response; Round Summary working copies and saved versions; and Research Reports. SQUAT protects all of this automatically.

## Records you can return to

The round card and transcript, the project's file library, the Round Summary, and any Research Report. Use `/review` to read them later.

## SQUAT tools used

The `/run-round` tools, plus `moderator_instrument_save`, `moderator_instrument_instantiate`, `knowledge_resolve`, `artifact_sets_list`, `artifact_set_version_create`, `artifact_content_get`, `panel_artifact_exposure_record`, `render_artifact_library_card`, `result_panel_reaction_revise`, `round_method_deviation_report`, `round_method_decision_record`, and `round_method_skip_record`.

**Outside capabilities:** separate AI contexts or subagents for each squad member and the reviewer (Live); an app that sends each question to the squad member on its own (Facilitated dialogue); an AI app that can show images, play audio and read attachments to the squad member when a question uses them.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
