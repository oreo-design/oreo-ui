---
name: oreo-figma-component-audit
description: >-
  Read-only audit of an Oreo UI Figma component page, master/variant set or docs section:
  variant axes and property naming, variable and token binding (local Theme vs remote library),
  Auto Layout, docs-section template conformance, duplicate or leftover masters, interaction-state
  coverage, and Figma-vs-code parity. Use when the user gives a figma.com/design link into the Oreo
  library (file 9DedWc3BMXrLdlN44jBIFz or IkbhK3tTt9Hj64nzeR8aVK, including their branches) and asks
  to audit, review, check or sanity-check it — 审计 / 审一遍 / 审一下这个组件 / 走查 / 检查这个说明页 /
  看看变量绑没绑 / 对一下代码 / 这页有没有问题 / 蓝点页审计 / audit this component /
  review this Figma page / check the variable bindings / does Figma match the code / library health.
  An audit never writes to Figma; applying fixes needs separate user approval.
---

# Oreo Figma Component Audit

An audit answers one question: **does this page hold up as a library deliverable, and does it agree
with the code?** It is a read-only review. Finding a problem does not authorize fixing it.

The rule list is [references/audit-checklist.md](references/audit-checklist.md) — the single
maintained checklist. Read it before every audit and append new rules there instead of starting a
competing list. How to read Figma without drawing wrong conclusions is in
[references/mcp-pitfalls.md](references/mcp-pitfalls.md); read it before the first `use_figma` call.

## Hard rules

1. **Read-only.** No setters, no `createX`, no `appendChild`, no page switching, no library publish.
   `use_figma` is allowed, but only to run scripts that read and `return`. If an audit turns up
   something you want to fix, list it and stop — the user decides. Once they say go, the write pass
   is governed by `oreo-figma-linear-sync` (change log before, Linear comment after).
2. **Evidence or silence.** Every finding carries a node id you actually read, or a screenshot you
   actually looked at. "Probably", "looks like" and "typically" are not evidence. An extreme
   conclusion ("nothing is bound", "there are no masters on this page") is wrong far more often than
   it is right — re-read two or three nodes raw before writing it down.
3. **The file is the authority, not this skill.** The library's own
   **📖 Contribution Workflow** page (`4568:45` in the Pro file) owns the review output format and
   the 检查维度 state list. Read it live at the start of every audit; if it has moved on, follow it
   and update the checklist here.
4. **Don't widen the scope.** Audit the pages the user named. Note a neighbouring problem in one
   line; do not audit the whole library because one page was bad.
5. **Separate observation from cause from hypothesis.** A naming mismatch is an observation. "This
   is why hover looks wrong in dark mode" is a claim that needs the variable's modes read.

## Workflow

### 1. Resolve the target

Parse the URL: `figma.com/design/:fileKey/…?node-id=4006-6` → nodeId `4006:6` (dashes become
colons). A `…/design/:fileKey/branch/:branchKey/…` URL means **`branchKey` is the fileKey** for MCP.

Then `create_session` with that fileKey and a one-line task description — required before any other
file tool, read-only work included. Reuse the returned UUID as `sessionId` for the rest of the audit.

### 2. Map the structure

`get_metadata` on the page or section. You are building a table of: page name (strip `❖`, `↪`, 🔵,
🚧 and `@signatures`), docs section, masters hosted on the page, and variant counts.

`get_metadata` serializes COMPONENT as `symbol` and **COMPONENT_SET as a plain `frame`** — never
conclude "no masters here" from tag names. Details in
[references/mcp-pitfalls.md](references/mcp-pitfalls.md).

### 3. Look at it

`get_screenshot` on the docs section and on each variant set. Then actually read the images: variant
grids expose missing states, washed-out fills and detached copies faster than any property dump.
Screenshot the `↪ Design` sub-page too — that is where unrelated masters pile up.

### 4. Read the properties

- `get_variable_defs` gives the variable name→value map in use under a node. It tells you *which*
  variables appear, not whether a given paint is bound or where the variable lives.
- For binding provenance, run a read-only `use_figma` script that walks the tree and, per paint,
  resolves `paint.boundVariables?.color?.id ?? node.boundVariables?.fills?.[i]?.id`, then reads each
  variable's `variableCollectionId` and `remote`. Raw values, remote-library copies and
  semantically wrong bindings all come out of this one pass. Reading the wrong field returns
  `undefined` silently and makes a fully bound component look unbound.
- `componentPropertyDefinitions` belongs on the parent COMPONENT_SET. Reading it on a variant child
  has thrown before and did not throw when checked on 2026-11-29 — guard it either way, because a
  throw rolls back the whole script and costs you the entire read.
- `get_design_context` is the fallback when `get_metadata` times out on a large frame.

### 5. Compare with the code

Find the real counterpart in this repo — `src/components/<name>`, its `*.variants.ts`, its docs route
— and the nearest same-role peer when there is no same-named component. Render it: the headless
setup is in the `oreo-ui-headless-verify-setup` memory (dev server on 5199), light and dark both, and
read computed styles rather than eyeballing the screenshot. Figma's variant axes vs the code's props,
and Figma's geometry vs computed style, are two separate findings — keep them apart.

A missing component is a finding, not a blocker: say which existing pattern is the starting point.

### 6. Write it up

Group by severity, then by page, with a cross-page **systemic** group first for anything that repeats
across pages (mixed remote variables, missing focus states, template residue). Each finding is a row:

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| S1 | what is wrong now, concretely (axis names, variable names, numbers copied as-is) | node ids, screenshot paths | who it breaks and when | P1 | the end state, not "fix it" |

- `P0` blocks or needs a decision before anything else moves. `P1` must change. `P2` is optional
  polish. Prefix systemic rows `S`, per-component rows with the component's initial (`M1`, `A3`…).
- Close with **需要设计师决定的事项** — the questions an audit cannot answer, numbered — and
  **证据与验证限制**: what you did not read (prototype interactions, Smart Animate, other modes,
  narrow screens, non-Oreo themes). An unlisted gap reads as a verified pass.
- Archive it under `docs/references/records/<date>-figma-<scope>-audit.md` with source URL, date,
  code baseline SHA and adoption status, and link it from `docs/references/README.md` per this repo's
  research-continuity rule. Evidence goes in `docs/references/evidence/<scope>-<date>/` with
  `figma/` and `code/` subfolders.
- A conclusion the user later corrects gets amended in place with the reason, not quietly deleted.

### 7. Hand off

Report severity counts, the P0 decisions, and the archive path. The audit itself is read-only, so
nothing goes to Linear yet. If the user then asks for fixes, run `oreo-figma-linear-sync`: keep a
change log while editing, and comment the result on the component's Linear issue afterwards —
findings you only *proposed* never go in that comment.
