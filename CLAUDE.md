# MAC Ingeniería — landing page

**Before starting any work, read `recap.md`** in this same folder (it is gitignored, local only) for a working log of what's been done and where things were left off. Keep it updated as work progresses.

Single static file: `index.html` (CSS and JS inline, no build step). `logo.png` is the real shop logo. `1.png`–`6.png` are reference screenshots of an old draft, kept locally for history only — not used by the page and not committed to the repo (gitignored).

## Design preferences (from direct client feedback)

- **No stock/internet photography.** This is a real local machining shop; generic photos pulled from Wikimedia/Flickr/etc. read as fake and the client does not want them, in a mosaic or anywhere else. Build visual interest with typography, color blocks and layout instead.
- **If a photo would genuinely help a section**, it is fine to leave a placeholder — but it must be clearly labeled as a placeholder in the visible design (e.g. "Foto pendiente") and you must explicitly tell the client, outside the page, what the real photo should show (e.g. "a real photo of your workshop / a machine in use / a finished piece"). Never fill a gap with a generic stock photo pretending to be real content.
- **No forced empty space.** Don't stretch a text box (card, tile, stat block) to match the height of a neighboring photo or grid row if its own content is short — size boxes to their content, or shrink the grid area, instead of leaving a box mostly empty around a sentence.
- **No redundant giant CTA sections.** Don't add a big standalone "click here" band that just scrolls to the very next section — if the next section already does the thing, link straight to it from the nav/existing buttons instead.
- **Logo/mark clarity.** Any mark used as a small nav logo must be immediately recognizable. Prefer a plain wordmark (e.g. "MAC") over an abstract icon the viewer has to guess at.
- **Keep what worked:** the "Tu orden de trabajo" contact section (split coupon card with the live WhatsApp quote-message builder: service/piece/material/quantity → live preview → send/copy) was explicitly liked as-is. Preserve this pattern/section whenever the rest of the page changes again.

## Current visual direction: "shop title block" (technical drawing), not a software landing page

The client rejected an earlier soft/editorial version as not feeling like an engineering/machining business. The page now deliberately borrows the visual language of a real engineering drawing / shop spec sheet:

- **Two typefaces, two voices on purpose:** Hanken Grotesk for headings and prose (the human voice); IBM Plex Mono, uppercase and letter-spaced, for every label, nav item, table header and data value (the shop-drawing voice). Don't blend them inside one headline — if a small mono tag needs to sit next to a heading, put it in a sibling element, never inside the heading tag (mixing typefaces mid-headline reads as a mistake).
- **Real `<table>` markup for tabular content:** the hero "Datos del taller" block and the services list are both genuine HTML tables (label/value or service/description rows), not divs styled to look like one. This is intentional and also what legitimately exempts their thin row rules and small-caps column headers from the two rules below.
- **"Así trabajamos" is a routing sheet:** three stages labeled `OP10` / `OP20` / `OP30` (how a real shop routes a job through operations 10, 20, 30 — not decorative step numbering). Keep this convention if the process section changes; don't go back to "01 / 02 / 03".
- **Palette:** cool steel/graphite neutrals (not warm cream/putty — a yellow-leaning background reads as the generic soft/editorial look the client rejected), ink black, one safety-orange accent, a technical blue as secondary. Keep backgrounds cool/neutral, never warm-cream.

This direction intentionally crosses a few of the generic "no-slop" defaults that would otherwise apply to a marketing page, and that's deliberate here, not an oversight:
- **Monospace outside code** — normally banned, used here throughout as the labeling/data voice described above.
- **Small uppercase tracked labels** — normally banned as a generic "eyebrow" tell, used here only as real table/column/form-field labels (a legitimate exception, same spirit as the hairline rule below), never as a decorative label floating above a headline.
- **Thin rule lines** — only inside the real `<table>` elements and the order form's dotted "perforation" line, same as any form's own convention.

If this page is ever checked with the design-taste-frontend skill's `inspect.mjs` again, pass `--allow mono,hairline,few-pictures,no-footage,micro-label` — those five are accepted and defended here, not bugs to fix back to the generic default.

## Git / commits

**Never add any Claude or Anthropic attribution anywhere in this repository.** No "Generated with Claude Code" lines, no `Co-Authored-By: Claude ...` trailers, no mention of AI assistance in commit messages, file contents, or anywhere else. Commits should read as if written entirely by the project owner.

**Repo:** public GitHub repo `DanielContrerasCh/mac-ingenieria-landing`, remote `origin`.

**Branch model:** this is a single small landing page, not a team project, so keep it simple:
- `main` — stable, only what's actually live/shippable.
- One ongoing working branch, `feat/no-ref_landing-mac-ingenieria` — day-to-day work happens here, merged back into `main` when a change is ready (via PR). Don't spin up a new branch for every small edit; only branch again if a change is big/risky enough to isolate, or `main` needs a hotfix.

**Branch naming convention** (when a new branch is actually needed): `type/REF_short-kebab-description`
- `type`: `feat`, `bugfix`, etc.
- `REF`: a ticket/issue reference if one exists, otherwise literally `no-ref`.
- Underscores `_` separate the type/ref/description segments; hyphens `-` separate words inside the description. No spaces, no special characters.
- This is a solo project, so the convention's "author initials" segment is skipped — don't add one.
- Examples from the convention this project follows: `feat/FPS_US-27_cifrado-JWT`, `bugfix/MGH_no-ref_corregir-navbar` (those two use initials because they're from a team context; here, skip straight to `type/REF_description`, e.g. `feat/no-ref_landing-mac-ingenieria`).
