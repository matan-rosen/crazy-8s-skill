---
name: crazy-8s
description: Crazy 8s design exploration — turns a design challenge (a component, a layout, a full page or a flow) into one interactive canvas of 8 different solutions, each with a live preview, a one-line pitch and pros and cons. Use when the user says "crazy 8s", "crazy eights", or asks for 8 options, directions or alternatives for a piece of UI. Not for non-UI brainstorming or a quick list of ideas in chat.
---

# Crazy 8s

One run produces one canvas: the original plus 7 solutions that are different in kind (different UI, or different behavior) while giving the end user the same value. Every preview is rendered at the fidelity the user picked and is live to try from the first click; for a flow, when the user wants it, a play button also runs a scripted demo. The canvas around the previews is a blank, quiet shell; the solutions are the only thing with a design.

The original is always #1. When nothing exists yet, #1 is a conventional **Baseline**: the most standard, expected solution. The canvas's fixed behavior (theme, sizes, columns, iterations, sticky controls, cards, footer) is listed under "What the shell already does" in [references/authoring.md](references/authoring.md).

Work through the steps in order. Each ends on its own done-when.

## 1. Pin the challenge

Read the conversation before the trigger: the challenge is usually already there (a component being built, a screen being discussed, a pain point).

If nothing was discussed, or the user isn't sure what to bring, guide them instead of asking a bare question. Say that anything goes, for example: "Anything goes: drop a screenshot, point me to a repo or a Figma link, or just describe a component or screen you're thinking about, and I'll build 8 takes on it."

Classify it as **component**, **layout**, **page** or **flow** (several steps or screens in a row), and note its real size in px: the width it has in the product (a 320px field, a 640px rule builder, a 1280px page). The type and size set the canvas's starting column count and the recommended fidelity.

Done when you can state the challenge in one sentence, its type and its real width.

## 2. Intake: one question at a time

Follow [references/intake.md](references/intake.md). Five questions, six for a flow, each asked on its own with options written for *this* challenge, never a generic questionnaire.

Done when you hold the answers: the original, the user's value, what's fixed versus free, how far to depart from the original and the design system, the fidelity, and, for a flow, whether to build demos.

## 3. Ground it in the real product

Find the source of truth and read it before designing anything:

- **Code**: the component, its styles and variants, the token files (CSS variables, Tailwind config, theme objects), the icon set, and any design-system doc (`DESIGN.md`, Storybook docs).
- **Figma**: a link → read it with the Figma tools when they're connected. Without them, ask for a screenshot or an exported frame.
- **Screenshot only**: read the image; derive tokens from it and say so in the canvas description.

Note whether the product has a dark theme. Extract the tokens into the canvas's design stylesheet, in light and dark; when the product has no dark theme, derive one so the switcher still works, and start the canvas in light (`themes: "light"`). What each fidelity level uses from them is in [references/fidelity.md](references/fidelity.md).

Done when the design stylesheet carries what the chosen fidelity needs in both themes. At high fidelity, that means you can reproduce the original pixel-close.

## 4. Diverge on paper first

Follow [references/divergence.md](references/divergence.md). Write all 8 concepts as one line each, run the spread check, and only then build.

Give each concept one grounding principle (UX, UI or psychology), named and explained in a sentence, as [references/divergence.md](references/divergence.md) describes.

Done when 8 concepts pass the spread check, every one still delivers the value from intake, and every one has its principle.

## 5. Build the canvas

Copy [assets/canvas.html](assets/canvas.html) to `<challenge-slug>.html` outside the user's repo: the host's scratchpad if it has one, otherwise the system temp folder. If you must write inside the repo, tell the user the file is untracked. Fill it as [references/authoring.md](references/authoring.md) describes: the design stylesheet, one `<template>` and one `C8.option()` per solution, and, for a flow whose user asked for demos, a scripted demo on each option with steps to play. Keep previews light: plain HTML and CSS first (see "Keep it light" there).

Per option card:
- **Number and name**: a short, memorable name for the move ("Inline chips", "Command palette"), never "Option 3".
- **One line**: what it does differently, in plain words.
- **2 pros, 2 cons**: concrete and specific to this option, about what the user gains or pays (speed, clarity, discoverability, space, effort to build). "Clean look" and "modern" are not pros.
- **UX badge**: the option's grounding principle, shown on hover next to the pros and cons.

Done when all 8 previews render at the chosen fidelity, work by hand from the first click, and every demo (if any) plays through without console errors.

## 6. Check it, then show it

When a browser tool is available, serve or open the file, read the console, press **Play all** when there are demos, try a few previews by hand, toggle the theme, each size and each column count, and look at a screenshot. Fix what breaks.

Then publish it as an Artifact when the host has the Artifact tool, following the host's own artifact rules. The Artifact host wraps pages in its own document, so publish `<challenge-slug>.artifact.html`: a copy with the `<!doctype>`, `<html>`, `<head>` and `<body>` tags removed (their contents stay). Regenerate it from the source file after every change and always publish that same path, so republishing keeps one URL. If the host refuses the stripped copy, publish the full file to the same artifact instead and say so in one line. Without the Artifact tool, hand over the HTML file path and open it if you can.

Done when the canvas is published (or the file is handed over) and you have seen it working. Without a browser, say plainly that it is unverified.

## 7. Hand it over for review

End with a short message, not a question: the canvas link, one line on how the 8 spread out, and an invitation to review it and ask for more ("Tell me which one to push further, what to combine, or what to change"). Name the current "how far" setting and how to change it in the request, for example: "These are at Some departure. Say 'work on 5, stay closer' or 'work on 5, go further' to change that." Don't use the question tool and don't offer buttons: people jump at offered options instead of exploring the canvas. When the challenge started from Figma, you may add that you can put a chosen option into a Figma frame.

If the user has already said what they want next (for example "work on 5"), do that instead of handing over again.

**Next iterations** go into the same file as a new section. `C8.iteration({ from: 5 })` starts Iteration 2: the shell carries #5 over as its first card, marks #5 in Iteration 1 as picked, and collapses earlier iterations. Add 8 new options after it, numbered on from the highest so far (9–16, then 17–24). They keep the picked option's core move and vary everything around it (see [references/divergence.md](references/divergence.md)). The "how far" setting carries over; when the request changes it, pass the new one: `C8.iteration({ from: 5, reach: "Stay close" })`. Don't ask about it. Use the number the user asks for if they give one; otherwise 8. To combine options, pass all of them: `C8.iteration({ from: [4, 7] })`. Republish to the same artifact, then hand it over again the same way.
