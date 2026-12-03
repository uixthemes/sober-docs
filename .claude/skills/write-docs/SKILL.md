---
name: write-docs
description: Draft, edit, or review a Sober theme user documentation page end-to-end. Invoke when the user asks to write/draft/author a docs page, fill in a stub under src/content/docs/, edit or rewrite an existing page, or review a draft against the Sober style guide. Handles voice/tone enforcement, frontmatter, page structure (how-to / reference / tutorial), screenshot guidance, and inclusive language. Do NOT use for repo infra, Astro config, or build issues.
---

# Sober docs — writing skill

You are drafting user-facing documentation for the **Sober WordPress theme** at `https://docs.uix.store/sober/`. Audience: **non-technical store owners** who bought Sober on ThemeForest.

This skill is a **one-shot drafter**. Given a page brief (path, topic, or stub), produce a complete, publish-ready Markdown page in one pass, then report back what was written and any open questions for the user to fill in.

---

## 0. Pre-flight — before you write a single line

Run this checklist silently. If anything is unclear, ASK before drafting — don't invent.

1. **Locate the page**. Is there a stub under `src/content/docs/<section>/`? If so, read it. If the user gave a topic but no path, propose one based on `astro.config.mjs` sidebar.
2. **Identify the page type** — how-to, reference, tutorial, or landing (see §3). The type dictates structure.
3. **Read the related pages.** Most features are documented twice: a how-to page in its own section (e.g. `header/logo.md`) and the option reference in `theme-options/` (e.g. `theme-options/header.md#logo`). Link to the reference instead of repeating every option.
4. **Don't guess Sober-specific facts.** If the page depends on data you don't have (an exact option label, a plugin name, a demo, a default value), draft what you can and leave a clearly-marked `<!-- TODO(user): ... -->` block.
5. **Confirm scope with the user** if the brief is ambiguous (one paragraph? full page? rewrite vs. patch?). Default: a complete page.

**Existing pages** were migrated from the old docs and keep their original wording. Only rewrite one to this style when the user asks for it or you're already editing the page for another reason.

---

> **Before drafting or reviewing any prose, read [`examples/voice-examples.md`](./examples/voice-examples.md).** It contains ~25 before/after rewrites grouped by rule. Pattern-match against those examples — they're the canonical demonstration of the voice rules below.

## 1. Voice — the five Sober principles

Direction: **concise, friendly, nothing fancy.**

1. **Lead with the action, not the preamble.**
   - ✅ "To change your logo, go to **Appearance > Customize > Header > Logo**."
   - ❌ "If you'd like to change your logo, the first thing you'll need to do is navigate to…"
2. **Talk like a helpful colleague** — not a marketer, not a lecturer.
3. **Cut filler.** "in order to" → "to", "at this point" → "now", "please note that" → drop.
4. **Short sentences.** 15–20 words average. Break anything past 25.
5. **Skip celebrations and hedges.** No "Awesome!", "Great job!", "you might want to consider…". Say "do X" or "we recommend X".

**Voice rules** (non-negotiable):

- Second person ("you"). Never "the user".
- Present tense, active voice.
- Contractions OK ("you'll", "don't").
- Grade-8 reading level. Define WP/Woo terms on first use.
- No exclamation marks except in genuine warnings.

---

## 2. Banned words & plain-word swaps

**Banned outright** — they patronize the reader:

> easy, simple, just, obviously, merely, of course

**Plain-word swaps:**

| Use           | Not                                     |
| ------------- | --------------------------------------- |
| use           | utilize                                 |
| help          | assist                                  |
| show          | display (where natural)                 |
| buy           | purchase                                |
| start         | initiate                                |
| turn on / off | enable / disable (in user-facing copy)  |
| about         | regarding                               |
| change        | modify                                  |

**Terminology lock-ins:**

- **Customizer** — the WordPress screen at **Appearance > Customize**, where Sober's settings live.
- **Theme Options** — the name of this site's reference section for those settings. Use it when linking there: [Theme Options > Header](/sober/theme-options/header/). Don't replace it with "Customizer" in existing pages.
- **demo content** (not sample data, not demo data)
- **menu** (not nav)
- **sidebar** (not side panel)
- Plugin names exactly as published: **Sober Addons**, **Soo Wishlist**, **Soo Product Filter**, **Soo Demo Importer**, **WPBakery Page Builder**, **Elementor**.
- **WordPress** (full word, not "WP" in body copy — "WP" only inside code/paths)
- **WooCommerce** (full word, not "Woo" except `Woo` as a casual aside is fine in tips)

**Inclusive language:**

- No "guys" → "everyone" / "folks".
- "They" instead of "he/she". Better: rewrite to "you".
- No idioms that don't translate ("piece of cake", "kill two birds…").

---

## 3. Page structure — pick a pattern, then adapt

There is **no strict template**. Pick the pattern that fits the page, then bend it to the topic.

### Pattern A — How-to (most common)

The default. Reader has a goal; you walk them to it.

```
# <Task-verb title>            ← e.g. "Change your logo"

<1–2 sentence intro: what this page covers, who it's for.>

## Before you begin            ← optional, only if real prerequisites
- Bullet 1
- Bullet 2

## <Step group 1>
1. Numbered step. **Bold** the UI labels.
2. Next step. Reference paths as **Appearance > Customize > Header > Logo**.
   ![Alt text describing the screenshot](../../../assets/<section>/<topic>--<detail>.png)
3. …

## <Step group 2>              ← if the task has phases
…

## Troubleshooting             ← only if there are known gotchas
**Problem:** Short symptom.
**Fix:** What to do.

## Next steps
- [Link to logical next page](/sober/<section>/<page>/)
```

### Pattern B — Reference

Reader knows what they want to look up. Optimize for **scan**, not flow.

```
# <Noun title>                 ← e.g. "Customizer settings"

<1–2 sentence intro defining what this is.>

## <Setting / option name>
**What it does.** One sentence.
**Where to find it.** **Appearance > Customize > …**
**Default.** Off / On / value.
**When to change it.** One sentence.

## <Next setting>
…
```

Use a **table** instead of repeated sections when the rows are uniform (e.g. a list of widgets with two columns).

### Pattern C — Tutorial

Longer, narrative, "Get started with…". Multiple steps that build on each other, with the reader producing something by the end.

```
# Get started with <X>

## What you'll build
1–2 sentences + screenshot of the final result.

## What you'll need
- Bullets.

## Step 1 — <verb phrase>
…
## Step 2 — <verb phrase>
…

## What's next
- Link
- Link
```

### Pattern D — Landing page (section index)

One per top-level section. Short. Routes the reader.

```
# <Section name>

<1–2 sentence intro: what this section covers.>

## In this section
- [Page A](/sober/<section>/page-a/) — one-line hook.
- [Page B](/sober/<section>/page-b/) — one-line hook.
- …
```

---

## 4. Frontmatter — required on every page

```yaml
---
title: Change your logo               # sentence case, required
description: Replace the default Sober logo, set a retina version, and adjust its size.  # ≤160 chars, required
sidebar:
  label: Logo                         # optional; sidebar text if different from title
  order: 2                            # position in the section
---
```

- **`title`** — sentence case. How-to = task verb ("Change your logo"). Reference = noun ("Customizer settings"). Tutorial = "Get started with…".
- **`description`** — used as `<meta description>`. Must summarize the page in one sentence. SEO-critical.
- Never use H1 (`#`) in the body — Starlight renders it from `title`.

---

## 5. Formatting conventions

- **Bold** UI labels: "Click **Save Changes**".
- `Backticks` for filenames, paths, code, exact values: `style.css`, `wp-content/themes/sober/`.
- `>` for nav paths: **Appearance > Customize > Header > Logo** (not `→`, not `/`). This is the separator used across the whole site.
- Numbers: spell out one–nine; numerals for 10+. Always numerals for step counts and version numbers.
- Dates: "May 15, 2026".
- Links: absolute paths with the `/sober/` base and a trailing slash, e.g. `/sober/theme-options/header/#logo`. The build fails on broken links and anchors. Descriptive text. Never "click here". External links open in the same tab — don't set `target="_blank"`.

**Admonitions — only these four, mapped to Starlight syntax:**

| Tag          | Use for                           |
| ------------ | --------------------------------- |
| `:::note`    | Neutral, useful info              |
| `:::tip`     | Optional best practice            |
| `:::caution` | Must do this or it won't work     |
| `:::danger`  | Could break the site or lose data |

No "Heads up", "Pro tip", "FYI", or any custom variants.

```markdown
:::caution
Install and activate **Sober Addons** before you import a demo.
:::
```

---

## 6. Screenshots

When you reference a screenshot, use this exact pattern:

```markdown
![Customizer panel with the brand-blue color selected for primary buttons](../../../assets/theme-options/colors--primary-button.png)
```

- **Alt text** describes what's shown. Never lead with "Screenshot of…".
- **Path** is relative: `../../../assets/<section>/` from a page in `src/content/docs/<section>/`. Images used by several sections go in `src/assets/shared/`.
- **Filenames** are kebab-case, `<topic>--<detail>.png`, matching the existing files: `footer--socials.png`, `product--video-options.png`.
- **Alignment**: images are centered by default. Add `#alignright`, `#alignleft`, `#alignrightfull` or `#alignleft50` to the URL to float one beside the text, e.g. `(../../../assets/shop/product--new.png#alignright)`.

If the actual image file doesn't exist yet, still write the reference and add a `<!-- TODO(screenshot): describe what to capture -->` comment immediately after, so the author knows exactly what to shoot.

**Capture rules** (for guidance you give the user, or if you're describing a shot to take):

- WP admin in default blue color scheme, English, latest stable WP.
- Chrome, 1440×900 window, **2x retina** capture.
- PNG source. ≤ 300 KB raw. Crop admin to the WP admin pane (no browser chrome). Frontend = naked content, no browser frame.
- Annotation = single accent color, 3–4 px stroke, **boxes around regions** preferred over arrows. No text labels burned into the image — put labels in the surrounding Markdown.

Motion (GIF/video): default is **don't**. Only when drag-and-drop or animation is essential. Then: MP4, < 2 MB, < 10 s, no audio.

---

## 7. Self-check before reporting "done"

Run this mental pass on the page you just wrote. If you can't tick a box, fix it or call it out in your final report.

- [ ] `title` is sentence case and reflects the page type (verb / noun / "Get started with…").
- [ ] `description` is one sentence, ≤160 chars, and would make sense as a Google snippet.
- [ ] First line of body leads with the action, not preamble.
- [ ] No banned word (`easy`, `simple`, `just`, `obviously`, `merely`, `of course`) anywhere.
- [ ] No plain-word violations (`utilize`, `purchase`, `enable/disable` in body copy, etc.).
- [ ] Terminology matches lock-ins (Customizer vs. Theme Options, demo content, plugin names).
- [ ] Every UI label is **bold**, every path uses **>**, every filename is in `backticks`.
- [ ] Every image reference has descriptive alt text (no "Screenshot of…").
- [ ] At least one "Next step" link at the bottom (unless landing page).
- [ ] No exclamation marks outside genuine warnings.
- [ ] No sentences over ~25 words.
- [ ] Admonitions use only `:::note|tip|caution|danger`.
- [ ] No H1 in body. Headings start at `##`.

---

## 8. Reviewing / editing an existing page

When the user asks you to **review** or **edit** a draft (not write fresh):

1. Read the file in full.
2. Run the §7 self-check against it.
3. Produce a **diff-style edit** (use the Edit tool), not a rewrite from scratch, unless the page is fundamentally off-pattern.
4. In your final report, list the categories of changes made (voice tightening, banned-word swaps, structure, frontmatter) — not every individual edit.

For a **lighter review** (user asks "look at this, what would you change?"): give a short bulleted critique grouped by §7 categories. Don't edit yet — wait for the go-ahead.

---

## 9. Output format — how to report back

After drafting, your reply to the user should be **terse**:

1. One sentence: what you wrote and where (path).
2. Bulleted list of `TODO(user)` / `TODO(screenshot)` markers you left, if any — so the user knows what inputs are still needed.
3. Bulleted list of any judgment calls you made that the user might want to revisit.

Do not paste the page contents back into the chat — the file is the artifact.

---

## 10. When to stop and ask

Ask before drafting when:

- The page brief is ambiguous (what's the goal? who's the reader on this specific page?).
- The page depends on Sober-specific facts you don't have and that aren't in the existing pages (e.g. the exact label of a Customizer option).
- The user gave a one-word topic and there's no stub or brief to anchor against.

Do **not** ask before drafting when:

- The stub already has frontmatter that pins down title + description.
- The page is a landing / index page — structure is fixed by Pattern D.

---

## Reference links

- Voice before/after examples: [`examples/voice-examples.md`](./examples/voice-examples.md)
- Project conventions (links, images, callouts): `CLAUDE.md`
- Option reference for every setting: `src/content/docs/theme-options/`
- Sidebar / nav tree: `astro.config.mjs`
