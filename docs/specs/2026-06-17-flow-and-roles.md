# KB Helper — Flow & Roles polish (Iteration 3)

- **Date:** 2026-06-17
- **Status:** Approved to build. Reference point for later review.
- **File touched:** `index.html`.

## Why
Team-testing feedback on the live tool (district network reach confirmed):
1. The editor's entry flow isn't obvious — it auto-loads a sample article, so a first-time user lands in a pre-filled two-column screen with no clear starting action.
2. The Editing/Reviewing toggle implies people freely switch roles. The intended model is role-based: editors edit, the reviewer reviews. (Editors already never see the toggle — only a code-holder does — but the toggle muddies the model.)
3. The reviewer gate is labeled "team lead." The lead isn't the only potential reviewer, so the label is wrong.

## Changes

### 1. Obvious entry flow (editor + reviewer, for consistency)
- **Stop auto-loading the sample.** Both inputs start empty.
- Editor working surface (`#edWork`) and reviewer paste box (`#rvInput`) show a **placeholder hint** when empty (via `:empty::before`).
- Add a **"Try it with a sample article"** button on each side — the sample becomes opt-in, not the confusing default.
- Add a one-line lead instruction under each mode heading.
- Findings/auto/fix panels show short empty-state hints until the user loads/checks something.

### 2. Role separation — remove the persistent toggle
- Remove the header **Editing/Reviewing** toggle (and its JS/CSS).
- Each person picks a role once (remembered). A low-key footer **"Switch role"** link re-opens the picker for the rare change; the reviewer unlock is remembered, so re-picking Reviewer does **not** re-prompt for the code.
- Editors still never get a toggle; they're effectively editor-only.

### 3. Rename "team lead" → "reviewer"
- Picker hint: "Reviewer code: `lead`" (was "Prototype code" / "team lead").
- Unlock prompt: "Enter the reviewer code:".
- Footer link: replace "I'm the team lead" with the picker-driven flow; the unlock entry point is choosing **Reviewer** in the picker.
- The code value stays `lead` (unchanged); only the labels change.

## Non-goals
No new checks; no change to the cleaning/analysis engine; no change to reviewer fix-list logic.

## Acceptance criteria
- Entering the editor shows an empty state (no sample auto-loaded); "Try sample" loads + checks it.
- No Editing/Reviewing toggle in the header; "Switch role" re-opens the picker; a remembered reviewer is not re-prompted for the code.
- No "team lead" text anywhere; the gate reads "Reviewer code."
- App stays keyboard/screen-reader operable; no JS console errors; works offline.

## Risks / open
- Empty-on-load is less flashy than auto-sample, but clearer; the sample button preserves the quick demo.

---

## Update (2026-06-17, same day): reviewer code dropped

Follow-up feedback: the reviewer code added friction without protection (it's client-side, visible in source — never a real secret), and picking "I review and approve articles" is already a deliberate choice, so it prevents no accident a plain button wouldn't. **Removed the code entirely:** the Reviewer option enters reviewer mode directly (no prompt, no hint); removed `REVIEWER_CODE`, `tryUnlock()`, `unlocked()`, and the `kbh.unlocked` flag. Switching stays via the footer "Switch role". Also strengthened the empty-state placeholders (dashed border + tint on the empty editable areas) so they read clearly as placeholders, not pre-filled content.
