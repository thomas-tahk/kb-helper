# KB Helper — Interactive Demo

A single, offline web page that helps the service desk **review and clean up ServiceNow knowledge base articles** before a reviewer approves them for publishing.

> **This is a demo / mockup, not the real tool.** It is meant to be clicked through so the team can react to the idea and the rule list. Some parts are deliberately simulated (and clearly labeled). It never connects to ServiceNow — people do all the copying, pasting, and publishing.

---

## How to open it

Just **double-click `kb-helper-demo.html`**. It opens in any web browser and works with no internet connection — there is nothing to install and nothing to log into.

- Works the same opened from a file or embedded in a Google Site later.
- The yellow **"DEMO — sample data, not connected to ServiceNow"** banner stays at the top so no one mistakes it for the live tool.
- It loads with a sample Wi-Fi article already filled in, so you can try everything immediately.

---

## The idea in one minute

Today, editors hand-clean each KB article and the team lead reads every finished one before approving it. This tool sits **between** those two steps:

1. An **editor** pastes an article, runs the checks, and gets a cleaned version plus a list of what to fix by hand.
2. The **team lead** gets a short, plain-language **cover note** summarizing what was checked and changed — so the review is faster and more consistent.

The tool only *suggests and cleans*. A human still approves and publishes everything.

---

## Guided walkthrough

The page has three tabs across the top. Click through them in order.

### Tab 1 — Check & Clean (the editor's view)

This is where an editor works.

1. **Article HTML** — the box at the top. In real use, an editor opens ServiceNow's editor, switches to its *source code* view, and pastes the article's HTML here. The demo comes pre-filled with a sample.
2. **Article preview** — right below it, the same article shown as readable text instead of code. Use the toggle:
   - **Reading view** — clean, consistent styling (easiest to read).
   - **As authored** — shows the article's *actual* fonts and colors, the way they were set.
3. **Audience** — choose **Customer-facing** or **Internal**. This changes some of the checks (see below). The sample is a customer-facing article.
4. **Run checks** — click it. Findings appear one by one.
5. **Findings** — each card shows a severity (PROBLEM / WARNING / INFO), what was found, *where* it was found, and what the tool did or suggests.
6. **Cleaned article** — the corrected version, shown as a preview. The same Reading / As authored toggle applies, plus an **HTML source** view. **Copy cleaned HTML** copies the corrected code so the editor can paste it back into ServiceNow.
7. **What this tool checks for** — the panel on the right lists every rule in plain English. *This is the panel to react to* — it defines what the tool will and won't do.

**What you should see on the sample (customer-facing):** the tool finds the seeded problems, automatically fixes some, and flags the rest for the editor. Switch **Audience** to **Internal** and re-run: the internal-jargon findings disappear (jargon is fine in internal articles) and nothing else changes.

### Tab 2 — Diff (what changed)

A side-by-side-free, easy-to-skim view of the changes.

- **Readable** (default) — the article's wording with changes marked inline: <span style="color:#b3261e">removed text struck through in red</span>, <span style="color:#1f7a3d">added text in green</span>. Below it, a list of the formatting/structure fixes that don't show up as wording changes (like converting a fake heading or stripping pasted-in formatting).
- **HTML source** — the same comparison at the code level, for anyone who wants it.

### Tab 3 — Cover Note (the reviewer's view)

This is the screen built **for the team lead**.

- Fill in the **article link** and any **editor notes**, then click **Refresh cover note**.
- You get a plain-text summary: title, audience, how many checks ran, how many passed, what was auto-fixed, and what was flagged for a human to decide.
- **Copy cover note** copies it to paste into a ticket, email, or approval note.

---

## What the checks do

**Real checks** — these actually analyze whatever article is in the box:

| Check | What it does |
|-------|--------------|
| Outdated / retired terms | Replaces names from a maintained list (e.g. a retired system or an old building name) with the approved current wording. |
| Real heading tags | Flags short bold lines used as fake headings and converts them to proper headings. Also flags skipped heading levels. |
| Pasted-from-Word formatting | Strips the invisible junk that comes from pasting out of Word or other apps. |
| Fonts & sizes within editor limits | Flags fonts and sizes the ServiceNow editor doesn't allow and removes them so the text uses the editor default. |
| Image alt text | Flags images missing descriptive text (needed for accessibility); left for the editor to write. |
| Audience-appropriate language | On customer-facing articles, flags internal-only jargon and links to internal-only addresses. |

**Simulated check** — hardcoded for the demo and labeled as such:

| Check | What it does in the demo |
|-------|--------------------------|
| Link check | Lists every link and reports the one seeded dead link as **BROKEN (simulated)**. The real tool would test links live; this demo makes **no** network requests. |

### ServiceNow editor limits built in

The font/size check uses the editor's actual restrictions:

- **Fonts:** Arial, Arial Black only.
- **Sizes (pt):** 7, 7.5, 8, 10, 12, 14, 18, 24, 36.

Anything outside that is flagged and stripped to the editor default. (There are likely more editor restrictions to add later.)

---

## What's real vs. simulated (so no one is misled)

- **Real:** all the text/formatting analysis, the cleaning, the diff, and the cover note — they run on whatever you paste.
- **Simulated:** link checking (one hardcoded broken link), and the sample article itself.
- **Never happens:** no connection to ServiceNow, no network calls, no saving, no accounts, no AI.

---

## Customizing the demo

Everything tweakable lives near the top of the file, inside `kb-helper-demo.html`:

- A `CONFIG` block (look for the comment `>>> CUSTOMIZE`) holds the term lists, jargon list, internal-URL patterns, allowed fonts, and allowed font sizes. Edit those to match the district's real values.
- A `SAMPLE_HTML` block holds the pre-loaded article. Replace it with HTML copied from a real public article to demo with real content.

No build step and no tools required — edit the file, save, and re-open it in the browser.

---

## What the *real* tool would add (out of scope for this demo)

- Live link checking instead of the simulated result.
- Pulling articles directly, if ServiceNow access is ever approved (this demo intentionally does not).
- A maintained, shared rule list owned by the team.
- Saving review history.

These are deliberately left out so the demo stays simple, safe, and offline.

---

## Questions this demo is meant to answer

When you click through, the useful feedback is things like:

- Are these the **right checks**? What's missing?
- Are the **auto-fixes** safe to apply automatically, or should more be left to the editor?
- Is the **cover note** the right summary for approving an article?
- Are the term/jargon/font lists right for the district?
