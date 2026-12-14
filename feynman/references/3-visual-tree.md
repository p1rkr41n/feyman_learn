# Visual Knowledge Tree & Comparison Guide

Build an interactive HTML visual map (`visual-tree.html`) and a Markdown Mermaid fallback inside `./feynman/topics/<slug>/tree-progress.md`.

## 1. Required Views in `visual-tree.src.html`

Read `assets/visual-kit/references/style-guide.md`, `assets/visual-kit/references/kit.md`, and `assets/visual-kit/references/diagrams.md` before authoring HTML. Do NOT read `kit/*.mjs` or `kit/*.css` source files.

Include three focused sections in `<main>`:
1. **Knowledge Tree Hierarchy:** Root (Problem) -> Spine (Core Philosophy) -> **Primary Branches** vs. **Secondary Branches** -> Leaves (Concrete Mechanisms). Use shape/pattern + color to distinguish Primary vs. Secondary and `[PENDING]` / `[IN_PROGRESS]` / `[DONE]` states.
2. **Design Comparison (`01-my-design.md` vs. `00-reference-bundle.md`):** Side-by-side table or diagram showing where the learner's first-principles design matched, diverged, or missed a constraint.
3. **OS Interaction Flow:** A `<ve-flow>` or `<pre class="mermaid" aria-label="...">` diagram tracing user-space components down to OS/kernel primitives with action verbs on every edge.

## 2. Rendering `visual-tree.html`

1. Write `./feynman/topics/<slug>/visual-tree.src.html` with `<html data-register="blueprint">` (or `"instrument"`) and `<link rel="stylesheet" href="kit.css" data-ve-kit>` in `<head>`.
2. Keep every `<figure>` paired with a one-sentence `<figcaption>` stating the claim.
3. Render via Node.js from the workspace root (where `<skill-root>` is the directory containing this skill's `SKILL.md`):
   ```sh
   node "<skill-root>/assets/visual-kit/kit/render.mjs" "./feynman/topics/<slug>/visual-tree.src.html"
   ```
4. Fix any `✗` validation errors reported by `render.mjs` with targeted edits to `.src.html` and re-run until clean.

## 3. Mandatory Mermaid Fallback

Always write or update the equivalent `mermaid` flowchart in `./feynman/topics/<slug>/tree-progress.md` so the learner can inspect the full tree directly in the IDE even if Node.js is unavailable or HTML cannot be opened.
