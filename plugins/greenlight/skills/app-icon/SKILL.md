---
name: app-icon
description: >-
  Designs a Greenlight app's dashboard icon, .greenlight/icon.svg, so it reads
  at tile size, follows the organization's brand colours, and sits well beside
  other apps. Use when creating a new Greenlight app, when writing or changing
  .greenlight/icon.svg, or when the user says the app's icon looks wrong, blank,
  blurry, or off-brand.
user-invocable: false
---

# App icon

Read the core [Greenlight skill](../greenlight/SKILL.md) in full before acting. This skill owns how
you draw `.greenlight/icon.svg`, the picture that stands for the app in the Greenlight dashboard.

Greenlight reads the file from the repo when the app deploys, converts it to a 512px image, and
shows it as a square tile **30 to 92px wide**, usually 36 or 40px. The dashboard rounds the tile's
corners to between a quarter and a third of its side and draws a 1px border around it. The tile sits in a list or grid
beside other apps' icons and beside letter monograms for apps with no icon. Design for 40px, not
for 512.

**The user's request comes first.** If they ask for a specific look (a colour, a style, a symbol),
draw that, within _What Greenlight checks at deploy_ below. The brand steps and the recipe are the
default when they don't. If they ask for letters or initials, say that the app's name already
shows beside the tile and that a `<text>` element renders blank, and offer a symbol instead.

## Start from the organization's brand

1. **The org's own icon.** If `knowledgeAssetList({ scope: 'org', role: 'icon' })`
   returns an asset, fetch it into place with
   `greenlight knowledge asset get org/<entry_topic>/<slug> --out .greenlight/icon.svg` and check it
   against _What Greenlight checks at deploy_ below. If it fails a check (it has a `<text>`
   element, it is not square), design one instead in the brand's colours.
2. **The org's colours.** Otherwise read the org's `design-system` Knowledge entry
   (`knowledgeGet({ scope: 'org', topic: 'design-system' })`) and take the primary brand colour for
   the background. If that colour is light (a pale tint, yellow), use a darker shade of it so a
   white symbol still reads.
3. **No design system.** Pick one mid-to-dark colour that suits the app's subject. Avoid pure black
   and the default blue every framework ships with.

Never draw the company's logo or another product's mark into the app icon. The core skill's rule
on brand marks applies here too.

## The recipe

- **Canvas.** `viewBox="0 0 512 512"` with `width="512" height="512"`.
- **Background.** One `<rect width="512" height="512">` filling the whole square: no rounded
  corners (`rx`), no margin, no frame. A solid colour, or a subtle two-stop gradient of the same
  hue. Never transparent: the tile shows a neutral card colour through, which reads as a gap.
- **One symbol.** A single simple picture of what the app does: a receipt for expenses, a calendar
  for scheduling, a truck for deliveries, a shield for access reviews. The symbol is what tells
  apps apart in a list, so make it specific to this app, not a generic shape.
- **Size and position.** Centre the symbol and make it about 55 to 60% of the side (roughly 280 to
  300 units). Keep everything inside the middle 70% (units 77 to 435) so the rounded corners never
  clip it.
- **Line weight.** Draw it like the dashboard's own icons: outlines with `fill="none"`,
  `stroke-width` 28 to 40, `stroke-linecap="round"` and `stroke-linejoin="round"`, or solid filled
  shapes. Pick one style; do not mix them. At 40px, a 32-unit stroke is 2.5px.
- **Colour.** Two colours, three at most: the background, the symbol, and one optional accent.
  The symbol needs strong contrast with the background (at least 4.5:1). White on a mid-to-dark
  background is the safe default.

## Don't

- **No text.** No letters, initials, words or numbers, as `<text>` or as outlined paths. The app's
  name is always shown beside the tile, and an app without an icon already gets a letter monogram.
  Greenlight rejects an icon containing a `<text>` element, because it would render blank.
- No photos or embedded images, and no detail smaller than about 16 units: it disappears at 40px.
- No hairline strokes, drop shadows, glows, 3D or glass effects.
- No more than one symbol, and no busy scene.
- No rounded corners, padding or border on the background. The dashboard adds those.

## What Greenlight checks at deploy

The icon is skipped, and the dashboard keeps the monogram, when any of these fail. The deploy still
succeeds and the reason is recorded.

- Square: a square `viewBox`, or square `width` and `height`.
- At least **120×120** logical size, at most **64 KiB**.
- No `<text>` element.
- No `<script>`, event-handler attributes, `<foreignObject>`, `<iframe>`, DOCTYPE or entities, and
  no remote references (no `http(s):` or `//` in `href`, `src` or `url()`).
- SVG only, written as text.

## Look at it before you commit

Save this page as a scratch file at the repo root (for example `icon-preview.html`; do not commit
it), open it in a browser as a file (`file://`), and look at the icon at real size in both themes.
App dev servers usually do not serve the `.greenlight/` folder, so open the file directly:

```html
<!doctype html>
<style>
  body {
    display: flex;
    gap: 24px;
    padding: 24px;
    font: 14px sans-serif;
  }
  .bg {
    display: flex;
    gap: 12px;
    align-items: center;
    padding: 16px;
  }
  img {
    border: 1px solid #8884;
    border-radius: 30%;
  }
</style>
<div class="bg" style="background: #fff">
  <img src=".greenlight/icon.svg" width="32" /><img src=".greenlight/icon.svg" width="40" />
  <img src=".greenlight/icon.svg" width="64" />
</div>
<div class="bg" style="background: #111">
  <img src=".greenlight/icon.svg" width="32" /><img src=".greenlight/icon.svg" width="40" />
  <img src=".greenlight/icon.svg" width="64" />
</div>
```

Check, and fix anything that fails:

- At 40px, can you tell what the app does from the symbol alone?
- Do the rounded corners clip anything?
- Is the symbol centred and filling about half the tile?
- Does it hold up on both the light and the dark background?

Show the user the 64px version along with the app itself (the core skill's _Show your work_).

## Example

An expense tracker on a green brand colour, a white receipt drawn with round strokes:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" width="512" height="512">
  <rect width="512" height="512" fill="#0f6b45"/>
  <g fill="none" stroke="#ffffff" stroke-width="32" stroke-linecap="round" stroke-linejoin="round">
    <path d="M156 116h200v280l-40-24-40 24-40-24-40 24-40-24z"/>
    <path d="M206 196h100M206 256h100M206 316h60"/>
  </g>
</svg>
```
