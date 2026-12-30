---
name: review
description: SQUAT entry point for reviewing rounds, the ledger, summaries, reports, and findings.
metadata:
  version: "0.56.9"
  build: "20261230.2"
---

# Review SQUAT history

Use this skill for round history and trends, comparing two rounds, what is broken now, checking a claimed fix, transcript alignment, and writing or reading Round Summaries and Research Reports.

## Load the method first

Before you do anything else, load the current SQUAT method for this workflow: invoke the `review` MCP prompt if your app lists it, or call `methodology_get` with slug `mcp-prompt/review`. Follow what it returns, including the summary and report formats it tells you to load. If the method does not load, call `squat_help`, follow any notice it gives, and do not run this workflow from memory.

If SQUAT replies that this workflow is not available in this session, call `squat_help` and tell the operator what needs attention first, such as accepting the terms or a workspace that is closed or on hold.

Call the SQUAT tools yourself. Never ask the operator to fetch or paste ledger data.

## What this workflow does

- **Picks the project.** Reads the workspace notes once and follows them. With more than one project, it asks you to choose by name and keeps projects separate unless you ask to combine them.
- **Shows the ledger** for the last ten rounds (more on request), with scored rounds and qualitative panels in separate sections. Panels are never read as pass or fail and never enter regression trends.
- **Names things plainly.** Rounds are named by project, title, date and build; findings and comparisons lead with persona and scenario names. IDs come second.
- **Compares two rounds**: which persona and scenario pairs went from pass to fail and from fail to pass, counts side by side, and each round's labels: how it ran (Live, Represented, Facilitated dialogue or Submitted transcript), how its evidence was recorded, and the app that ran it.
- **Labels scoring differences.** Results are like-for-like only when both rounds used the same scoring framework version. When they differ, or one side's framework is not recorded, the comparison still runs and says plainly that the two sides are not like-for-like.
- **Handles imported and invalidated rounds openly.** Imported historical rounds are marked and count in trends, with a note when a trend crosses into them. An invalidated round stays visible with its reason but leaves the trends, and SQUAT does not compare against it.
- **Shows what is broken now.** The issue list puts regressed issues first, then the rest by severity. Findings SQUAT attributes to the testing setup are kept in a separate **Set aside from product findings** list, out of defect counts, until you review them.
- **Points a claimed fix to a real check.** "Fixed" is a claim. To verify, the AI sends you to `run-round` for a verify round with the same persona that found the issue. Review alone never marks an issue resolved.
- **Aligns transcripts**: for rounds with a recorded dialogue, it lines up each moderator question with the persona's answer. Where an older round has none, it says exact turns are not available.
- **Closes with a short readout**: for scored rounds, the trend, the evidence and the first issue to look at; for panels, which research is complete, which panels lack a saved Round Summary, and a useful next research step.

## Round Summaries

For a panel, a concept interview or another research round, the AI offers a Round Summary drafted from that round's saved results and dialogue.

- **The AI keeps a working draft before showing it to you, and tells you so.** A draft is working material: saving it again replaces it, it has no history, it does not enter the ledger, and nothing can cite it. If the session ends, the draft is waiting next time.
- **You choose what happens next:** Save Round Summary, Revise summary, Review transcript alignment, or Skip for now. Skip keeps the draft. The AI discards a draft only when you tell it to.
- **Nothing is a Round Summary until you choose Save.** Save turns that exact reviewed draft into a numbered version. Later corrections are revisions; a later angle on the same round is an addendum. Earlier versions are kept.
- Summaries keep observations, interpretations, hypotheses, recommendations and uncertainty apart, and never turn simulated reactions into customer quotes, tracked issues or market proof.

## Research Reports

A Research Report compares one or more saved Round Summaries across a project, study or decision.

- The AI lists the saved summaries and asks which to include. A round without a saved summary needs one first.
- The AI shows you the full report. It is saved only when you choose Save Research Report. Other choices: Revise report, Add Round Summaries, Skip for now. If your app cannot save reports, the AI tells you the draft is not stored.
- Each save is a new version that records exactly which summary versions it used. Adding summaries later makes a new version and leaves the earlier one as it was.
- An owner or admin can mark an outdated or damaged report as no longer valid. Its history is kept, and the analysis is rebuilt from valid saved Round Summaries.

## Where you decide

- **Issue decisions and status.** The AI shows the evidence; an owner or admin records your decision or status change.
- **Set-aside findings.** You choose how each is resolved (for example AI Harness Limitation, No Clear Signal, Misclassified or Needs Rerun). Misclassified moves the finding into your issue list. The AI never decides these on its own reading.
- **Saving a Round Summary or a Research Report.** Only on your explicit Save.
- **A replacement round** after an invalidation, only when you are ready.

## What SQUAT stores

- Round Summary drafts (one per round, replaced on each save) and Round Summary versions.
- Research Report versions with the exact summary versions each one used.
- Your issue decisions and status changes, and your set-aside resolutions.

Afterwards you can return to the round, issue, Round Summary and Research Reports cards. In apps that show MCP resources, you can also pull a saved summary or report into the conversation by mentioning its `squat://round-summaries/...` or `squat://research-reports/...` address.

## Afterwards

After a summary or report is saved, if something in SQUAT was unclear, the AI may show you a short suggestion for the SQUAT team and ask "May I provide that feedback?" It sends only on your yes, and the text never includes anything from your project.

## SQUAT tools used

`workspace_notes_list`, `projects_list`, `ledger_summary`, `round_get`, `round_diff`, `result_get`, `framework_get`, `framework_history`, `scenario_usage_get`, `project_uat_status`, `issues_list`, `issue_update`, `agent_artifact_disposition`, `dialogue_get`, `round_summary_get`, `round_summary_save`, `round_summaries_list`, `research_report_get`, `research_report_save`, `research_reports_list`, `research_report_invalidate`, `show_card`, `feedback_submit`, `methodology_get`, `squat_help`.

This method is SQUAT's licensed content. Your personas, scenarios, results, summaries and reports are yours and are shown on request.

<!--
SQUAT (www.squat.pro)
Created by Eric Duell. Published by Elucidate Digital — a product studio of Elucidate Ventures.
Copyright ©2026 Elucidate Ventures LLC. All rights reserved.
For licensing information contact licensing@elucidate.ventures
-->
