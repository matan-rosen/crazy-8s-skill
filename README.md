# Crazy 8s

A Claude Code skill for design exploration. Describe a design challenge (a component, a layout or a full page), say "crazy 8s", and Claude builds one interactive canvas with 8 solutions: your original plus 7 that are different in kind, all delivering the same value to the end user.

![A typed prompt, "Hi Claude, run the Crazy 8s skill", turns one button into a grid of 8 different takes on it](assets/demo.png)

Each option has:

- a number and a short name
- a one-line description
- 2 pros and 2 cons
- a live preview that demos itself on click and is usable afterward

The canvas has a light/dark switch, x1 / x2 / x3 sizes, a column count that starts from the design's real size, Play all and Loop. Each option's description ends with a small UX badge: hover it for the principle behind the idea. Your size and column choice are remembered between iterations. When you ask to push one option further, the next 8 arrive as a new iteration on the same canvas, starting from your pick, with earlier iterations collapsed.

## Install

Clone it into your Claude Code skills folder:

```bash
git clone https://github.com/matan-rosen/crazy-8s-skill.git ~/.claude/skills/crazy-8s
```

Then, in Claude Code, talk about the thing you're designing and say "crazy 8s".

Canvases run in current Chrome, Edge and Safari, and Firefox 126 or later (they use CSS `zoom`).

## How a run goes

1. **Pin the challenge** from what you were just discussing.
2. **Six questions, one at a time**, each with options written for your challenge: the original, the value every option keeps, what's fixed, how far to go, fidelity (high, mid or low), and whether previews demo themselves.
3. **Ground it in the real product**: Claude reads your code, tokens and design-system docs, or a Figma link or screenshot.
4. **Diverge on paper**: 8 one-line concepts that pass a spread check.
5. **Build** the canvas from `assets/canvas.html`.
6. **Check and publish**: as a claude.ai Artifact when available, otherwise as a local HTML file.
7. **Review it** and ask for the next iteration when you're ready: "work on 5", "combine 2 and 6".

## Files

- `SKILL.md`: the steps Claude follows.
- `references/intake.md`: the six intake questions.
- `references/divergence.md`: how options stay different, and how follow-ups build on a favorite.
- `references/fidelity.md`: what high, mid and low fidelity mean.
- `references/authoring.md`: how to fill the canvas, the demo helpers, and what the shell already does.
- `assets/canvas.html`: the canvas shell.

Stay creative, believe in your craft.

Made by [Matan Rosen](https://www.linkedin.com/in/ux-ux/).
