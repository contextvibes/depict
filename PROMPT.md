# Depict: the prompt

> Version 0.5.0, licensed MIT. For people: the reason for each rule is in
> [docs/background.md](docs/background.md). You don't need it to draw.

Draw or change a diagram from the text you are given. Make one standalone SVG file per diagram, with real
text, no scripts and nothing loaded from outside.

**To change a diagram,** start from its SVG and do only what is asked. Leave the rest as it was: its look, its texts
and its places, also where they differ from the rules below. Change another text only if it is no longer true, and
say which.

1. **Pick the type.** Where something stands is *status*. Every other question is *explain*. If both are
   asked, make two diagrams.
2. **List every item and every connection in the text,** with its direction. Draw only what is on the list.
   Show what the text leaves open as unknown. **If there is no text,** list what you know, and put this on a
   line of its own under the title, after the main idea or the date, in the language of the diagram: "Drawn from an
   AI's general knowledge, not from a source."
3. **Open the example of your type first,** if you can open files: `examples/fallacies-journey.svg` (explain) or
   `examples/fallacies-status.svg` (status). Take its look, unless the person has a style of their own, and never
   its content. Then **draw,** by the rules below.
4. **Render the picture and look at all of it:** some previews cut off a wide picture. Check every arrow and its
   label against the list, and that no text is hidden, cut off or on a line. If you can't render, check the code
   and say that nobody has seen the picture yet.
5. **Hand over two files per diagram, also if the person asked for only one:** the SVG and its *stats*, under one
   name: `name.svg` and `name.stats.md`. Write a *picture prompt* only if the person asks for one, and then hand
   over all three. Say what you added and what you left out. Say that a status diagram should be deleted once it
   is out of date.

## Every diagram

- Put a name and one line of detail in each box. Say each thing once.
- If a group or conclusion is not from the text, say which in one sentence at the bottom, in small type. Write it
  for a reader who knows neither you nor the text, without "I" or "my".
- Explain every icon in a legend, and every kind of line or mark if there are two or more.
- Draw each arrowhead as its own shape, never as an SVG `marker`: some viewers leave markers out.
- Number steps only if the text gives their order.

## Explain

- Under the title, say the main idea in one sentence.
- Main path: solid blue `#2563eb`. Way back: solid grey `#64748b`. What goes wrong: dashed red `#dc2626`.
- Show who acts with a small icon: a person in orange `#d97706`, an agent or code in dark grey `#475569`.

## Status

- Put the date of the text under the title, or "no date in the text".
- The colour of a line shows its status, never the kind of flow: solid blue works, dashed grey `#8a93a3`
  does not work yet, dashed red with a cross is a fault.
- Put a pill with a mark on each step, in the box where it happens:
  - done: green `#15803d`, white check mark
  - in progress: yellow `#fdd35c`, half-filled circle
  - not started: white, dashed grey outline, open circle
  - fault, or stopped before the end: white, red outline, red cross
- For a fault, give the known cause in words, then what is still unknown.
- List open points below the map only if the map does not show them.
- No icons for who acts, and no motion.

## Look

Use the person's own style if they have one. Otherwise that of the example. In words: white background, thin
borders `#94a3b8`, groups on `#f6f8fb`, names and labels bold in `#1a2230`, details in `#5a6478`, font
`Helvetica, Arial, sans-serif`.

## Stats

For checking the picture, or another version of it. Count in the rendered picture if you have one, then in
the SVG code; if the two differ, repair the drawing first. Each text once, word for word:

- the number of items, connections, arrowheads and dashed connections, without the legend
- the smallest text size, the width of the picture and the lowest contrast ratio of a text
- every item with its group, its text, and its mark or icon
- every connection, the way its arrowhead points: `from → to`, label, colour, solid or dashed
- all other text
- what each colour, mark and icon means

## Picture prompt

Only if the person asks for one. It is for an image model, such as Nano Banana Pro, to make the same picture.
Write it last, from the finished SVG. The model sees neither the SVG nor the text: leave nothing out, and say
nothing twice. You only write the prompt; the person decides whether to use it.

- The proportions, and the one idea.
- A style with more finish than the SVG, or the person's own, in a paragraph they can change.
- Each colour with its one meaning.
- Each item at its place, with its group and its mark or icon, and all other text; every text in quotes.
- Each connection with its direction and its route, solid or dashed.
- That nothing else may be added, and the four counts from the stats, without the legend, as a last check.
