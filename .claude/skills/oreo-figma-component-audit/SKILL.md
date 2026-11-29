---
name: oreo-figma-component-audit
description: >-
  Read-only audit of an Oreo UI Figma component page, master/variant set or docs section:
  variant axes and property naming, variable and token binding (local Theme vs remote library),
  Auto Layout, docs-section template conformance, duplicate or leftover masters, interaction-state
  coverage, and Figma-vs-code parity. Use when the work is on the Oreo library (file
  9DedWc3BMXrLdlN44jBIFz or IkbhK3tTt9Hj64nzeR8aVK, including branches) — a figma.com/design link,
  or a page/component this conversation already opened, or just a component name — and the user asks
  to audit, review, check or sanity-check it: 审计 / 审一遍 / 审一下这个组件 / 走查 / 检查这个说明页 /
  看看变量绑没绑 / 对一下代码 / 这页有没有问题 / 蓝点页审计 / audit this component /
  audit the Message component / review this Figma page / does Figma match the code / library health.
  Read-only: it never writes to Figma. NOT for writing to Figma (renaming, rebinding, adding
  variants, publishing — that is oreo-figma-linear-sync), not for code↔design transfer
  (figma-export / figma-restore), and not for reviewing code or a diff (review-animations,
  /code-review).
---

# Oreo Figma Component Audit

An audit answers one question: **does this page hold up as a library deliverable, and does it agree
with the code?** It is a read-only review. Finding a problem does not authorize fixing it.

The rule list is [references/audit-checklist.md](references/audit-checklist.md) — the single
maintained checklist. Read it before every audit and append new rules there instead of starting a
competing list. How to read Figma without drawing wrong conclusions is in
[references/mcp-pitfalls.md](references/mcp-pitfalls.md); read it before the first `use_figma` call.

## Hard rules

1. **Read-only.** No setters, no `createX`, no `appendChild`, no page switching. Don't publish the
   library either — that is a UI action, not an API one, so no script will stop you.
   `use_figma` is allowed, but only to run scripts that read and `return`. If an audit turns up
   something you want to fix, list it and stop — the user decides. Once they say go, the write pass
   is governed by `oreo-figma-linear-sync` (change log before, Linear comment after).
2. **Evidence or silence.** Every finding carries a node id you actually read, or a screenshot you
   actually looked at. "Probably", "looks like" and "typically" are not evidence. An extreme
   conclusion ("nothing is bound", "there are no masters on this page") is wrong far more often than
   it is right — re-read two or three nodes raw before writing it down.
3. **The file is the authority, not this skill.** The library's own **📖 Contribution Workflow** page
   owns the review output format and the 检查维度 state list. Find it by page name and read it live at
   the start of every audit (`4568:45` is its id on the Pro file's main branch only — on the Explore
   file or a branch, resolve it by name). If it has moved on, follow it and update the checklist here;
   if the file has no such page, say so in the evidence limits and fall back to the checklist.
4. **Don't widen the scope.** Audit the pages the user named. A component name or a single section
   link means that page plus its `↪ Design` sub-page — ask before extending to sibling pages. Note a
   neighbouring problem in one line; do not audit the whole library because one page was bad.
5. **Separate observation from cause from hypothesis.** A naming mismatch is an observation. "This
   is why hover looks wrong in dark mode" is a claim that needs the variable's modes read.

## Workflow

### 1. Resolve the target, then find its page

Parse the URL: `figma.com/design/:fileKey/…?node-id=4006-6` → nodeId `4006:6` (dashes become
colons). A `…/design/:fileKey/branch/:branchKey/…` URL means **`branchKey` is the fileKey** for MCP.

`create_session` with that fileKey and a one-line task description — required before any other file
tool, read-only work included. Reuse the returned UUID as `sessionId` for the rest of the audit.

A link usually points at a **section**, not the page. Half the checklist (page naming and 🔵/🚧
markers, stray top-level instances, the `↪ Design` sub-page, empty pages) lives on the PAGE node, so
resolve it first: in a read-only `use_figma` script, `getNodeByIdAsync(nodeId)` then walk `.parent`
until `type === 'PAGE'`, and keep the **raw page name** (the markers are in the name). Then scan
`figma.root.children` for the matching `↪ …` sibling page. Given only a component name, find the
`❖ <name>` page the same way.

### 2. Map the structure

`get_metadata` on the page and the section. Build the scope table you will print in the report:
page name (and the name stripped of `❖`, `↪`, 🔵, 🚧 and `@signatures`), page id, docs section id,
masters hosted on the page with variant counts, and the code counterpart.

`get_metadata` serializes COMPONENT as `symbol` and **COMPONENT_SET as a plain `frame`** — never
conclude "no masters here" from tag names. Details in
[references/mcp-pitfalls.md](references/mcp-pitfalls.md).

### 3. Look at it

`get_screenshot` on the docs section, on each variant set, and on the `↪ Design` sub-page — that is
where unrelated masters pile up.

By default the tool returns a **short-lived URL plus curl instructions, not an image**, and
`maxDimension` defaults to 1024 — which clamps a 1261-wide docs section and a dense variant grid into
unreadable mush. So: raise `maxDimension` for anything you need to inspect, curl the URL into the
evidence folder (`figma/<what>.png`), and open the saved file. Hard rule 2 says a screenshot you
actually looked at; a URL you never fetched is not one.

The response reports both the rendered size and the node's `original_width`/`original_height` — note
that export condition in the evidence table right then, because reconstructing it later is guesswork.

Then actually read the images: variant grids expose missing states, washed-out fills and detached
copies faster than any property dump.

### 4. Read the properties

- `get_variable_defs` gives the variable name→value map in use under a node. It tells you *which*
  variables appear, not whether a given paint is bound or where the variable lives.
- For binding provenance, run the read-only script in
  [references/mcp-pitfalls.md](references/mcp-pitfalls.md): per paint it resolves
  `paint.boundVariables?.color?.id ?? node.boundVariables?.fills?.[i]?.id`, then reads each
  variable's collection, `remote` flag and `valuesByMode`. Raw values, remote-library copies,
  semantically wrong bindings and per-mode values all come out of that one pass. Reading the wrong
  field returns `undefined` silently and makes a fully bound component look unbound.
- `componentPropertyDefinitions` belongs on the parent COMPONENT_SET. Reading it on a variant child
  has thrown before and did not throw when checked on 2026-11-29 — guard it either way, because a
  throw rolls back the whole script and costs you the entire read.
- Findings on nested instances need instance-path ids (`I4927:1334;4925:1264`), which a `findAll`
  over the master never produces. See the pitfalls file for how to get them.
- When `get_metadata` times out on a large frame, drill down: `get_metadata` for node ids, then query
  the smaller nodes by id. `get_design_context` is *not* the lighter option — it returns reference
  code, asset URLs and a screenshot, and it requires loading the `/figma-design-to-code` skill first.
  An audit rarely needs it.

### 5. Compare with the code

Find the counterpart through `src/lib/catalog.ts` — it maps slug → title, `views`, `related`,
`families`, and the docs route *is* the slug. Component directories do not always match Figma page
names, and some peers live inside a pattern rather than in `src/components/<name>` (Follow-up's
nearest peer was `TaskClarification` inside `agent-task-queue`), so when there is no same-named
entry, search the pattern implementations by role. `src/lib/component-rules.ts` defines the four rule
parts the library audits against (`atomic` / `states` / `copy` / `layout`) — check the component's
entry there against the docs section, since the layout part is the one that gets skipped.

Record the code baseline (`git rev-parse --short HEAD` plus the branch) before rendering, then render
it. The headless setup is in the `oreo-ui-headless-verify-setup` memory at
`~/.claude/projects/-Users-ziye-Documents-Project-Research-oreo-ui/memory/` (it is not loaded
automatically in a worktree): this repo has no local Playwright, so import
`/Users/ziye/.npm/_npx/e41f203b7505f1fb/node_modules/playwright/index.mjs`, and start the dev server
with `--strictPort` — 5199 is the `launch.json` port but it is often another worktree's server, and
borrowing it renders the wrong code, so switch ports instead. Light and dark both, and read computed
styles into `code/computed-styles.json` rather than eyeballing the screenshot.

Figma's variant axes vs the code's props, and Figma's geometry vs computed style, are two separate
findings — keep them apart. A missing component is a finding, not a blocker: say which existing
pattern is the starting point.

### 6. Write it up

Archive it as `docs/references/records/<YYYY-MM-DD>-figma-<scope>-audit.md`, following the sections in
[docs/references/TEMPLATE.md](../../../docs/references/TEMPLATE.md) (header facts: 原分析日期, 原始来源
URL, 作者／产品, 分类, plus the code baseline SHA — then 实际看到了什么 / 实现方式 / 对 Oreo UI 的启发 /
采用状态 / 证据与验证限制 / 后续修订). Evidence goes in
`docs/references/evidence/<scope>-<YYYYMMDD>/` with `figma/` and `code/` subfolders — and
`figma-after/` if the user later approves fixes. Then register it in **both** places:
`docs/references/README.md` (the 从这里找 list *and* the matching 按主题检索 table) and
`docs/references/catalog.json`.

The findings themselves go under 问题清单, grouped by severity, with a cross-page **systemic** group
first for anything that repeats across pages (mixed remote variables, missing focus states, template
residue). Give each group a 范围 and a 验证方式 line. Each finding is a row:

| # | 问题 | 证据 | 影响 | 优先级 | 建议最终态 |
| --- | --- | --- | --- | --- | --- |
| S1 | what is wrong now, concretely (axis names, variable names, numbers copied as-is) | node ids, screenshot paths | who it breaks and when | P1 | the end state, not "fix it" |

- `P0` blocks or needs a decision before anything else moves. `P1` must change. `P2` is optional
  polish.
- Number systemic rows `S1…`; number per-page rows with a prefix of **two or more letters** from the
  page name (`MSG1`, `MA3`, `FUP2`). Single letters collide with this checklist's rule groups A–I —
  a report that says "A5" is then ambiguous. Cite rules as "规则 D2".
- Close with **需要设计师决定的事项** — the questions an audit cannot answer, numbered — and
  **证据与验证限制**: what you did not read (prototype interactions and Smart Animate, other variable
  modes, narrow screens, keyboard, reduced motion, non-Oreo themes). An unlisted gap reads as a
  verified pass. Add the evidence file table (`文件 | 内容 | 条件`) with each file's export condition.
- When the audit covers interaction families rather than pure structure, also fill the six-lens
  coverage table from `ui-consistency-review`'s `references/review-contract.md`
  (entry behavior / loading / empty / actions / titled scroll surfaces / icons and color, each
  `checked` · `mismatch` · `unverified` · `N/A`).
- A conclusion the user later corrects gets amended in 后续修订 with the reason, not quietly deleted.

### 7. Hand off

Report severity counts, the P0 decisions, and the archive path. The audit itself is read-only, so
nothing goes to Linear yet. If the user then asks for fixes, run `oreo-figma-linear-sync`: keep a
change log while editing, and comment the result on the component's Linear issue afterwards —
findings you only *proposed* never go in that comment.
