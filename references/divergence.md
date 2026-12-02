# Divergence

Crazy 8s fails one way above all: eight restyles of one idea. Spread is the whole point, so plan it before building anything.

## The axes

A solution's **move** is where it sits on these axes. Different moves, not different paint.

| Axis | Ends of the range, for example |
|---|---|
| Interaction model | type · pick from a list · drag · toggle · step through · ask in words · do nothing (automatic) |
| Disclosure | everything visible · on hover · on demand · progressive, step by step · only when relevant |
| Placement | inline · overlay (popover, modal, drawer) · dedicated page · ambient (toolbar, edge, status) |
| Density | one value · summary · full detail |
| Input | keyboard · pointer · shortcut · voice or natural language · none |
| Who acts | user does it · system suggests · system does it and the user reviews |
| Time | before the task · during · after (undo, history) |
| Representation | text · icons · chips and tokens · visual (chart, map, color) · spatial position |

## The plan

Write 8 one-liners before any code:

1. **Original** (or **Baseline** when nothing exists: the most conventional, expected solution).
2–8. Seven new moves.

### Spread check

- Each new option changes **at least two axes** from the original.
- No two new options share the same **primary** axis value. Two "overlay" options are allowed only if they differ on interaction model and who acts.
- At least one option changes **function**, not just UI: it reaches the value by a different route (the system does it, the task is removed, it moves earlier or later in the flow).
- Every option still delivers the value from intake. Name how, in a few words, next to each one-liner.
- The "how far" answer from intake sets the spread:
  - **Stay close**: options reuse the existing components and tokens and differ in flow, arrangement and behavior.
  - **Some departure**: at most two options introduce a pattern the design system doesn't have.
  - **Go far**: at least two options break from the design system where the idea needs it.
  - **Anything goes**: at least two options a stakeholder would call surprising, including ones that remove the UI altogether.

Swap any option that fails, then re-run the check.

### Grounding principle

Give each concept the one principle it leans on most, so the designer can explain the choice to others. Name it and say in one sentence how this option applies it. Draw from UX laws and heuristics (Hick's law, Fitts's law, Jakob's law, Miller's law, Tesler's law, the Doherty threshold, progressive disclosure, recognition over recall, error prevention, consistency, Nielsen's heuristics), UI principles (visual hierarchy, proximity and grouping, affordance and signifiers, feedback), and psychology (cognitive load, anchoring, default effect, loss aversion, the peak-end rule, the Zeigarnik effect). Pick what genuinely drives the option; don't decorate it. Two options may share a principle only if they apply it differently.

Restyles (color, radius, shadow, font only) never count as a new move. Fold a good visual idea into whichever option it suits.

## Next iterations

The picked option is carried into the new iteration as its first card, and stays marked in the earlier one. The next 8 new options:

- keep the favorite's **primary** move (the axis that made it the favorite);
- vary its secondary axes, edge cases, states and details: empty, error, many items, first-time use, touch, keyboard path;
- may borrow the strongest part of another option on the canvas ("#4 with #7's suggestions").

The spread check still applies, measured against the favorite instead of the original, at the iteration's own "how far" setting: the previous one unless the user's request changes it. When the user asks to combine two options, both are carried over and the 8 explore different mixes of them.
