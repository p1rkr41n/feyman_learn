# Feynman Notebook: {{TOPIC_NAME}}

**Topic Slug:** `{{TOPIC_SLUG}}`
**Active Scope:** `{{ACTIVE_VERTICAL_SLICE_OR_AWAITING_SLICE_SELECTION}}`
**Deferred Tracks:** {{DEFERRED_TRACKS_OR_NONE}}
**Gate Overrides:** {{NONE_OR_USER_SKIPPED_AUTO_SELECTED_TAGS}}
**Current Stage:** `{{CURRENT_STAGE}}`
**Active Branch:** `{{ACTIVE_BRANCH_OR_NONE}}`

<!--
Template Rules (remove this comment when writing the topic file):
- Replace every placeholder before saving; leave ZERO unresolved {{...}} tokens.
- At Stage 1 Scope Lock or Stage 2 Prerequisite Gate (before Part B is unlocked), populate Section 0 fully (spoiler-free) and keep Sections 1, 2, and 4 spoiler-free (no canonical branch names).
- In Section 2, add `[PREREQ]` rows ONLY when prerequisites are flagged missing; omit `[PREREQ]` rows otherwise.
- At Stage 3, MERGE into an existing file rather than overwriting Section 0, Deferred Tracks, Gate Overrides, `[PREREQ]` rows, or Active Gaps.
-->

## 0. Domain Profile & Prerequisites (Spoiler-Free)

- **Primary Constraint Axis:** {{CONSTRAINT_AXIS}}
- **Grounding Substrate Class:** {{SUBSTRATE_CLASS_WITHOUT_SPOILING_PART_B}}
- **Falsification Method:** {{FALSIFICATION_METHOD}}
- **Required Prerequisites:** {{REQUIRED_PREREQS}}
- **Helpful Prerequisites:** {{HELPFUL_PREREQS}}

## 1. Knowledge Tree Map (Mermaid Fallback)

```mermaid
flowchart TD
    Root["Root Problem: {{TOPIC_NAME}}"] --> Spine["Core Philosophy"]
    Spine --> P1["[Primary] {{PRIMARY_BRANCH_1}}"]
    Spine --> P2["[Primary] {{PRIMARY_BRANCH_2}}"]
    Spine --> S1["[Secondary] {{SECONDARY_BRANCH_1}}"]
    P1 --> G1["Grounding: {{GROUNDING_MECHANIC_1}}"]
```

## 2. Branch Progress

| Branch | Tier | Status | Grounding Layer Covered | Last Checked |
| :--- | :--- | :--- | :--- | :--- |
| {{PRIMARY_BRANCH_1}} | Primary | `[PENDING]` | No | - |
| {{PRIMARY_BRANCH_2}} | Primary | `[PENDING]` | No | - |
| {{SECONDARY_BRANCH_1}} | Secondary | `[PENDING]` | No | - |

## 3. Things I Don't Know (Active Gaps)

- [ ] {{INITIAL_GAP_OR_NONE}}

## 4. Branch Teaching Notes, Socratic Probes & Verification Log

### {{PRIMARY_BRANCH_1}}
- **Constraint -> Trade-off -> Why It Survived:** {{MECHANISM_SUMMARY_OR_NOT_TAUGHT_YET}}
- **Design Classification:** {{FORCED_OR_FROZEN_ACCIDENT_OR_SERENDIPITOUS_OR_CONVERGENT}}
- **1-to-1 Analogy & Break Boundary:** {{ANALOGY_AND_BREAK_POINT}}
- **Grounding Layer Trace:** {{GROUNDING_TRACE}}
- **Socratic Probes:**
  - {{PROBE_AND_LEARNER_RESPONSE_OR_NONE}}
- **Feynman Check Result:** Not yet attempted.
