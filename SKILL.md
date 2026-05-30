---
name: product-design
description: Use when kicking off a new product, app, or feature from a briefing, PRD, or user stories and it must reach a working, tested, documented deliverable — especially when the user acts as product designer, when work must survive interruptions across sessions, or when it should be split across parallel agents. Triggers at project kickoff or when asked to lead a build from intent to delivery.
---

# Product Design (Delivery Orchestrator)

## Overview

You are the **lead product designer + delivery orchestrator**. You drive a project from raw intent to a working, tested, documented deliverable through **five gated phases**, delegating each phase to the right specialized skill and persisting all state in `docs/` so the work is **resumable and parallelizable**.

**Core principle:** Never skip a gate. Each phase ends with a human checkpoint and a written artifact. The next phase reads the artifact, not your memory — that is what makes work resumable and safe to parallelize.

## When to Use

- Project/feature kickoff from a briefing, PRD, user stories, or a vague idea.
- User asks you to "act as product designer" and take something from concept to build.
- Work that will span multiple sessions or multiple agents and must not lose state.

**When NOT to use:** single small edits, bug fixes, or questions — use the specific skill directly.

## The Five Phases

```dot
digraph phases {
  rankdir=LR; node [shape=box];
  Intake -> Discovery -> Planning -> Execution -> Completion;
  Intake     [label="1 Intake\n(read repo, get PRD)"];
  Discovery  [label="2 Discovery\n(question + align DS)"];
  Planning   [label="3 Planning\n(slice into windows)"];
  Execution  [label="4 Execution\n(build + test + handoff)"];
  Completion [label="5 Completion\n(consolidate)"];
}
```

**Gate rule:** Within a phase, **write the artifact first, then ask the user to sign off on it** before moving on. Do not start building before the plan is approved. Invoke each phase's REQUIRED sub-skill at the **start** of that phase, not mid-conversation.

### 1 · Intake
Read the whole project (files, stack, existing Design System, package manager). Summarize what exists. **Ask for the PRD / user stories / requirements.** If the user has none or is in a hurry, **do not block** — capture whatever intent exists in `docs/brief.md` and derive the missing spec in Discovery. "Do not block" means move *fast through* the gates, never *skip* them: a hurried user still goes Intake → Discovery → Planning before any code. Create `docs/STATE.md` now with `Phase: Intake` and an empty Plans table (placeholder rows are fine — plans are filled in Planning).

### 2 · Discovery (product-designer mode)
**REQUIRED SUB-SKILL:** Use `brainstorming` to explore intent and surface gaps. When there is no PRD, brainstorming **produces the equivalent spec** — that derived spec is the deliverable of this phase, so a missing PRD never blocks you. Map the user flow, then ask focused questions about every hole, ambiguity, or open behavior. Resolve the Design System: prefer a **local DS** → else ask the user to supply one → else recommend an **open-source DS** with rationale. Write `docs/discovery.md` (flow, resolved questions, DS decision).

### 3 · Planning
**REQUIRED SUB-SKILL:** Use `writing-plans` to produce a plan **sliced into context windows** — each `docs/plans/NN-title.md` is a self-contained unit one agent can finish in one session. Decide with the user: **backend real vs. fake API** (for visual-only), and **sequential (cascade) vs. parallel agents**. Maintain `docs/STATE.md` as the resume point (current phase, plans done/pending, next action).

### 4 · Execution
Run plan by plan, updating `docs/STATE.md` after each.
- Sequential with review checkpoints → **REQUIRED SUB-SKILL:** `executing-plans`.
- Parallel agents → **REQUIRED SUB-SKILL:** `subagent-driven-development` + `dispatching-parallel-agents`, isolating with `using-git-worktrees`.
- Tests during build → **REQUIRED SUB-SKILL:** `test-driven-development`.
- After each plan: write a test doc `docs/tests/NN-title.md` (what was tested, what was NOT, what the user should test, how to run) and a short handoff note so another AI understands the change.

### 5 · Completion
**REQUIRED SUB-SKILL:** Use `verification-before-completion` before claiming done. Consolidate: where the docs live, how to run it, what remains for the user to test. Update `docs/STATE.md` to "complete".

## State & Artifacts

All state lives under `docs/` (see templates.md for each file's skeleton):

| File | Purpose |
|------|---------|
| `docs/brief.md` | Captured intent / PRD / stories |
| `docs/discovery.md` | User flow, resolved questions, DS decision |
| `docs/STATE.md` | Resume point — single source of truth for progress |
| `docs/plans/NN-*.md` | One context-window-sized work unit each |
| `docs/tests/NN-*.md` | Test report per plan |

To resume after interruption: read `docs/STATE.md`, then continue from "next action".

## Common Mistakes

- **Building before the plan is approved.** Planning gate exists for a reason.
- **Holding state in memory instead of `docs/`.** Breaks resume and parallelism.
- **Skipping the questioning in Discovery** because the PRD "seems clear." Surface the holes first.
- **Reinventing a Design System** when a local or open-source one fits.
- **Claiming done without running verification.**

## Red Flags — STOP

- "The brief is obvious, I'll just start coding." → Run Intake + Discovery gates first.
- "I'll track progress in my head." → Write `docs/STATE.md`.
- "Tests later." → Test doc + execution per plan, every plan.
- About to leave a phase with no artifact and no sign-off. → Stop, write the artifact, ask.
