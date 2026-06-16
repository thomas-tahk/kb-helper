# KB Helper — Accessibility Pass (Iteration 1)

- **Date:** 2026-06-16
- **Status:** Approved to build. This spec is the reference point we'll use later to judge where we went right / wrong.
- **File touched:** `index.html` (single self-contained page — no build, no network, no backend).

## Why we're doing this

Two motivations converged:

1. **Accessibility is a core reason this tool exists.** A teammate is partially blind, relies heavily on their own text-to-speech / screen reader, and struggles with anything that isn't keyboard-friendly. The tool should help — both by producing articles their screen reader handles well, and by being usable by them.
2. **The old "checks" were partly fabricated.** The retired-term and internal-jargon lists were invented placeholders. Any "is this the right wording for *our* org" list needs team-wide curation, which is exactly the maintenance burden we want to avoid. Editorial judgment is a **human** artifact the lead hands down to editors (ideally sourced from the team's existing KB-writing standard) — the tool should not pretend to own it.

## Decisions locked

1. **Drop the org-vocabulary checks** (`bannedTerms`, `jargonTerms`) and their config. No curation, no team burden.
2. **Keep only universal, zero-maintenance checks** — things that are objectively true at any org.
3. **No built-in narrator / read-aloud.** The teammate uses their own assistive tech, so we optimize content semantics + app accessibility to work *with* it rather than compete (confirmed 2026-06-16).
4. **Unchanged hard constraints:** one self-contained file, zero network requests, no backend/accounts; humans do all copy/paste to & from ServiceNow.

## Scope

### A. Content checks — make articles screen-reader/TTS-friendly (zero curation)

**Keep (already present):**
- Fake bold "heading" → real heading (auto-fix). *Screen readers navigate by real headings.*
- Skipped heading levels (flag).
- Missing/empty image `alt` (flag). *TTS reads alt text aloud.*
- Pasted-from-Word cruft removal — inline styles, `Mso*` classes, `<font>` tags, empty `<span>` (auto-fix).
- ServiceNow font/size compliance — Arial / Arial Black only; the confirmed allowed pt sizes (auto-fix). *Real, user-confirmed editor limits.*
- "Links to verify" (flag) — a browser-only tool can't follow links.
- Internal-link heuristic on customer-facing articles (flag) — generic patterns only (`sharepoint`, `intranet`, …); not org vocabulary, ~no upkeep.

**Add:**
- **Empty headings** (flag) — a heading element with no text.
- **Non-descriptive link text** (flag) — "click here", "read more", "here", "this", or a bare URL used as the link text. *Screen-reader users pull links out of context; "click here" is useless in that list.* Fully objective, applies to all audiences.

**Remove:**
- Outdated-term check + `bannedTerms`.
- Internal-jargon check + `jargonTerms`.
- The sample article is updated to drop the invented terms and to demonstrate the new link-text check.

### B. The app itself — operable with their assistive tech

- **Inline role picker** instead of a pop-up modal (no focus to trap; simpler keyboard story).
- **`role="status"` / `aria-live` region** that announces results when checks run (e.g. "Checks complete: 4 fixed, 3 need your attention") instead of silently changing the DOM.
- **Real labels** on the paste box, the cleaned-HTML source box, and the notes box; **group labels + `aria-pressed`** on the preview toggle and the Editing/Reviewing toggle.
- **Visible focus outlines** (`:focus-visible`), a **skip-to-content** link, a focusable `<main>`, and **correct heading order** (panel headings become `<h3>`; no skipped levels).
- **Focus management:** after choosing a role, move focus to the chosen view's heading.
- **Reading view** stays clean, high-contrast, semantic — minor readability bump (line length, link contrast).

## Non-goals (this pass)

Read-aloud/TTS engine of our own; ServiceNow integration; any org-vocabulary curation; accounts/backend; automated link-following.

## How we'll judge it (acceptance criteria)

- **Keyboard-only:** Tab reaches every control; skip link works; focus is visible throughout; picking a role lands focus inside the chosen view.
- **Screen reader:** running checks is announced; every input has an accessible name; heading levels don't skip.
- **Checks:** the sample article triggers fake-heading, Word cruft, font/size, missing alt, **bad link text**, links-to-verify — and **no vocabulary findings remain**.
- **Still self-contained:** no JS console errors; works double-clicked offline.

## Risks / open questions

- `contenteditable` + screen readers can be quirky; `role="textbox"` + `aria-label` mitigates — revisit if the teammate reports trouble.
- This is a best-effort pass at the WCAG basics that matter most here, **not a formal audit**. Real validation = the teammate trying it with their own AT. Capture their feedback against this spec.
