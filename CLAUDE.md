# Working on Oreo UI

This is a motion-heavy design-system reference: Base UI behavior, Tailwind v4 + `tv` styling, Motion springs, tokens as CSS variables. Read the [README](README.md) for the stack and component inventory.

## Design & motion skills

`.claude/skills/` ships [emilkowalski/skills](https://github.com/emilkowalski/skills) — Emil Kowalski's design-engineering and animation skills. They are the house standard for this repo; use them instead of improvising motion values.

Auto-triggering (they load themselves when the work matches):

| Skill | Use for |
| --- | --- |
| `emil-design-eng` | General UI polish, component design, the invisible details |
| `animate` | Building a new animation or transition from scratch |
| `apple-design` | Gesture-driven UI, springs, drag/swipe/sheets, materials, typography |
| `find-animation-opportunities` | "What here should animate?" (and what shouldn't) |
| `improve-animations` | Auditing the codebase's motion and planning fixes |
| `animation-vocabulary` | Naming a motion effect the user described loosely |
| `ask-sonner` | Anything involving Sonner toasts |

Invoke-only (they never trigger on their own — run them by name):

- `/review-animations` — strict review of animation code in a diff. Run this before committing motion changes.
- `/prototype` — build several variants of a UI piece behind a live picker.
- `/pick-ui-library` — choose a dependency from a curated list rather than hand-rolling one.

Upstream updates: `npx skills@latest add emilkowalski/skills`, then copy the refreshed folders into `.claude/skills/`.

Everything else under `.claude/` stays git-ignored; only `skills/` is committed.

## Figma library skills

`oreo-figma-component-audit` is this repo's own skill (not part of the emilkowalski set). It auto-triggers on a Figma link into the Oreo library plus a request to audit, review or check a component page, and it is **read-only** — it never writes to Figma. Its rule list is the single checklist at [.claude/skills/oreo-figma-component-audit/references/audit-checklist.md](.claude/skills/oreo-figma-component-audit/references/audit-checklist.md); append new rules there rather than starting a competing list.

Writing to the Figma library is a separate step the user has to approve, governed by the personal `oreo-figma-linear-sync` skill. It lives alongside `linear-ops` rather than in this repo because it carries tracker-internal IDs and the page-to-issue mapping. Load it before the first write, not after: Figma gives you no diff to read back afterwards, so the change list has to be kept while editing, and it must land in Linear before the work counts as done (the skill defines that gate). The skill owns the comment format and where each comment goes. Without that skill, don't improvise the sync: ask.

## Research continuity

Start reference research from [docs/references/README.md](docs/references/README.md). Keep user-requested analyses in that tracked archive with source URLs, dates, evidence limits and adoption status; link an existing task REVIEW instead of duplicating its authority. Historical suggestions are not automatically current requirements or implemented features.
