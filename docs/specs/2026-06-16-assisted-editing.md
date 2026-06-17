# KB Helper — Assisted Editing (Iteration 2)

- **Date:** 2026-06-16
- **Status:** Approved to build. Reference point for later review.
- **File touched:** `index.html` (single self-contained page — no build, no network, no backend).

## Why

The editor flow is meant to be: **one trip out of ServiceNow, one copy back.**

1. Paste the article's source HTML from ServiceNow.
2. Run checks.
3. Make manual edits (currently a clumsy loop: edit raw HTML → re-run → repeat).
4. Copy the HTML back into ServiceNow.

Today, step 3's only editing surface is the raw-HTML box, so fixing a flagged item means hand-editing HTML and re-running — friction that pushes people back toward editing in ServiceNow. The principle we agreed on:

> **Substance is the human's job. Formatting, presentation, and mechanical writing cleanup are the tool's job** — so people don't waste time or make awkward choices on those.

## Decisions locked

1. The cleaned article becomes a **single editable working surface**; checks **re-run live** as you edit; flagged items are fixed **in place**. You copy back to ServiceNow **once, at the end**.
2. **Maximize auto-fix** for deterministic formatting/presentation; **assist** (one input, in-tool) where the tool needs one piece of human input; **flag** only true judgment calls.
3. **Honest ceiling:** an offline single-file tool cannot do real grammar/spell-check (needs a language model / network we don't have). It does *mechanical* writing cleanup only (extra spaces, spaces before punctuation, empty paragraphs). True grammar/spelling stays with the human (or a future networked feature).
4. Unchanged constraints: one self-contained file, zero network, no backend; humans copy/paste to & from ServiceNow.

## The three tiers (how every check is treated)

- **Auto** — fixed silently on load: Word cruft, disallowed fonts/sizes, fake-heading→real heading, empty tags, and **mechanical spacing/punctuation tidy**.
- **Assisted** — tool detects + fixes with one inline input: **missing alt text** (type a description), **non-descriptive link text** (rewrite it). Applied right in the findings panel; the item disappears when resolved.
- **Judgment** — tool detects, human decides, no auto-fix: links to verify, heading-level nesting, empty heading, internal-only links.

## Scope

### Editor (rewritten)
- Paste source → **"Clean & load into editor"** applies all auto-fixes and loads the result into an **editable rendered surface** (`contenteditable`).
- **Live re-check** (debounced) on every edit; the "needs attention" list shrinks as you fix things.
- **Inline assisted fixes** for alt text and link text (input + Apply, mutates the live article, re-checks).
- **Auto-fixed summary** (what the tool changed on load) + **Needs your attention** (the live flags with inline fixes).
- **Copy cleaned HTML for ServiceNow** (one button) + collapsible **HTML source** and **View what changed** (live diff vs. the pasted original).
- Removes the old 3-way preview toggle / iframe (the editable surface *is* the reading view).

### Safety
- `clean()` now also strips `<script>/<style>/iframe/object/embed`, `on*` handlers, and `javascript:` URLs before the cleaned HTML is injected into the page — needed because the editable surface lives in the main document, not a sandboxed iframe.

### Reviewer
- Unchanged UX. Automatically benefits from the new checks (shared engine) — more mechanical issues pre-found, so the lead's attention goes to substance.

## Non-goals (this pass)
Real grammar/spell-check; ServiceNow integration; org-vocabulary curation; tables/fake-bullet-list restructuring (candidate for a later pass); accounts/backend.

## Acceptance criteria
- Editor: load applies auto-fixes; fixing alt/link-text inline removes the item live without a manual re-run; copy yields cleaned HTML.
- No vocabulary findings; new spacing/punctuation auto-fix appears for messy input.
- `clean()` removes a script / `onerror` from pasted HTML (safety).
- App stays keyboard/screen-reader operable (labels, status, focus) from iteration 1.
- No JS console errors; works double-clicked offline.

## Risks / open
- `contenteditable` can introduce stray `<div>`/`<br>` on Enter; `clean()` on copy mitigates but won't catch everything — acceptable for iteration-zero, revisit if it bites.
- Mechanical tidy is intentionally conservative (no "space after period" rule — too risky around URLs/decimals/abbreviations).
- Real validation = the team editing a real article end to end.
