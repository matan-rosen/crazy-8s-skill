# Intake

Six questions, asked **one at a time**, each with 2–4 options. Wait for each answer before writing the next question: an answer often changes what the next one should offer.

Use the host's question tool (in Claude Code, `AskUserQuestion` with one question per call). Without one, ask in chat with numbered options and "or tell me something else".

## Writing the options

Every question and every option is written for the challenge on the table. Options come from what you already know: the conversation, the code, the screen. Generic options ("Power users", "Mobile") are a sign you skipped reading.

- Put your best guess first and mark it "(Recommended)".
- Give each option a one-line description that says what choosing it changes in the 8 solutions.
- When the conversation already answers a question, turn it into a confirmation: the known answer as the first option, one or two plausible corrections after it.
- When the conversation already answers four or more of the six, confirm them together in one message and ask only the rest one at a time.

## The six questions

### 1. The original

What exists today, and where it lives. Options name the concrete candidates you found: the file path of the component, the route of the page, the Figma frame, "the screenshot above", or "nothing yet, start from a baseline". If the type (component, layout or page) is ambiguous, let the options settle it ("Just the search field" vs "The whole filter bar").

*Example, for a search box:* "Which search box are we exploring?" → `components/search-box` (the one in progress) · the older search field used in tables · the global search in the top bar.

### 2. The user and the value

Who uses it, and what they must still get out of it whichever solution wins. This answer is the fixed point of every option. Options are value statements specific to the challenge, not personas.

*Example:* "What must every option keep for the user?" → find a row in a long table in seconds · narrow results without leaving the page · see what they're filtering by at a glance.

### 3. Fixed and free

What may not change, and what is open. Options are real constraints you saw: the space it has to fit, the data available, the platform, an API that can't move, the design system's existing components.

*Example:* "What has to stay as is?" → fits the current 40px toolbar slot · same filtering API, UI is free · nothing, the whole pattern is open.

### 4. The range

How far the 7 new options may travel from the original. Options are phrased with this challenge's own extremes.

*Example:* "How wild should the 8 be?" → refinements of a text field (shape, chips, suggestions) · a mix, up to replacing typing with picking · anything that finds the row, including no search field at all.

### 5. Fidelity

How finished the 8 previews should look, traded against how long the run takes. This is the one question with fixed options. Only the descriptions change: name what this challenge's previews would actually contain at each level.

- **High fidelity**: the real product. Real tokens, icons, states and content. Takes the longest.
- **Mid fidelity**: real fonts, spacing and layout in grayscale with one accent. About half the time.
- **Low fidelity**: wireframe boxes and labels. Fastest; good for comparing ideas before investing in any.

Mark the recommendation by type: High for a component, Mid for a layout, Low for a page or a flow. Eight high-fidelity pages are heavy to build and to compare; go top-down, and raise the fidelity in a later iteration once the direction is clear.

*Example:* "How finished should the 8 Searchbox previews be?" → High: the real field with its focus ring, spinner, × and a live list · Mid: grayscale field and list, typing demos · Low: boxes and labels, the idea only.

What each level means in practice is in [fidelity.md](fidelity.md).

### 6. Demos

Whether each preview gets an automatic, scripted demo, traded against time. Fixed options; only the descriptions change, naming the moment this challenge's demos would show.

- **Automatic demos (Recommended)**: clicking a preview plays a short scripted demo with a fake cursor, and Play all and Loop run every demo at once. Previews stay usable by hand afterward. Takes more time.
- **No demos**: previews are live from the start, and the viewer tries each one by hand. Faster.

*Example:* "Should the 8 Searchbox previews demo themselves?" → Automatic demos: each one types "pay" and narrows the list on click · No demos: you type into each one yourself.

## Done when

You hold six answers and can say, in one sentence each: what the original is, the value every option keeps, what's fixed, how far to go, at what fidelity, and whether previews demo themselves.
