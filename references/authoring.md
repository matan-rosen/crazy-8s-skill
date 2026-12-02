# Authoring the canvas

`assets/canvas.html` is a finished shell: header, controls, grid, cards, theme, sizes, demo runner. Copy it and fill four marked places. Leave the shell's own styles, script and credit footer as they are: every canvas looks the same so the solutions are the only thing that varies. Remove the footer only when the user running the skill asks for that.

## 1. `<title>`

Two to four words naming the challenge: `Search box crazy 8s`.

## 2. `<!-- C8:FONTS -->`

The product's font as a Google Fonts `<link>`, when it has one there. Fonts loaded on the page are available inside every preview.

## 3. `<template id="c8-design">` — the design stylesheet

Replace its `<style>` with the product's tokens and base styles. It is cloned into every preview's shadow root, so it reaches nothing outside the previews and the shell reaches nothing inside them.

- Light tokens on `:host`, dark tokens on `:host([data-theme="dark"])`. The shell sets `data-theme` on every preview.
- Set `--stage-bg` in both: the surface the design sits on (the app's page background, or the panel the component lives in).
- Base type: `.c8-stage { font-family: …; color: …; font-size: … }`. Every preview's markup sits inside `.c8-stage`.
- Shared component styles (a button, an input, a badge used by several options) go here once, not in each option.

## 4. Options — `<template id="opt-N">` + `C8.option()`

Each option is a template placed at `<!-- C8:OPTIONS -->` and a registration in the `C8:DATA` script. An option reads `<template id="opt-N">` by default; set `template: "some-id"` to point it elsewhere, for example to share one template between options.

```html
<template id="opt-3">
  <style>
    .chips { display: flex; gap: var(--space-1); }
  </style>
  <div class="chips">…</div>
</template>
```

Option styles are scoped to that preview, so plain class names are safe. Live behavior (filtering as you type, opening a menu on click) is ordinary script inside `setup(root, { signal })`; use real event listeners so the preview works by hand from the first click.

- Anything `setup` attaches outside `root` (listeners on `document` or `window`, timers, observers) must stop when `signal` aborts, which happens on every replay: `document.addEventListener("keydown", fn, { signal })`.
- Events from inside the preview reach `document` retargeted to the preview's host. For an outside-click check use `e.composedPath().includes(el)`, not `root.contains(e.target)`.
- If `setup` throws, that card shows the error and the rest of the canvas still renders.
- The `C8:DATA` script is inline, so a literal `</script>` anywhere in option text or code ends it early and blanks the canvas. Write `<\/script>` instead.

```js
C8.init({
  title: "Search box",
  kind: "Component",                     // display text: Component, Layout, Page or Flow
  description: "The search field used above tables and in pickers.",
  value: "Find a row in a long table in seconds.",
  reach: "Some departure",               // the intake answer on how far to go
  themes: "both",                        // "light" when the product has no dark theme
  stage: { width: 360, height: 220 },    // the challenge's real size in px
});

C8.option({
  n: 3,
  name: "Inline chips",
  description: "Each term you type becomes a removable chip, so the filter stays readable.",
  pros: ["Shows every active filter at a glance", "Easy to undo one term"],
  cons: ["Grows wide with many terms", "Needs a delimiter users must learn"],
  ux: { name: "Recognition over recall", description: "Terms stay on screen as chips, so nobody has to remember what they filtered by." },
  stage: { height: 260 },                // optional per-option override
  setup(root, { signal }) {
    const input = root.querySelector("input");
    input.addEventListener("keydown", e => { /* make it work by hand */ });
  },
  async demo(ctx) {
    await ctx.click("input");
    await ctx.type("input", "payments");
    await ctx.key("input", "Enter");
    await ctx.wait(600);
  },
});
```

`n` is the number on the card and `opt-N` the template it reads. `ux` is the option's grounding principle: `name` and a one-sentence `description` of how this option applies it. The card shows a small "UX" badge at the end of the one-line description, and hovering or focusing it shows both.

Add `demo` only when the challenge is a flow and the user chose to demo it in intake, and only on options that have steps to play through. Components, layouts and pages get no demos: their previews are simply live, and people try them by hand. When some options have demos, the ones without show "No motion"; when none do, the canvas hides Play all, Loop, the play buttons and "No motion" entirely.

## The demo contract

Each run replaces the preview with a fresh shadow root built from its template, aborts the previous `setup`'s `signal`, runs `setup` on the new root, then calls `demo(ctx)`. That rebuild is the reset, so a demo never cleans up after itself.

A demo started from one card's play button moves real focus as it clicks and types. Under **Play all** and **Loop**, every demo runs at once, so demos send `focus` and `focusin` events instead of moving real focus, and don't steal it from each other. Don't rely on `document.activeElement` or blur-to-close inside a demo.

Previews are live from the start: clicking one uses it, never starts a demo. While a demo plays, the preview ignores the pointer. When it ends, focus left on anything but a text field is cleared, and the preview is live again. The play button and **Play all** rebuild and run it again; **Loop** repeats it.

`ctx` helpers. Targets are a CSS selector inside the preview or an element; a target that matches nothing throws a clear error.

| Helper | Does |
|---|---|
| `ctx.root`, `ctx.stage` | The preview's shadow root, and the `.c8-stage` element inside it that holds the markup. |
| `ctx.signal` | Aborts when the demo is stopped or replayed. |
| `ctx.wait(ms)` | Pause. Every pause goes through this so stop, replay and reduced motion work. |
| `ctx.moveTo(t)` | Glide the fake cursor to the element's center. |
| `ctx.click(t)` | Move there, show a press ripple, add `.is-active` briefly and fire a real `click`. Text fields also get focus; buttons don't, so no focus ring is left behind. |
| `ctx.hover(t, on = true)` | Move there and toggle `.is-hover`. |
| `ctx.type(t, text, delay = 70)` | Focus and type character by character, firing real `input` events. On a `<select>`, sets the value and fires `input` and `change`. |
| `ctx.clear(t)` | Empty an input, firing `input`. |
| `ctx.key(t, key, init)` | Fire `keydown` and `keyup` (`"Enter"`, `"ArrowDown"`, `"Escape"`, `{ metaKey: true }`). |
| `ctx.$(sel)`, `ctx.$$(sel)` | Query inside the preview. |
| `ctx.hideCursor()` | Hide the fake cursor, for moments the system acts on its own. |

Synthetic events can't trigger `:hover` and `:active`, so style `.is-hover` and `.is-active` together with the real pseudo-classes:

```css
.btn:hover, .btn.is-hover { … }
.btn:active, .btn.is-active { … }
```

Drive the demo through the same listeners a person would trigger: click and type into the real controls instead of toggling end states directly. That way the demo proves the preview works by hand.

Good demos are 3–8 seconds, walk through the steps that make the flow different, and end on its best state.

## Keep it light

Fast, easy iterations matter more than spectacle. Build previews from plain HTML, CSS and small scripts by default: CSS transforms and transitions cover most motion, including fake 3D.

Reach for a library (3D, physics, animation) only when the user asks for one, or when the "how far" answer is "Go far" or "Anything goes" and an idea really needs it. Load it from a CDN inside that one option's `setup`, so the rest of the canvas stays light, and stop anything it runs when `signal` aborts.

## Iterations

Each later iteration starts with `C8.iteration()` in the `C8:DATA` script, followed by its options. Iteration 1 is implicit.

```js
C8.iteration({ from: 5, reach: "Stay close" });  // or { from: [4, 7] } to combine
C8.option({ n: 9, name: "Cycle matches", … });   // 9–16, numbered on from the highest so far
```

- `reach` is how far this iteration goes. Leave it out to keep the previous iteration's setting; set it when the user's request changes it ("work on 5, stay closer"). Each iteration header shows it, and the header of the canvas shows the latest.
- The shell copies option #5 (template, setup and demo) to the start of the new iteration, so don't register it again.
- #5 in the earlier iteration gets a "Picked" mark, and that iteration's header shows "Picked #5".
- Hovering a card's number shows where it came from: "Carried over from Iteration 1, #5" on the copy, "Iteration 2, based on #5" on the new ones. Override it with `origin` on an option if needed.
- Every iteration but the last starts collapsed; each header toggles its section. Play all and Loop only run cards in open sections.
- With a single iteration there are no headers at all.

When an iteration reuses the picked option's behavior, lift its `setup` into a shared helper in the `C8:DATA` script and build the new options on it, so they behave exactly like it except for what they change. `tag` still puts a small muted label next to a name, but the number's hover already says where an option came from.

## Stage sizes

`stage` is the challenge's real size in px: `width` is the width it has in the product, `height` the room the preview needs at x1, including overlays such as a dropdown.

- **Components** (`kind: "Component"`): the preview shows at true size and, when the card is wider, fills the card, so resizing reflows the component instead of scaling it. Build component markup to stretch (`width: 100%`, flex). If a card is narrower than the real width, the preview scales down to fit.
- **Layouts, pages and flows**: the preview keeps the real width and scales down to fit the card.
- Set `stage.fill` to override either behavior.

The column count starts from that size. **Auto** fits as many columns as show the real width at the current scale: a component at true size, a layout or page at no less than half size. It never goes above 4, and never makes a card narrower than 280px. A small field starts at 3–4 per row; a 1280px page at 1–2.

## What the shell already does

These are decided. Keep them when editing the shell, and don't rebuild them per canvas.

- **Blank canvas.** Neutral grays in the shell's own system font, with no brand. Only the previews carry a design.
- **Header.** Kicker "Crazy 8s · <kind>", the challenge title, a one-paragraph description, "Every option keeps:" followed by the value from intake, and "How far:" followed by the latest iteration's setting.
- **Sticky control bar.** Theme, size, Loop and Play all stay pinned while scrolling. Once the header scrolls away, the bar shows "Crazy 8s - <title>" on its left; on phone widths it shows only the controls.
- **Theme.** A Light / Dark segmented control. With `themes: "light"` (no dark theme in the product) it starts in light; otherwise it starts on the device theme and follows it until the viewer picks one. A pick is remembered, so a republish never flips the theme back. The control is always there.
- **Size.** x1 / x2 / x3 segmented control. It draws previews at 1×, 2× or 3×; with Auto columns, the grid drops columns to make room. Picking x2 or x3 while a manual column count is set switches columns back to Auto, so the bigger size has room to show.
- **Columns.** Auto · 1 · 2 · 3 · 4. Auto starts from the challenge's real size (see Stage sizes). A manual count is always honored; previews scale down to fit their cards.
- **Remembered view.** The viewer's theme, size and column choice are saved in their browser per canvas title, so republishing with a new iteration keeps the layout they picked.
- **Play all and Loop.** Play all runs every demo; Loop replays them until it's turned off. Both hide when no option has a demo, as does every "No motion" tag.
- **Iterations.** One section per iteration, collapsible, earlier ones collapsed; opening and closing animate (instantly under reduced motion). Each header shows how far that iteration goes. The picked option is marked in its iteration and carried into the next.
- **Cards.** Number (hover: where it came from), name, an optional tag, a play button when it has a demo (or "No motion"), one line, 2 pros (+) and 2 cons (−), and a UX badge at the end of the description (hover: the principle and how it applies). Cards in a row share one height. Names stay on one line and truncate, with the full name on hover.
- **Live previews.** Every preview is usable from the first click. A demo plays only from its card's play button, Play all or Loop, with a fake cursor; the preview ignores the pointer while playing and is live afterward. Reduced motion shortens pauses and drops the press ripple.
- **Footer.** "Stay creative, believe in your craft." over the credit "Crazy 8s skill by Matan Rosen" (linking to the author's LinkedIn) and "Get the skill on GitHub" (linking to the skill's repo). It stays on every canvas unless the user running the skill asks to remove it.
