# First-Principles Derivation Guide

Guide the learner to derive their own initial architecture from scratch using **only** `./feynman/topics/<slug>/00-problem-context.md` (Part A).

## Spoiler Guard (Non-Negotiable)

- **Do NOT read, reference, or hint at `00-reference-bundle.md`** during this stage.
- If the learner asks "How does the real system do it?", remind them that capturing their own design first exposes exact mental-model gaps when comparing later.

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

Save the learner's completed axioms, challenged assumptions, and minimal architecture to `./feynman/topics/<slug>/01-my-design.md` before unlocking `00-reference-bundle.md`.
