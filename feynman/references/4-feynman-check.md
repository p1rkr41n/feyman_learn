# Feynman Teach-Back & Gap Verification Guide

Verify genuine understanding of a branch by having the learner explain it first, exposing the smallest causal gap, and testing transfer.

## 1. Five Core Rules

1. **Learner Explains First:** Never present the summary or textbook answer before collecting the learner's own explanation of the active branch.
2. **Fix 1–2 Smallest Gaps Per Turn:** Identify the 1–2 most critical causal jumps, missing links, or hand-waved steps. Never dump the entire curriculum at once.
3. **Socratic Probing Before Answers:** Ask targeted "why" or "what breaks if X changes" questions to help the learner repair the causal chain themselves. Only supply missing facts if they remain stuck after probing and ask for a hint.
4. **Strip Jargon:** Pick 2–3 technical terms **the learner actually used** in their explanation and require them to re-explain the mechanism without those words, using plain everyday language. (Never show a generic pre-made word blacklist.)
5. **Analogy Stress-Test & Transfer:**
   - Ask for an analogy (or inspect the one they used) and push until they identify **at least one boundary where the analogy breaks**.
   - Present a **novel scenario or edge case** outside the original example and ask them to predict system behavior using the underlying mechanism.

## 2. Pass Criteria & Notebook Update

Mark a branch `[DONE]` in `./feynman/topics/<slug>/tree-progress.md` ONLY when the learner:
- Explains the causal mechanism without circular jargon,
- Correctly traces the OS/kernel interaction (for Primary branches),
- Identifies where their analogy breaks, and
- Solves the novel transfer scenario.

After every check round:
- Append unresolved gaps to **Things I Don't Know (Active Gaps)** in `tree-progress.md`.
- Mark resolved gaps `[x]` and update the branch status (`[IN_PROGRESS]` or `[DONE]`) and timestamp.
- Recommend the next `[PENDING]` Primary branch (or Secondary branch once all Primary branches are `[DONE]`).
