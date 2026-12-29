---
title: '[Bug]: Antigravity Desktop App folds top-level answers to follow-up questions into collapsed "Worked for Xs" work-done drawer'
repository: discuss.ai.google.dev/c/antigravity/64
topic_id: 219602
url: https://discuss.ai.google.dev/t/bug-antigravity-desktop-app-folds-top-level-answers-to-follow-up-questions-into-collapsed-worked-for-xs-work-done-drawer/219602
submitted: 2026-12-29
status: submitted
media: attach
---

In the Antigravity Desktop App, when you send a follow-up question while an earlier prompt's work is underway, Antigravity briefly displays the legitimate top-level answer and then folds it into a collapsed `Worked for Xs >` drawer once it resumes the prior task, obscuring the answer from view.

## Steps to Reproduce

1. Send Prompt 1 requesting a multi-step coding task (for example, implementing a responsive header with a hamburger menu and gradual option truncation).
2. While Prompt 1's agent work is in progress (or as the agent continues working on Prompt 1), send Prompt 2 asking a direct, independent question (for example: `"I set up an admin on localhost:61180. Hoping that this made the admin in the online db. Is its db online?"`).
3. Observe the agent inspect the relevant files and output a legitimate top-level answer to Prompt 2, followed by resuming work on Prompt 1 (more tool calls / `Explored >` / `Implementing...`).
4. Observe the chat canvas right after the agent resumes tool execution for Prompt 1.

## Actual Behavior

The agent's top-level answer to Prompt 2 flashes briefly in the chat and is then folded inside a collapsed `Worked for Xs >` work-done drawer (e.g., `Worked for 38s >`), alongside intermediate `Explored files >` / `Explored >` entries, obscuring the answer from view unless the user manually clicks to expand `Worked for Xs`.

As a result, the user only sees the collapsed `Worked for 38s >` header and the resumed work indicator for Prompt 1 (`Implementing Priority+ responsive header and hamburger menu 22s >`), making it look like the follow-up question went unanswered.

## Expected Behavior

A legitimate top-level assistant response answering a user's follow-up/interleaved question should remain persistently visible at the top level of the conversation, directly under that user prompt.

Resuming tool calls for an earlier prompt should not retroactively collapse the preceding user-facing answer into a `Worked for Xs >` work-done drawer. Only intermediate tool calls and progress traces should be folded.

## Screenshot

![followup-response-folded-into-worked-for|441x500](upload://1F5s1lIrNGQBuOE7keUVub1tAuB.png)

In the annotated screenshot, red arrows highlight Prompt 1's resumed work continuing at the bottom (`Implementing Priority+ responsive header and hamburger menu 22s >`), while Prompt 2's direct answer (`No — localhost:61180's database is local only...`) got folded inside the circled `Worked for 38s v` drawer.

## Environment

- **App**: Google Antigravity Desktop App `2.43.1.0`
- **OS**: Windows (Build `26300.10253`, 26H2)
- **Surface**: Desktop App chat canvas (Orchestrator / Gemini Neon High)
