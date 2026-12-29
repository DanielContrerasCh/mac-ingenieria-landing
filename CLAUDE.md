# MAC Ingeniería — landing page

Single static file: `index.html` (CSS and JS inline, no build step). `logo.png` is the real shop logo. `1.png`–`6.png` are reference screenshots of an old draft, kept for history only — not used by the page.

## Design preferences (from direct client feedback)

- **No stock/internet photography.** This is a real local machining shop; generic photos pulled from Wikimedia/Flickr/etc. read as fake and the client does not want them, in a mosaic or anywhere else. Build visual interest with typography, color blocks and layout instead.
- **If a photo would genuinely help a section**, it is fine to leave a placeholder — but it must be clearly labeled as a placeholder in the visible design (e.g. "Foto pendiente") and you must explicitly tell the client, outside the page, what the real photo should show (e.g. "a real photo of your workshop / a machine in use / a finished piece"). Never fill a gap with a generic stock photo pretending to be real content.
- **No forced empty space.** Don't stretch a text box (card, tile, stat block) to match the height of a neighboring photo or grid row if its own content is short — size boxes to their content, or shrink the grid area, instead of leaving a box mostly empty around a sentence.
- **No redundant giant CTA sections.** Don't add a big standalone "click here" band that just scrolls to the very next section — if the next section already does the thing, link straight to it from the nav/existing buttons instead.
- **Logo/mark clarity.** Any mark used as a small nav logo must be immediately recognizable. Prefer a plain wordmark (e.g. "MAC") over an abstract icon the viewer has to guess at.
- **Keep what worked:** the "Tu orden de trabajo" contact section (split coupon card with the live WhatsApp quote-message builder: service/piece/material/quantity → live preview → send/copy) was explicitly liked as-is. Preserve this pattern/section when touching the rest of the page.

## Git / commits

**Never add any Claude or Anthropic attribution anywhere in this repository.** No "Generated with Claude Code" lines, no `Co-Authored-By: Claude ...` trailers, no mention of AI assistance in commit messages, file contents, or anywhere else. Commits should read as if written entirely by the project owner.
