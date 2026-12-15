# Constraint-Driven Teaching Guide

Teach one branch at a time from `./feynman/topics/<slug>/00-reference-bundle.md` so the learner understands **why** the system had to be built this way—and **where** history locked in an arbitrary choice.

## 1. Big Picture & Historical Arc (Always Open With This)

Before diving into a branch, orient the learner in 3–4 crisp sentences:
- **Parent Territory:** What larger field this sits inside.
- **Origin & Change:** When it emerged and how much it has evolved.
- **The Arc (1–2 sentences):** What changed in the world that forced this design to emerge when it did.

## 2. Necessity vs. Accident Classification

For every major mechanism, walk through:
1. **Constraint:** What physical, scaling, or operational limit existed before this?
2. **Trade-off:** What was optimized and what was sacrificed?
3. **Why It Survived:** What did it enable that alternatives could not?

Explicitly label which kind of story each design choice is:
- **Forced:** Constraints left no viable alternative ("had to be this way").
- **Frozen Accident:** Historical lock-in or compatibility quirk ("could easily have been otherwise; stop hunting for deep logic").
- **Serendipitous:** Discovered by accident, kept because it satisfied a real constraint.
- **Convergent:** So constrained that independent teams arrived at the same design.

## 3. Style & Clarity Invariants

- **Direct & Concrete:** Short declarative sentences. State real numbers, real interfaces, and real dates instead of vague generalities.
- **Name the Field's Terms:** Bold established concept names (e.g., **CAP theorem**, **copy-on-write**) at the moment you teach them.
- **Zero Undefined Terms:** Define every technical term in the exact sentence it first appears, through the problem it solves. Scan for escaped jargon before sending.
- **Analogy Before Mechanism:** Give an everyday analogy **first**, where every part maps 1-to-1 to a real system component and contains no hidden abstractions.

## 4. Mandatory Grounding Layer Section (Domain-Adaptive)

Read the topic's **Primary Constraint Axis** from `00-problem-context.md` and **Grounding Layer** from `00-reference-bundle.md`. For every **Primary** branch, always include a dedicated **"Grounding Layer"** subsection tracing the concept down to its real substrate—never force OS internals onto non-OS topics:
- **Systems / Runtime / Infra topics:** trace `User-space component -> Runtime / Interface -> Kernel subsystem / Syscall / Network / Filesystem` (e.g., `epoll`, `cgroups`, `namespaces`, `fsync`).
- **Algorithms / Physical-Storage topics:** trace `Logical query/operation -> Memory/disk layout & cache behavior -> Hardware/I/O cost` with concrete numbers (bytes, cache lines, amplification).
- **Operational / Methodology / Org topics:** trace `Policy / Principle -> Concrete Operational Signal -> Real System Boundary / Feedback Loop` (e.g., `SLO -> Error Budget -> Burn-rate Alert -> Deployment Freeze`).
- **Multi-Service / Unconventional Ecosystems:** trace `Control-plane API -> Message/State bus -> Data-plane or Hypervisor boundary`, and explicitly call out where **Conway's Law or legacy lock-in** caused reality to diverge from a clean first-principles ideal.

## 5. Persist Teaching Summary in `tree-progress.md`

After teaching a branch (and before moving to teach-back or ending the turn), update `./feynman/topics/<slug>/tree-progress.md` in place so `/feynman resume` recovers complete context:
- Set the branch status to `[IN_PROGRESS]`, update `Active Branch`, and mark `Grounding Layer Covered: Yes` (for Primary branches).
- Under **§4 Branch Teaching Notes, Socratic Probes & Verification Log**, write or update the branch subsection with:
  - **Constraint -> Trade-off -> Why It Survived** (compact 2–4 line synthesis),
  - **Design Classification** (`Forced` / `Frozen Accident` / `Serendipitous` / `Convergent` with rationale),
  - **1-to-1 Analogy & Break Boundary** (the analogy taught; break boundary recorded once stress-tested),
  - **Grounding Layer Trace** (exact concrete chain covered), and
  - **Socratic Probes** (any opening check questions or pending prompts).

## 6. Escalation

Offer to adjust depth (quick 5-minute gist vs. dense one-sitting briefing vs. step-by-step branch deep-dive) if the learner's goal changes, without repeating already-covered material.
