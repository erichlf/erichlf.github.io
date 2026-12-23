---
share: true
title: A Human-in-the-Loop Software Factory
author: Erich L Foster
email: erichlf AT gmail DOT com
date: 2026-12-22 Tue
tags:
- ai
- software-factory
- human-in-the-loop
- opencode
category: blog
permalink: /blog/2026/12/22/a-human-in-the-loop-software-factory/
sort-key: blog/human-in-the-loop-software-factory.org
description: A brief tour of a skill-driven software factory that stops at explicit human approval gates
keywords: software factory, human-in-the-loop, ai coding, code review, workflow
updated: '2026-12-22'
---

## The loop

The factory lives in my [dotfiles](https://github.com/erichlf/dotfiles) under `home/dot-opencode/skills/factory`. It is an OpenCode skill that carries one software ticket through a fixed loop:

```mermaid
flowchart LR
    intake --> spec --> plan --> implement --> check --> review
    review --> peer_review["peer-review"] --> done
    check -- fail --> implement
    review -- change requests --> implement
    peer_review -- rework --> implement
```

<script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
<script>
  mermaid.initialize({
    startOnLoad: false,
    theme: "base",
    themeVariables: {
      fontFamily: "Menlo, Monaco, monospace",
      fontSize: "14px",
      primaryColor: "#ffffff",
      primaryTextColor: "#333333",
      primaryBorderColor: "#999999",
      lineColor: "#666666",
      secondaryColor: "#f5f5f5",
      tertiaryColor: "#ffffff"
    },
    flowchart: { useMaxWidth: true, htmlLabels: false, nodeSpacing: 24, rankSpacing: 32 }
  });
  document.querySelectorAll("pre.src-mermaid").forEach(pre => {
    const div = document.createElement("div");
    div.className = "mermaid";
    div.textContent = pre.textContent;
    pre.replaceWith(div);
  });
  mermaid.run({ querySelector: ".mermaid" });
</script>

A foreman session runs the loop. It handles intake and peer review itself, writes each stage change to the job's `state.json`, and launches a subagent for spec, plan, implement, check, and internal review. Each subagent loads a smaller skill for its stage and works on its own branch. The dashboard reads the same job files and shows where every ticket stands.

## Stages and skills

The factory skill is mostly orchestration. The workflow comes from the skills each stage loads.

- **Spec.** A spec subagent loads `grilling`, which runs a structured interview about the ticket. The subagent returns questions for the foreman to ask, records the answers in `spec-notes.md`, and writes `spec.md` only when the interview is finished.
- **Plan.** The plan subagent loads `ponytail` and chooses the smallest change that satisfies the spec. If the work needs several pull requests, the plan creates dependent tickets and queued jobs.
- **Implement and check.** Implementation loads `tdd` and `ponytail`, writes a failing test first, then makes it pass on the job branch. Check loads `check` and runs the build, lint, and tests in that order, recording each result for the dashboard. A failed check returns to implementation.
- **Internal review.** Three parallel subagents load `review` and examine the diff against the spec for correctness, security, and maintainability. Every change request must be addressed. An unclean second round stops the job for a human decision.
- **Peer review.** The foreman writes the pull request description, pushes the branch, starts the CI poller, and waits for a person to approve the PR and run `/factory done`. `/factory rework` loads `address-pr-comments` to sort reviewer comments into fixes, replies, and questions for the human.

## Commands and configuration

Daily operation uses a small command set:

```sh
/factory PROJ-123
/factory next
/factory rework PROJ-123 "address the pagination comments"
/factory done PROJ-123
```

`/factory PROJ-123` performs intake and leaves the job queued. `/factory next` starts spec, subject to the concurrency limit. The default configuration keeps work narrow:

```json
{
  "concurrency": 1,
  "peerReviewLimit": 3
}
```

The concurrency limit caps active jobs past spec. The peer review limit stops background work from opening more PRs while reviewers are busy. A person can still start a job by running `/factory next` directly.

## Where a human is required

The factory runs the inner loop on its own and returns control to a person at explicit points:

- **Spec approval.** After grilling finishes, the foreman shows `spec.md` and waits for approval before planning starts. Requested changes go back to the spec subagent.
- **Peer review triggers.** Before opening a PR, the factory stops for a human if the diff touches auth, secrets, CI, or out-of-scope infrastructure, if it changes more than 150 lines excluding unit tests, or if `spec.md` still has open questions.
- **Reviewer selection.** The human chooses who reviews each PR. The factory offers the last reviewers used for that repository, accepts usernames, team slugs, or names, resolves names to accounts, and saves the choice.
- **Rework scope.** `/factory rework` takes the human's notes first, then PR comments. Questions the factory cannot answer from the spec come back to the human. If the requested change alters scope, the factory suggests `/factory respec`.
- **Done and tracker steps.** `/factory done` checks that CI passed, the PR is approved, and the branch is mergeable before merging. Tracker transitions and QA or release notes that require approval stop for the human instead of being guessed.

Other failures stop in the `needs-human` state. These include three failed check rounds, an unclean second review round, missing CI results, or a closed PR. The job writes `needs-human.md` with the reason and evidence, and `/factory resume PROJ-123` continues after the person fixes the cause.

## Dashboard and usage

The factory dashboard is a small local page served from `~/.factory` by a Python HTTP server. It refreshes from job files every few seconds. The screenshots below use synthetic example data.

![Factory board with jobs in spec, plan, implement, check, internal review, peer review, and done columns](assets/factory-board.png)

*Figure 1. The board shows each stage as a column. Red cards stopped for a human, dim cards are queued, and blue cards are in peer review. Check and review chips summarize each round, and the right edge of each card links to the PR and CI result.*

![Opened active job panel showing per-job usage charts and review documents](assets/factory-job-panel.png)

*Figure 2. Opening an active job shows its per-stage cost, token, and time breakdown above the spec and review files a human needs to inspect.*

![Usage page showing cost by stage and ticket, token breakdown, average time by stage, and quota bar](assets/factory-usage.png)

*Figure 3. The Usage page aggregates every job. It breaks down cost by stage and ticket, token totals by type, and average time per stage, with a separate average that excludes peer review waits.*

Each time the foreman changes stage, it appends a session entry to the job. `usage.py` reads token counts and cost from the OpenCode database, rolls subagent sessions into the stage that launched them, and writes `usage.json` and `durations.json`. The Usage page turns those files into the charts above. That makes the cost of each stage and the time spent waiting for review visible, which helps when tuning models, concurrency, or review capacity.

## Credits

Several skills in my dotfiles are adapted from work by Matt Pocock and Poteto. `grilling` and `tdd` come from [Matt Pocock's skills](https://github.com/mattpocock/skills). `unslop` comes from [Poteto's pstack](https://github.com/cursor/plugins/tree/main/pstack), and `deslop` comes from the companion [Cursor Team Kit](https://github.com/cursor/plugins/tree/main/cursor-team-kit) that pstack uses. The `ponytail` skill comes from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail).
