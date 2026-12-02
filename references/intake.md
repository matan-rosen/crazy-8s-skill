# Intake

Five questions, six for a flow, asked **one at a time**, each with 2–4 options. Wait for each answer before writing the next question: an answer often changes what the next one should offer.

Use the host's question tool (in Claude Code, `AskUserQuestion` with one question per call). Without one, ask in chat with numbered options and "or tell me something else".

## Writing the options

Every question and every option is written for the challenge on the table. Options come from what you already know: the conversation, the code, the screen. Generic options ("Power users", "Mobile") are a sign you skipped reading.

- Put your best guess first and mark it "(Recommended)".
- Give each option a one-line description that says what choosing it changes in the 8 solutions.
- When the conversation already answers a question, turn it into a confirmation: the known answer as the first option, one or two plausible corrections after it.
- When the conversation already answers most of them, confirm those together in one message and ask only the rest one at a time.

## The questions

### 1. The original

What exists today, and where it lives. Options name the concrete candidates you found: the file path of the component, the route of the page, the Figma frame, "the screenshot above", or "nothing yet, start from a baseline". If the type (component, layout or page) is ambiguous, let the options settle it ("Just the search field" vs "The whole filter bar").

*Example, for a search box:* "Which search box are we exploring?" → `components/search-box` (the one in progress) · the older search field used in tables · the global search in the top bar.

### 2. The user and the value

Who uses it, and what they must still get out of it whichever solution wins. This answer is the fixed point of every option. Options are value statements specific to the challenge, not personas.

*Example:* "What must every option keep for the user?" → find a row in a long table in seconds · narrow results without leaving the page · see what they're filtering by at a glance.

### 3. Fixed and free

What may not change, and what is open. Options are real constraints you saw: the space it has to fit, the data available, the platform, an API that can't move, the design system's existing components.

*Example:* "What has to stay as is?" → fits the current 40px toolbar slot · same filtering API, UI is free · nothing, the whole pattern is open.

### 4. How far to go

How far the 7 new options may depart from the original design and from the design system. Ask it in plain words: "How far should the 7 new options depart from the original [thing] and from your design system?" Four levels; the descriptions name what each means for this challenge:

- **Stay close**: same components and tokens; only the flow and arrangement change.
- **Some departure**: mostly the design system, with a few new patterns where they earn it.
- **Go far**: ignore the design system where an idea needs it.
- **Anything goes**: including no [thing] at all, as long as the value holds.

Recommend Stay close or Some departure for a component in an existing product, and Go far for a new layout or page. When there is no design system, the question is only about the original.

The answer is the canvas's `reach`, shown in its header. It carries over to every iteration until the user changes it in a request ("work on 5, stay closer"); never ask it again as a question.

*Example:* "How far should the 7 new options depart from the search field and from your design system?" → Stay close: the same input and chips, new ways to arrange them · Some departure: a picker or a command bar built from existing parts · Go far: new patterns where they help · Anything goes: including finding the row with no search field at all.

### 5. Fidelity

How finished the 8 previews should look, traded against how long the run takes. This is the one question with fixed options. Only the descriptions change: name what this challenge's previews would actually contain at each level.

- **High fidelity**: the real product. Real tokens, icons, states and content. Takes the longest.
- **Mid fidelity**: real fonts, spacing and layout in grayscale with one accent. About half the time.
- **Low fidelity**: wireframe boxes and labels. Fastest; good for comparing ideas before investing in any.

Mark the recommendation by type: High for a component, Mid for a layout, Low for a page or a flow. Eight high-fidelity pages are heavy to build and to compare; go top-down, and raise the fidelity in a later iteration once the direction is clear.

*Example:* "How finished should the 8 Searchbox previews be?" → High: the real field with its focus ring, spinner, × and a live list · Mid: grayscale field and list, typing demos · Low: boxes and labels, the idea only.

What each level means in practice is in [fidelity.md](fidelity.md).

### 6. Demos (flows only)

Ask this only when the challenge is a flow: several steps or screens in a row. Components, layouts and pages skip it and get no demos; their previews are live, and people try them by hand.

For a flow, ask whether each one plays through on its own. Two options, neither marked recommended; only the descriptions change, naming the steps this flow's demos would show.

- **Demo each flow**: a play button on each card runs the steps with a fake cursor, and Play all runs them together. The preview stays usable by hand. Takes more time.
- **No demos**: you step through each flow by hand. Faster.

*Example:* "Should each checkout flow play through on its own?" → Demo each flow: the cursor adds an item, opens the cart and pays · No demos: you click through each one yourself.

## Done when

You hold five answers, or six for a flow, and can say, in one sentence each: what the original is, the value every option keeps, what's fixed, how far to go, at what fidelity, and, for a flow, whether it demos itself.
