# Visual Knowledge Tree & Comparison Guide

Build an interactive HTML visual map (`visual-tree.html`) and a Markdown Mermaid fallback inside `./feynman/topics/<slug>/tree-progress.md`. All authoring rules for the bundled visual kit are self-contained below; do NOT read `kit/*.mjs` or `kit/*.css` source files.

## 0. Unlock & Non-Destructive Merge Rules

1. **Spoiler Guard Check:** Confirm `./feynman/topics/<slug>/01-my-design.md` exists before unlocking `00-reference-bundle.md` (unless the user explicitly overrode Stage 2 with `[USER-SKIPPED]` / `[AUTO-SELECTED]`). If `01-my-design.md` is absent and no explicit override was requested, do NOT read or reveal `00-reference-bundle.md`—explain the Spoiler Guard and route to **Stage 2** (`references/1-first-principles.md`).
2. **Merge `tree-progress.md` in Place:**
   - If `./feynman/topics/<slug>/tree-progress.md` does NOT exist, create it from `assets/tree-progress.tpl.md` and replace every `{{...}}` placeholder.
   - If `./feynman/topics/<slug>/tree-progress.md` ALREADY exists (e.g., created at Scope Lock or Stage 2), **update it in place**—NEVER overwrite or erase existing `§0 Domain Profile & Prerequisites`, `Deferred Tracks`, `Gate Overrides`, `[PREREQ]` rows, completed branch statuses, `Things I Don't Know`, or `§4 Branch Teaching Notes`.
   - Set `Current Stage: Teaching` once the canonical branches and Mermaid fallback are populated (even if Node.js is unavailable and HTML rendering is skipped, so subsequent `/feynman <topic>` runs advance cleanly to Stage 4 instead of looping).
   - Leave **zero** unresolved `{{...}}` placeholders anywhere in `tree-progress.md`.

## 1. Required Views in `visual-tree.src.html`

Include three focused sections inside `<main>`:
1. **Knowledge Tree Hierarchy:** Root (Problem) -> Spine (Core Philosophy) -> **Primary Branches** vs. **Secondary Branches** -> Leaves (Concrete Mechanisms). Distinguish Primary vs. Secondary and `[PENDING]` / `[IN_PROGRESS]` / `[DONE]` using both status chips/shapes and color (never color alone).
2. **Design Comparison (`01-my-design.md` vs. `00-reference-bundle.md`):** Side-by-side `<div class="ve-table"><table>` comparing where the learner's first-principles design matched, diverged, or missed a constraint, with status chips (`<span class="chip ok|warn|risk">`).
3. **Grounding Layer Flow:** A `<ve-flow>` or `<pre class="mermaid" aria-label="...">` tracing high-level components down to their real substrate (OS/kernel primitives for systems topics, memory/disk layout & I/O cost for storage/algorithms, or operational signals/feedback loops for methodology/multi-service topics) with short action verbs on edges.

## 2. Visual Kit HTML Contract & Skeleton

Start `visual-tree.src.html` from this exact kit structure (`render.mjs` inlines fonts, CSS, SVG defs, and JS at `<link data-ve-kit>`):

```html
<!doctype html>
<html lang="en" data-register="blueprint">
<head>
<title>Topic Name — Visual Knowledge Tree</title>
<link rel="stylesheet" href="kit.css" data-ve-kit>
<style>/* optional page-specific overrides using kit tokens only */</style>
</head>
<body><main>
  <header>
    <p class="eyebrow">Feynman Knowledge Tree</p>
    <h1>Topic Name</h1>
    <p class="lead">One-sentence core design bet. <b>One key insight.</b></p>
    <p class="meta">Scope · Constraint Axis · Grounding Substrate</p>
  </header>
  <section id="tree">
    <div class="sec-head"><p class="ve-label caps">Hierarchy</p><h2>Knowledge Tree</h2></div>
    <figure id="fig-tree">
      <div class="frame">
        <pre class="mermaid" aria-label="Knowledge tree from root problem to primary and secondary branches">
flowchart TD
    Root["Root Problem"] --> Spine["Core Philosophy"]
        </pre>
      </div>
      <figcaption><span class="fig-n"></span>One-sentence claim summarizing the hierarchy.</figcaption>
    </figure>
  </section>
  <section id="compare">
    <div class="sec-head"><p class="ve-label caps">Comparison</p><h2>First-Principles Design vs. Canonical Architecture</h2></div>
    <div class="ve-table"><table>...</table></div>
  </section>
  <section id="grounding">
    <div class="sec-head"><p class="ve-label caps">Substrate</p><h2>Grounding Layer Flow</h2></div>
    <figure id="fig-grounding">
      <ve-flow label="One-sentence screen-reader description of the grounding flow">
        <ve-node id="top" at="1 1" key>Entry Point</ve-node>
        <ve-node id="mid" at="2 1" sub="interface">Boundary</ve-node>
        <ve-node id="low" at="3 1" shape="db">Substrate</ve-node>
        <ve-edge from="top" to="mid" label="invokes"/>
        <ve-edge from="mid" to="low" label="writes" hot/>
      </ve-flow>
      <figcaption><span class="fig-n"></span>One-sentence claim summarizing the grounding path.</figcaption>
    </figure>
  </section>
  <section class="sources" aria-label="Sources"><p class="ve-label caps">Sources</p><p>Primary source citations</p></section>
</main></body>
</html>
```

### Kit Components & Style Rules

- **Registers (`data-register`):** Use `blueprint` (architecture, systems, data flows — 24px grid), `instrument` (metrics, status, comparisons — tabular numbers, KPI strip), `paper` (long-form concepts), or `editorial` (narratives).
- **Visual Discipline:** ~90% neutral ground; reserve `var(--accent)` (`key` / `hot` / `.is-key` / `.is-hot`) for the single primary path or key node. Use `<span class="chip ok|warn|risk">` strictly for status chips (`kit.css` defines `.chip.ok`, `.chip.warn`, `.chip.risk`; do NOT use `.chip.info`). No card inside a card; let the kit style plain `<p>`, `<ul>`, and `<pre>` blocks.
- **`<ve-flow>` Grid Diagrams (No Manual Coordinates):**
  - Attributes: `<ve-flow label="...">` (required screen-reader description). Brings its own `.frame`.
  - Nodes: `<ve-node id="a" at="col row" [sub="..."] [shape="db"] [key|new|gone] [data-ref="..."]>Label</ve-node>` (1-indexed `col row`; `shape="db"` is the only non-rectangle shape).
  - Edges: `<ve-edge from="a" to="b" label="verb" [hot|async|new|gone]/>` (keep arrow labels <= 12 chars).
- **Mermaid Diagrams (`<pre class="mermaid" aria-label="...">`):** Compiled offline to inline SVG by `render.mjs`. Always include `aria-label="..."` and wrap in `<div class="frame">` inside `<figure>`.
- **Inline SVG Rules (If Hand-Drawing):**
  - Always set `class="ve-svg"`, `viewBox`, and `aria-label="..."` (or `aria-hidden="true"` for decoration).
  - Keep >= 40 units between boxes, orthogonal paths (`M x y H x V y`), labels >= 14 units and <= 18 chars per line (`<tspan>` for line 2), and <= 12 nodes per diagram.
  - Draw edges (`.ve-e`) before nodes (`.ve-n`); style text with kit classes (`.ve-el`, `.ve-tag`, `.ve-bnd-t`) so SVG text never falls back to unstyled black.
- **Tables, KPIs & Data Tags:**
  - Wrap tables in `<div class="ve-table"><table>`; put `class="num"` on numeric cells.
  - Optional data tags (inside `.kpi` or `<figure>`): `<ve-bars unit="ms" max="10" label="..."><ve-bar value="1" hot>hit</ve-bar></ve-bars>`, `<ve-waffle value="94" note="6 misses" label="..."></ve-waffle>`, `<ve-stack unit="k" label="..."><ve-bar value="94">A</ve-bar></ve-stack>`.
  - Link prose terms to diagram parts with matching `data-ref="id"` (`<span class="ve-ref" data-ref="id" tabindex="0">`).
  - For 4+ sections, optionally add `<nav class="ve-toc" aria-label="Sections"><div><a href="#tree">Tree</a>...</div><span class="pos"></span></nav>` before `<main>`.

## 3. Rendering & Validation Loop

1. Run from the workspace root (where `<skill-root>` is the directory containing this skill's `SKILL.md`):
   ```sh
   node "<skill-root>/assets/visual-kit/kit/render.mjs" "./feynman/topics/<slug>/visual-tree.src.html"
   ```
   *(Pass `--no-check` only if headless browser inspection is unavailable in the environment and causes a tooling error.)*
2. Inspect output for any `✗` errors (unclosed tags, missing `<link data-ve-kit>`, invalid `data-register`, missing `aria-label` on `<pre class="mermaid">` or `<svg>`, invalid `<ve-flow>`/`<ve-bar>` attributes, uncaptioned figures). Fix `visual-tree.src.html` and re-run until clean.
3. Verify `./feynman/topics/<slug>/visual-tree.html` was generated cleanly.

## 4. Mandatory Mermaid Fallback

Always write or update the equivalent `mermaid` flowchart in `./feynman/topics/<slug>/tree-progress.md` (§1) so the learner can inspect the full tree directly in the IDE even if Node.js is unavailable or HTML cannot be opened.
