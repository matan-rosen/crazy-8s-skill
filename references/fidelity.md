# Fidelity

The user picks the level in intake question 5, and whether there are demos in question 6. The canvas around the previews never changes; only the previews do. With demos on, each level's demo is described below; with demos off, skip them and make every preview work by hand.

## High fidelity

The previews look like the real product.

- Tokens from the source: exact colors, font family, sizes, weights, line heights, spacing, radii, borders, shadows, motion durations and easings.
- Geometry from the code, not from eyeballing: read the style files and resolve each class or variable to its value.
- Icons copied from the project's icon set as inline SVG. When there is no icon set, use simple, consistent 1.5px-stroke icons and say so in the description.
- Real states the demo passes through: hover, focus, filled, loading, empty, error — whatever the challenge touches.
- Real content: plausible labels and data from the product's domain, never lorem ipsum.
- Demos walk through the real states, and previews work by hand once the demo ends.

**Layouts and pages:** the regions the challenge is about are high fidelity as above. The surrounding shell, nav and secondary content use real structure and real neutral tokens, with content as blocks and short real labels.

## Mid fidelity

- Real font, type scale, spacing and proportions; grayscale from the design system's neutral tokens, with one accent only on what the challenge is about.
- Real labels and headings; content as blocks and lines with a few real words where they carry meaning.
- Demos show only the one moment that makes the option different (typing, a panel opening, content reflowing).

## Low fidelity

- Wireframe: boxes, lines and short labels in the system font, two grays and one accent.
- Real proportions only where they decide the idea (a sidebar's width, a field's place in a toolbar).
- Demos are one step at most.
- Pros and cons still get the same care; at this level they carry most of the comparison.

## Stage

Components: their real size plus room for overlays such as a dropdown, on their real surface color (at low fidelity, a plain neutral surface in both themes). Layouts and pages: the product's real viewport, default 1280 × 800.

## Dark mode

Use the product's dark tokens when it has them. When it has none, derive a dark set from the light one (raise surfaces, keep contrast at WCAG AA) and add "Dark theme derived" to the canvas description.

## Fonts

Load the product's font from Google Fonts when it's there (a `<link>` in the canvas head). Otherwise use the closest system stack and note it in the description.
