# First-Principles Derivation Guide

Guide the learner to derive their own initial architecture from scratch using **only** `./feynman/topics/<slug>/00-problem-context.md` (Part A).

## Non-Negotiable Guards

- **Spoiler Guard:** Do NOT read, quote, reference, or hint at `00-reference-bundle.md` — and do NOT re-read raw source documents listed under `## Allow` in `sources-policy.md` — during this stage. If the learner asks "How does the real system do it?", remind them that capturing their own design first exposes exact mental-model gaps when comparing later.
- **No Pre-Filling `01-my-design.md`:** NEVER draft, fabricate, or pre-fill `./feynman/topics/<slug>/01-my-design.md` on the learner's behalf. Save `01-my-design.md` ONLY after collecting the learner's own reasoning across Checkpoints 1–4.
- **Explicit Override Only:** Skip the Prerequisite Gate or first-principles derivation ONLY if the learner explicitly asks you to skip or generate a starter design for them. When overridden, immediately tag the action `[USER-SKIPPED]` or `[AUTO-SELECTED]` in `01-my-design.md` (if created) and under `Gate Overrides` in `tree-progress.md`.

## Prerequisite Gate (Hard Stop Before Axiom Derivation)

1. Read **only** `./feynman/topics/<slug>/00-problem-context.md`.
2. Record the gate state in `./feynman/topics/<slug>/tree-progress.md` (creating it from `assets/tree-progress.tpl.md` if absent, or updating in place if present, with zero unresolved `{{...}}` placeholders and strictly spoiler-free):
   - Set `Current Stage: Prerequisite Gate`, `Active Branch: None`.
   - Populate **§0 Domain Profile & Prerequisites (Spoiler-Free)** from `00-problem-context.md` (Required & Helpful prerequisites, Constraint Axis, Falsification Method). Keep Sections 1, 2, 4 spoiler-free (no canonical Part B terms).
3. Present the **Required** and **Helpful** prerequisites from `00-problem-context.md` and ask one quick self-assessment question: *"Which of these prerequisites do you already feel solid on, and which feel shaky?"*
4. **HARD STOP:** Wait for the learner's reply before advancing to Checkpoint 1. Do NOT assume prerequisites are met and do NOT start generating axioms or `01-my-design.md` in the same turn.
5. Once the learner responds:
   - If all Required prerequisites are solid, proceed to Checkpoint 1 below.
   - If any Required prerequisite is missing, offer a clear choice:
     - **5-Minute Crash Primer:** Teach the missing concept right now (constraint -> intuition -> 1 concrete example) before continuing, OR
     - **`[PREREQ]` Branch:** Add it as a `[PREREQ]` row at the top of `./feynman/topics/<slug>/tree-progress.md` (merging in place) to clear first.

## Interactive Derivation Flow

Walk the learner through 4 compact checkpoints, asking **one focused question or prompt per turn** and waiting for their reasoning:

### 1. Establish Axioms (>= 3 Irreducible Truths)
Ask the learner to identify at least 3 facts from `00-problem-context.md` that:
- Cannot be decomposed further,
- Are provably true (not industry convention), and
- Cause definite failure if violated.

### 2. Define Problem Essence
Prompt the learner for a one-sentence problem statement and measurable success criteria (latency, durability, consistency, or resource bounds) stripped of implementation jargon.

### 3. Challenge Assumptions (>= 5 Rows)
Surface implicit conventions ("we need a central coordinator", "use a relational DB", "poll every second") and test each against the axioms:

| Assumption | Why Question It | Axiom(s) Tested | Verdict (`Keep` / `Discard` / `Modify`) |
| :--- | :--- | :--- | :--- |

### 4. Reason Upward to a Minimal Design
From the surviving ground truths, ask the learner to propose the simplest architecture that satisfies all constraints, justifying each added component by tracing it back to a specific ground truth.

## Output

Save the learner's completed axioms, problem essence, challenged assumptions, and minimal architecture to `./feynman/topics/<slug>/01-my-design.md` before unlocking `00-reference-bundle.md`. Confirm before overwriting if `01-my-design.md` already exists.
