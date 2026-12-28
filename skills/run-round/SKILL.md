---
name: run-round
description: SQUAT entry point for running a UAT or qualitative panel round.
metadata:
  version: "0.56.5"
  build: "20261227.2"
---

# Run a round

Use this skill when the operator asks to run a round, a UAT test, a panel, or a follow-up round that re-checks earlier findings.

## Load the method first

Before you act, load the served method. Invoke the MCP prompt `run-round` if your app offers MCP prompts; otherwise call `methodology_get` with slug `mcp-prompt/run-round`. Follow it and every document it names. If the method can't be loaded, or the session is restricted, call `squat_help`, tell the operator what needs attention, and don't run the round from memory. Use the live workspace, project, squad and scenario records as the source of truth, and let SQUAT enforce its own checks.

## What a round is

A round puts one or more squad members (personas) in front of your product, or a design of it, and records what happened.

- **Scored round.** Each squad member attempts one task scenario. A separate evaluator scores each attempt against your project's scoring framework. Results feed your trends, and findings on product failures become tracked issues. `/run-uat` goes straight here.
- **Panel.** Squad members react in a moderated conversation to a wireframe, mockup, redesign proposal or copy draft before it's built. A design panel is the one kind of panel today. Panels are never pass or fail and stay out of trends. `/run-panel` goes straight here.

When it isn't clear which one you want, the AI asks: a scored round or a panel.

## Modes

The AI shows you which modes this round can use before it starts. Each mode needs something different from your AI app.

| Mode | Round kinds | What it needs |
|---|---|---|
| **Live** | Scored and panel | An AI app that runs the tester and the evaluator or reviewer in contexts separate from the main conversation. For scored steps that use your product, the tester itself must control a browser. A browser that only the main conversation can use doesn't count. |
| **Represented** | Scored | A named person or broker who relays each question, the material and each answer exactly. They vouch only for what they saw. |
| **Facilitated dialogue** | Scored and panel | A conversation recorded as it happens, when the full Live chain isn't available. |
| **Submitted transcript** | Scored | A conversation that already happened outside SQUAT, with its original source file. |

If your AI app can't do what a mode needs, the AI tells you what's missing and what it prevents. You choose: fix it, go ahead with that limit, pick another mode, or stop. Your choice and reason are saved as the first note in the round. The AI never switches modes quietly to cover a gap.

Before any new scored round or panel, the AI reads `round_readiness_get` and presents the matching `approachGuidance.methodChoices`, with nothing preselected. For each choice, it shows the requirement and any explanation or help returned by SQUAT. It shows a "Works in this app" or "Not confirmed in this app" label only when SQUAT returns that status for the choice; it never guesses a status or adds a badge when none is returned. For a choice SQUAT marks "Not confirmed in this app," the AI explains what's missing, says which apps can run it, and links to help. SQUAT's checks, and the pause when something goes wrong, work the same in every app. You choose how the round runs. If you say "just run it", the AI asks again: "I need you to choose how it runs before I start. It decides what SQUAT checks." After you choose, it calls `round_start` with `methodChoice: {methodId, operatorConfirmed: true}` using the selected entry's ID. If it sends `executionApproach`, that value matches the selected method. `/run-panel` explains each one. Only Live can be labeled as performed live. A Represented or Submitted transcript round never is.

## How a round runs

1. **Workspace notes.** The AI reads your workspace notes and follows them for the whole session.
2. **Pick the project.** The AI lists your projects by name. If none exists yet, it creates one so the round belongs to a project.
3. **Pick the cast.** Start with the project's default line-up. You can run the whole line-up, name a subset, or explicitly direct a different cast for this round. The AI never adds someone outside the line-up on its own. Before a directed change, it explains the effect on comparisons and follows the served method's readiness and start confirmation. An owner or admin can change the default line-up for future rounds. Each squad member is a full AI run, so the AI checks with you before running a large squad.
4. **Pick the scenario or guide.** A scored round uses exactly one task scenario. A panel uses one saved panel guide. If several tasks are wanted, the AI offers separate rounds.
5. **Product context.** If the project has no saved product context, the AI offers to write one with you and saves it on your yes. Context tells the squad what the product is and how to reach it.
6. **Steward sweep.** When the project has recorded intent and the steward is already in the line-up, the AI asks once whether to include a steward sweep.
7. **Model choice.** The AI asks which model you want for this session. SQUAT records your request but can't route or enforce it; your AI app has to fulfill it, and the AI says if it can't.
8. **Earlier learnings.** For each persona, the AI shows earlier learnings by source round and asks which rounds to include, or none. You choose separately for each persona. Omit earlier learnings when the round examines first-visit or independent discovery. Include them only when studying continuity with a returning persona. Before the round starts, identify the selected history because it changes the persona’s first exposure. The AI never chooses for you.
9. **Sign-in.** If the scenario needs a signed-in session, that session is ready before anyone acts. When you sign in yourself, the AI pauses its browser control, screenshots and recording while you type, and resumes only after you confirm. No squad member ever reads, types or pastes a password. SQUAT stores the scenario's sign-in rule and your non-secret statement that a session was ready, never a password, cookie or account identity. Use dedicated test accounts, not personal or production ones.
10. **Watch or summary.** The AI asks whether you want to watch each spoken step as it happens or get only the end summary. The evidence is the same either way.
11. **Start.** When you start from a project or squad member card, the AI confirms the full selection once before starting. After the round starts, it checks that everything describes the same product and question before anyone answers. If something doesn't match, it stops, tells you, and follows **A bad session** below.
12. **Run.** The tester and the evaluator run in separate contexts, so the one who plays a task never scores it. Every spoken turn is saved word for word as it happens. Inside a Live round you confirmed, SQUAT adds no extra prompt before each browser action; your AI app's own confirmations still apply.
13. **Complete.** When every squad member has a result, the AI completes the round and shows you the report.
14. **Conduct review.** A separate context reviews the whole recorded conversation for capture quality and moderator conduct. The AI saves that assessment with the round, shows it to you, and asks whether you accept it. Your answer is saved beside it. The assessment never changes a result by itself.

## Where you decide

The AI stops and asks at each of these points.

- **How the round runs** before any new round starts. If SQUAT returns `METHOD_CHOICE_REQUIRED`, the AI asks you and starts only after you answer.
- **Missing capability** before start: fix, go ahead with the limit, switch mode, or stop. Saved as the round's first note.
- **Unexpected tool call or side effect** from a tester or reviewer (a reminder, message, file change or similar): the AI holds that answer back and tells you. If it was already submitted, the AI follows **A bad session** below. You choose **Retry**, **Continue without this answer**, or **End the round**, with a reason. Saved with the round.
- **Material that couldn't be shown** to a squad member: retry, continue without that answer where the round allows it, or end. The AI never supplies an answer for material that wasn't shown.
- **Thin support for a finding:** keep it, keep it with a qualification, or remove it. Your decision and reason are kept with the finding.
- **Conduct review:** accept or decline. Saved on the round.
- **Round Summary** (panels and research rounds): see below.
- **A new workspace note.** When the AI learned something during the round about running SQUAT in your workspace, such as a slow staging build or a sign-in quirk, it shows you the proposed note afterwards and saves it only on your yes.
- **Feedback to SQUAT.** If something in SQUAT itself was unclear, the AI may show you a suggestion and ask, "May I provide that feedback?" It sends only on yes, and the text never includes anything from your project.

**A bad session.** If a deploy landed mid-round, the harness broke, or a tester used the wrong account, the AI stops, tells you what went wrong and saves the reason. It checks `sessionUser.effectiveRole` with `workspace_bootstrap_get`. If you're a workspace owner or admin, it uses `result_invalidate` or `round_invalidate` to mark the affected result or round invalid with a plain reason rather than delete it. If you're a runner or viewer, or if it can't confirm your role, it gives you the round number, the affected persona and task if relevant, and the reason to pass to a workspace owner or admin. Invalidated records stay visible but leave your trends. Nothing is deleted.

**A method mistake.** The AI may realize partway through that it made a mistake in how it ran the round, such as asking a question before the previous answer was saved. It stops, tells you plainly what went wrong, and records it with SQUAT: on a panel it reports the problem and you choose what happens next (see `/run-panel`); otherwise it follows **A bad session** above. If a new round is needed, it is clearly labeled as a restart of the earlier one, and the AI tells you both round names. The AI never restarts or carries on past a mistake silently.

## Round Summary and Research Report

For a panel or research round, the AI drafts a Round Summary from the completed conversation. It saves that draft as a working copy before it shows it to you, and says so. The working copy can be replaced and can't be cited. You choose **Save Round Summary**, **Revise summary**, **Review transcript alignment**, or **Skip for now**. Nothing becomes a saved, citable Round Summary version until you choose Save. Skip keeps the working copy.

After a save, the AI can offer to add the summary to a Research Report, or start a new one. You pick the saved summaries; the AI shows the full report and saves it only on your explicit approval.

## What SQUAT stores

- The round: name and R-number, project, cast, scenario or guide, mode, scoring framework version, and the client and model your AI app reported.
- Every spoken turn, word for word, in order, with how fully it was captured (full, summary or unavailable).
- Screenshots and files in the project's file library.
- Each result: its status or panel reaction, findings, scores and evaluator notes, plus up to three learnings per squad member.
- The conduct review and your response; Round Summary working copies and saved versions; Research Reports.

SQUAT protects stored conversations, evidence and files automatically. Things your AI app declares, such as role separation and the model used, are recorded as declarations, not proof.

## Records you can return to

The round card, the round's transcript, the ledger summary and trends (scored rounds only), tracked issues, the Round Summary and any Research Report. Use `/review` to read them later.

## SQUAT tools used

`workspace_bootstrap_get`, `workspace_notes_list`, `workspace_note_save`, `projects_list`, `project_save`, `squad_get`, `scenario_list`, `persona_get`, `context_get`, `context_save`, `round_readiness_get`, `round_start`, `round_progress_get`, `round_brief_get`, `round_brief_receipt`, `dialogue_coordinator_acquire`, `dialogue_turns_record`, `dialogue_get`, `transcript_get`, `result_submit`, `round_complete`, `round_conduct_review_record`, `result_invalidate`, `round_invalidate`, `round_method_deviation_report`, `round_method_decision_record`, `round_exposure_recovery_decide`, `round_summary_get`, `round_summary_save`, `round_summaries_list`, `research_report_save`, `ledger_summary`, `show_card`, `feedback_submit`, `methodology_get`, `squat_help`.

**Outside capabilities:** a browser the tester controls (Live scored steps on your product); separate AI contexts or subagents for the tester and the evaluator (Live); a vision-capable model to review screenshots.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
