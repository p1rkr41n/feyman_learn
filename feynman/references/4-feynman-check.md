# Feynman Teach-Back & Gap Verification Guide

Verify genuine understanding of a branch by having the learner explain it first, exposing the smallest causal gap, and testing transfer.

## 0. Topic Resolution & Context Recovery

- If invoked as `/feynman check <branch>` without a `<topic>` slug, scan `./feynman/topics/`:
  - If exactly one topic exists (or only one topic's `tree-progress.md` matches `<branch>`), select it automatically.
  - If multiple topics match or exist ambiguously, ask one focused question listing the candidate slugs.
- Confirm `./feynman/topics/<slug>/01-my-design.md` exists (or was explicitly overridden with `[USER-SKIPPED]`/`[AUTO-SELECTED]`) before opening `00-reference-bundle.md`; otherwise enforce the Spoiler Guard and route to **Stage 2**.
- Read `./feynman/topics/<slug>/tree-progress.md` (specifically `Branch Progress`, `Things I Don't Know`, and `§4 Branch Teaching Notes, Socratic Probes & Verification Log`), plus `00-problem-context.md` (for `Falsification Method`) and `00-reference-bundle.md`. Do NOT repeat already-resolved explanations.

## 1. Five Core Rules

1. **Learner Explains First:** Never present the summary or textbook answer before collecting the learner's own explanation of the active branch.
2. **Fix 1–2 Smallest Gaps Per Turn:** Identify the 1–2 most critical causal jumps, missing links, or hand-waved steps by quoting or pinpointing the exact phrase from the learner's explanation. Never dump the entire curriculum at once.
3. **Socratic Probing Before Answers:** Ask targeted "why" or "what breaks if X changes" questions to help the learner repair the causal chain themselves. Only supply missing facts if they remain stuck after probing and ask for a hint.
4. **Strip Jargon:** Pick 2–3 technical terms **the learner actually used** in their explanation and require them to re-explain the mechanism without those words, using plain everyday language. (Never show a generic pre-made word blacklist.)
5. **Analogy Stress-Test & Domain-Matched Transfer:**
   - Ask for an analogy (or inspect the one they used) and push until they identify **at least one boundary where the analogy breaks**.
   - Present a **novel scenario or edge case** tailored to the topic's **Falsification Method** in `00-problem-context.md` (e.g., I/O or complexity calculation for storage/algorithms, race/partition trace for systems, quantitative incident/error-budget drill for operations, or cross-service failure propagation for multi-service ecosystems) so the learner proves mechanism-level mastery rather than reciting prose.

## 2. Pass Criteria & Notebook Persistence

Mark a branch `[DONE]` in `./feynman/topics/<slug>/tree-progress.md` ONLY when the learner:
- Explains the causal mechanism without circular jargon,
- Correctly traces the Grounding Layer (OS/kernel primitives for systems topics, or concrete operational/protocol/feedback-loop mechanics for architecture/methodology topics) on Primary branches,
- Identifies where their analogy breaks, and
- Solves the novel transfer scenario.

After every check round, update `./feynman/topics/<slug>/tree-progress.md` in place:
- Under **§3 Things I Don't Know (Active Gaps)**: append any newly exposed or unresolved gaps as `- [ ] ...` and mark resolved gaps `- [x] ...`.
- Under **§4 Branch Teaching Notes, Socratic Probes & Verification Log** for the active branch:
  - Append the **Socratic Probes** asked (and learner's answers/remaining blocks),
  - Record the **Analogy Break Boundary** tested, and
  - Update **Feynman Check Result** (status `In progress` / `Passed`, stripped jargon terms, transfer scenario posed and outcome).
- Update **§2 Branch Progress** status (`[IN_PROGRESS]` until all 4 pass criteria are met, then `[DONE]`) and `Last Checked` date.
- Recommend the next `[PENDING]` `[PREREQ]` branch (if any), then next `[PENDING]` Primary branch (or Secondary branch once all Primary branches are `[DONE]`).
