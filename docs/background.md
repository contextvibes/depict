# Background: what a diagram is for

This page is for people. It explains the ideas behind [PROMPT.md](../PROMPT.md). A model does not need
it to draw.

## The goal

**Someone who sees only the diagram can do what it was made for.** That makes it checkable: show it to
someone without explaining, and see if they can.

A diagram can beat a text because it puts together what belongs together. The reader has to search less,
and sees some conclusions instead of working them out. Larkin and Simon made this case in 1987, and
added the warning in their title: *sometimes*. It depends on the diagram and on what the reader already
knows. If a sentence or a table does the job as well, don't draw.

## Two uses

| | To explain | To think with |
|---|---|---|
| The thinking is | settled | still open |
| The reader can | do the next step | disagree, and say where |
| It is good when | nobody has to ask what it means | it raises the right question |
| Doubt is | mostly solved before drawing | easy to find in the picture |

The second use is easily forgotten. Drawing puts a thought outside your head, where you and others can
look at it (Tversky, 2011). It forces choices that a sentence can glide over: what comes first, what
happens on a "no", who acts. It shows where something is missing or does not fit. It does not show
whether something is true: a wrong idea can make a very tidy diagram.

With an AI this matters more. A finished picture is easily taken for your own thinking. It is yours once
you can explain it without looking, point out what is wrong, or draw it differently and say why. **AI
helps you think when it gives you something to disagree with.**

## Three levels of instruction

Every line in a prompt costs attention. So we aim to give each line one test: *would the model get this
wrong without it?*

| Level | What it is | In the prompt? |
|---|---|---|
| **Knows and does** | choosing a form, laying out a flow, drawing lanes | No |
| **Knows, but does not always do** | keeping boxes short, saying which readings are its own | One line each, once we have seen it go wrong |
| **Can't know** | your style, your setup, that arrowheads vanish in some viewers | Yes. This is what a prompt is for. |

The levels move. What a model does not do today, the next one may do unasked. Test again with a new
model, and take out what it no longer needs.

## Why each rule is in the prompt

The prompt holds everything the model must do to draw. The reasons are here, because a model that gets only the
prompt never sees this page. **Seen** means we saw it go wrong in [our tests](test-2026-12-27.md). **Reasoned** means
we think it matters but have not seen it fail; those are the first to try leaving out. **Review** means a review of
a draft found it. **Style** is taste, which a model can't know.

| Rule | Why | Basis |
|---|---|---|
| A standalone file with real text | It opens anywhere, and the text can be searched and changed | Reasoned |
| Two types, never mixed | Colour and lines mean something else in each | Reasoned |
| *Explain* covers every question that is not about status | A review found that "how do these differ?" fitted neither type | Review |
| List first, draw only what is on the list, show unknowns | A picture hides an invented link better than a sentence does | Reasoned |
| Without a text, say so under the title | Two of two pictures drawn without a text did not clearly say that the content came from the model | Seen |
| To change a diagram, leave the rest as it was | The steps describe a new drawing. One agent that had to repair a picture also changed the person's text. Another gave a diagram with a look of its own four icons nobody had asked for | Seen |
| The sentence on general knowledge comes after the main idea or the date | Two rules wanted the same line, and no order was given | Review |
| Render and look | Wrong arrows and hidden text show only in the picture. It is no guarantee: one agent looked, and still did not see that one arrow was missing and one reversed | Reasoned |
| Look at all of it | Two of six agents, and later three of five, first saw only a part of their picture. On a Mac, Quick Look cuts off a wide one; `sips -s format png name.svg --out name.png` shows all of it | Seen |
| Check the label of an arrow too | One label said less than the text, and the agent did not notice | Seen once |
| Say so if you can't render | Otherwise a checked and an unchecked picture look the same | Review |
| Say what you added and left out | The reader can then disagree with it | Reasoned |
| Delete an old status diagram | It still looks current when it no longer is | Reasoned |
| The SVG and its stats, also if asked for one file | Two agents left files out, because the person had asked for one picture or one prompt | Seen |
| One name for the SVG and its stats | Five agents named the stats in three ways | Seen |
| A picture prompt only if asked for | It holds every text in the diagram, and whoever runs the image model gets those. In two places where we use Depict we had added this rule by hand | Reasoned |
| A name and one line in each box, each thing once | The fuller pictures were not chosen | Seen, weakly |
| Open one example before drawing, and which one | The example shows the look better than words do. When it was the last sentence of *Look*, and optional, six of nine agents did not open one with 0.3.0, and six of eight with 0.4.0. When only the prompt named the picture, two of four took another one, by its file name | [Seen](test-2027-01-01-look.md) |
| The main idea under the title of an *explain* diagram | Without the rule, that line went to what was not from the text, or even said that nothing was added | [Seen](test-2027-01-01-look.md) |
| One sentence on what is not from the text | One conclusion had no mark; notes at every box confused the judge | Seen |
| That sentence at the bottom, in small type | Under the title it took the place of the main idea | [Seen](test-2027-01-01-look.md) |
| Written without "I" or "my" | Readers asked who "I" was | Seen |
| Explain every icon | A person icon was left unexplained twice | Seen |
| Arrowheads as their own shapes | They vanished in one viewer | Seen |
| Number steps only if the text gives an order | A reader found invented numbers easy to misread | Seen once |
| The date of the text | An old text drawn today would look current | Review |
| Named status marks, also for "stopped" | Two drawings of one text chose different ones | Seen |
| The known cause, then the unknown | A picture said "not known" where the text gave half of the cause | Seen |
| The colour of a line shows only status | One colour can't mean two things | Reasoned |
| Colours, font, borders, icons, no motion | The look of whoever made Depict | Style |
| Count in the picture, then in the code | An agent counted an arrow that a panel hides in the picture | Seen once. Two later agents did it again, with this rule |
| Stats name each item's group, and its mark or icon | A swapped icon could not be found with stats that left it out, and most stats did not say which group an item is in | Seen |
| Smallest text, width and contrast | They show whether the text can still be read when the picture is small | Reasoned |
| Stats give the way an arrowhead points | One pointed backwards, and the stats of that drawing did not show it | Seen once |
| Write the picture prompt last, from the SVG | One agent skipped the SVG, so there was nothing to check its numbers against | Seen once |
| Leave nothing out, say nothing twice | The image model gets only this text. The first ones said things twice and were up to 1400 words long | Seen |
| Give the route of each connection | In a prompt made without Depict, a text stood where a line had to run. The image model left that line out, and in its next picture led it into another line | Seen once |
| One idea, one meaning per colour, places, nothing added, the counts at the end | They come from that same prompt, whose picture had the look we wanted, and Google advises much of the same. They did not prevent mistakes: the image model still lost a line and added two texts | Reasoned |
| More finish than the SVG | Otherwise there is no reason to use an image model | Reasoned |

## Why the stats, and a picture prompt if you ask

An SVG is exact: you can search it, change it and check it. An image model can give a picture more finish, but
it can also lose an arrow or invent a word. So the SVG stays the exact version, the picture prompt asks for the
finished one, and the stats let you compare the two.

Version 0.3.0 wrote a picture prompt for every diagram. But it holds every text in the diagram, and a diagram can hold
things that should not go to an outside image model. So since 0.4.0 you have to ask for it.

The stats have a limit. They come from the model that drew the picture, so they tell you whether a new version
matches the SVG, not whether the SVG is true to your text. We tried to change that by asking for an outline in
words before the drawing. Most agents drew first anyway, and asking gave no fewer mistakes, so
[we left it out](test-2026-12-27.md#an-outline-before-the-drawing-tried-and-left-out).

## Why there is a skill file too

[SKILL.md](../SKILL.md) is a way in to the prompt, not a second copy of it. It adds what a pasted prompt can't have:
a name to call, a description from which an agent decides when to use Depict, a way to install it, and the example
pictures beside it. When to start belongs to the third level above: a model can't know it. We have not measured
whether the drawings get better by it.

It names the example picture to open, as the prompt does too, because agents pick a picture while they are still
reading. It holds no rules for the drawing itself, so there is one set of rules to keep, and the prompt still works
when you paste it on its own. The price is an extra step: the agent has to open `PROMPT.md` itself. In
[our test](test-2026-12-27.md#whether-the-agent-reads-the-prompt) all nine agents did.

## Questions that help people

[Our test](test-2026-12-27.md) did not show that the model needs these, so they are not in the prompt.
They did help us think.

**What does the reader want to know?** The question picks the form, not the topic. One topic can need
several.

| The reader asks | Form |
|---|---|
| What kinds are there? | [classify](../examples/fallacies-classify.svg) |
| How are they connected? | [relate](../examples/fallacies-relate.svg) |
| What is it made of? | [structure](../examples/fallacies-structure.svg) |
| What happens next? | [flow](../examples/fallacies-flow.svg) |
| How does a wish become a result, and who answers for each stage? | [journey](../examples/fallacies-journey.svg) |
| Who does what with whom, in what order? | [sequence](../examples/fallacies-sequence.svg) |
| Which states can one thing be in? | [state](../examples/fallacies-state.svg) |
| What makes it happen, and what holds it back? | [cause](../examples/fallacies-cause.svg) |
| Why must this be so? | [reason](../examples/fallacies-reason.svg) |
| How do these differ? | [compare](../examples/fallacies-compare.svg) |
| Where do we stand? | [status](../examples/fallacies-status.svg) |

One picture can mix several forms: it can group mistakes, follow each one to its fix, and line them up to
compare. The list helps you find the question; it does not sort pictures into eleven kinds.

We came to this list by reasoning and by sorting diagrams we already had. It is not proven complete.
Real places, such as a map or a floor plan, are missing, and amounts belong in a chart.

**What should I look for?** A lens finds questions, never facts.

| Lens | Looks for |
|---|---|
| First principles | what must be true |
| Domain-driven design | borders, names, who owns what |
| Systems thinking | loops, what builds up, delays |
| People | who wants, does or feels it |
| Risk | what can go wrong |
| Value | what it is worth and what it costs |
| Gap | what is missing between what we want and what is true, against a stated target |

**What did I forget?** Go through why, what, how, where, who and when, and add only what this reader
needs. **Is what I drew right?** Can it go, does it use the source's word, is it said only once, and
does every choice show all its ways out? These last four come from the lenses Subtract, Name, Truth and
Variety in [Diffract](https://github.com/contextvibes/diffract).

## Where the ideas come from

Little here is new. What we add is the selection, and the aim to keep only what a test shows is needed. The table above
says which rules have not had that test.

| Idea | Source |
|---|---|
| A diagram helps by making search and recognition easier, sometimes | J. H. Larkin and H. A. Simon, "Why a Diagram is (Sometimes) Worth Ten Thousand Words", *Cognitive Science* 11 (1987), 65–99 |
| Drawing puts thought outside the head, where it can be explored | B. Tversky, "Visualizing Thought", *Topics in Cognitive Science* 3 (2011), 499–535 |
| The look of a notation deserves as much care as its meaning | D. L. Moody, "The 'Physics' of Notations", *IEEE Transactions on Software Engineering* 35:6 (2009), 756–779 |
| Lenses, the four checks, publishing what failed | [Diffract](https://github.com/contextvibes/diffract) |

We checked that these papers exist and what their summaries say. We have not checked every sentence here
against their full text.
