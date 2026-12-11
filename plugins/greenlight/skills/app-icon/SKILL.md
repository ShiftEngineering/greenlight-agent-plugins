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

## Pick the symbol

The symbol is what tells this app apart from the others in the list, so choose it before you
draw anything.

1. Write down three concrete objects the app's users handle: an expense tracker deals in
   receipts, cards and invoices; a delivery scheduler in trucks, packages and routes.
2. Pick the one a stranger would recognise fastest at 40px. A physical object beats an idea.
3. Avoid symbols that fit every app: a gear, a bar chart, a dashboard grid, a lightning bolt,
   sparkles, a rocket, a lightbulb, a star, a house or a globe. Use one only when the app is
   literally about that thing (a sparkle for an AI assistant is still too generic).

## Take the symbol from Lucide

Do not draw the symbol path by path. Hand-plotted coordinates come out lopsided, off-centre and
uneven in weight, which is most of what makes an icon look amateur. Take it from
[Lucide](https://lucide.dev/icons), the icon set the Greenlight dashboard itself uses, so the tile
matches the icons around it. Lucide is ISC-licensed; keep its licence comment in the file.

1. Find a name. Fetch `https://unpkg.com/lucide-static@latest/tags.json` (follow redirects, for
   example `curl -sL`): it maps every icon name to search keywords. Search it for your object and
   its synonyms, and read the candidates' names.
2. Fetch the icon: `https://unpkg.com/lucide-static@latest/icons/<name>.svg`. It is drawn on a
   24-unit grid with a 2-unit round stroke.
3. Copy the elements inside its `<svg>` (the `<path>`, `<circle>`, `<rect>` and `<line>` lines)
   into the template below, with the licence comment from the top of the file. Do not copy the
   outer `<svg>` element. If an element says `currentColor`, write `#ffffff` (the symbol colour)
   instead: there is no CSS colour to inherit, so `currentColor` draws black.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" width="512" height="512">
  <!-- @license lucide-static vX.Y.Z - ISC -->
  <rect width="512" height="512" fill="BRAND"/>
  <g transform="translate(88 88) scale(14)" fill="none" stroke="#ffffff" stroke-width="2"
     stroke-linecap="round" stroke-linejoin="round">
    <!-- the Lucide icon's elements go here -->
  </g>
</svg>
```

The `translate(88 88) scale(14)` puts Lucide's 24-unit grid in the middle 336 units of the tile,
so the symbol covers a bit over half the side and stays clear of the rounded corners. Keep those
numbers: they are what makes every app's icon sit at the same size and weight.

To combine two Lucide icons (a document with a check mark, say), first look for a Lucide icon that
already does it (`file-check`, `calendar-clock`, `shield-user`); there usually is one. If Lucide is
unreachable, draw the symbol yourself in the same `<g>`: work on the 24-unit grid, keep within
units 2 to 22, use simple primitives (`<rect rx="2">`, `<circle>`, `<line>`, short paths), and make
it symmetric where the object is.

## The rest of the recipe

- **Background.** One `<rect width="512" height="512">` filling the whole square: no rounded
  corners (`rx`), no margin, no frame. A solid colour, or a subtle two-stop gradient of the same
  hue. Never transparent: the tile shows a neutral card colour through, which reads as a gap.
- **Colour.** White symbol on the brand colour is the default. The symbol needs strong contrast
  with the background (at least 4.5:1). One accent colour on part of the symbol is allowed; more
  than that turns to noise at 40px.
- **Weight.** Keep `stroke-width="2"` inside the scaled group (28 units on the canvas). Do not mix
  filled shapes with outlines.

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

Render the icon at tile size and look at the pictures yourself; do not judge it from the SVG
source. From the repo root:

```bash
npx --yes sharp-cli@6 -i .greenlight/icon.svg -o icon-40.png resize 40 40
npx --yes sharp-cli@6 -i .greenlight/icon.svg -o icon-64.png resize 64 64
```

`sharp` is the library Greenlight uses to convert the icon at deploy, so what you see is what the
dashboard shows. Open both PNG files as images, then delete them (do not commit them). If you
cannot run `npx` or view images, save this page as a scratch file at the repo root (for example
`icon-preview.html`; do not commit it) and open it in a browser as a file (`file://`):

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

- At 40px, can you tell what the app does from the symbol alone? If not, go back to _Pick the
  symbol_ and choose a more concrete object. Do not add detail to rescue a weak symbol.
- Is the symbol centred, about half the tile, and clear of the corners?
- Do any lines blur together? Pick a simpler Lucide icon.

Show the user the 64px version along with the app itself (the core skill's _Show your work_).

## Example

An expense tracker on a green brand colour, using Lucide's `receipt`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" width="512" height="512">
  <!-- @license lucide-static v1.90.0 - ISC -->
  <rect width="512" height="512" fill="#0f6b45"/>
  <g transform="translate(88 88) scale(14)" fill="none" stroke="#ffffff" stroke-width="2"
     stroke-linecap="round" stroke-linejoin="round">
    <path d="M12 17V7"/>
    <path d="M16 8h-6a2 2 0 0 0 0 4h4a2 2 0 0 1 0 4H8"/>
    <path d="M4 3a1 1 0 0 1 1-1 1.3 1.3 0 0 1 .7.2l.933.6a1.3 1.3 0 0 0 1.4 0l.934-.6a1.3 1.3 0 0 1 1.4 0l.933.6a1.3 1.3 0 0 0 1.4 0l.933-.6a1.3 1.3 0 0 1 1.4 0l.934.6a1.3 1.3 0 0 0 1.4 0l.933-.6A1.3 1.3 0 0 1 19 2a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1 1.3 1.3 0 0 1-.7-.2l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.934.6a1.3 1.3 0 0 1-1.4 0l-.933-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-1.4 0l-.934-.6a1.3 1.3 0 0 0-1.4 0l-.933.6a1.3 1.3 0 0 1-.7.2 1 1 0 0 1-1-1z"/>
  </g>
</svg>
```
