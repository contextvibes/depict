# Depict

**One prompt that helps an AI draw diagrams you can act on and disagree with.**

**Goal:** someone who sees only the diagram can do what it was made for.

An AI already knows how to draw a flowchart. What it can't know is your style, and that the arrowheads it
draws vanish in some viewers. And it does not always do what it knows, such as keeping a box short or
marking what it made up itself. Depict holds those things and leaves out the rest.

![How a claim becomes something we accept](examples/fallacies-journey.svg)

*An example of the look, made in several rounds of correction. It is not the direct result of this prompt.*

## How to use it

There are two ways. Both use the same rules, in [PROMPT.md](PROMPT.md), and both give you two files for each
diagram, and a third if you ask for it:

- **The diagram,** as an SVG file. It opens in a browser and is complete by itself. If you get code instead, save it
  as `diagram.svg`.
- **Its stats,** to check the diagram or another version of it: how many items, connections, arrowheads and dashed
  connections it has, every text word for word, and what each colour, mark and icon means.
- **A picture prompt,** only if you ask for one: for an image model, such as Nano Banana Pro, to make a version with
  more finish. It holds every text in your diagram. Depict only writes it. You decide whether to use it.

If you only want the diagram, you can ignore the stats.

### Paste the prompt

1. Open your AI assistant.
2. Paste [PROMPT.md](PROMPT.md), then your text.
3. Say who the diagram is for and what they should be able to do with it.
4. Compare the result with your text, and say where you disagree.

In a coding agent, point it at `PROMPT.md` in this folder, so that it can also open the example pictures.
You can also paste only the prompt. Then the AI can't open an example, and everything below on the gain of 0.5.0
comes from agents that could. We tested pasting with a draft, version 0.2.0, on one model (Claude Sonnet) and two
invented texts. We tried it once more with version 0.3.0, which wrote a picture prompt every time: a chat without
tools gave all three files as blocks of code.

### Install the skill

This folder is also an [agent skill](https://agentskills.io/specification). Its small [SKILL.md](SKILL.md) says
when to use Depict, and tells the agent to read `PROMPT.md` before it draws. As a skill, Depict has a name you can
call, `draw-diagram`, can start by itself, and brings the example pictures along. We have not measured whether it
draws better that way.

1. Put the **whole folder** in the skills folder of your agent, under the name `draw-diagram`. For Claude Code and
   all your projects:

   ```bash
   git clone https://github.com/contextvibes/depict ~/.claude/skills/draw-diagram
   ```

   For another agent or one project, change the last part to a folder from this table. A ZIP from GitHub unpacks
   under another name, such as `depict-main`: rename it. To update this clone, run `git pull` in it. If you changed
   a file that the new version changes too, git refuses and keeps your change: make a new clone, and carry your change
   over. A clone of one version, made with `--branch v0.5.0`, stays at that version, also when `git pull` says
   "Already up to date": make a new clone.

   | Agent | For one project | For all your projects |
   |---|---|---|
   | [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/draw-diagram` | `~/.claude/skills/draw-diagram` |
   | [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/draw-diagram` | `~/.agents/skills/draw-diagram` |

2. Check that your agent knows it. In Claude Code, `/skills` should list `draw-diagram`. We needed no restart.
3. Ask for a diagram in your own words, or call it by name: `/draw-diagram` in Claude Code, `$draw-diagram` in Codex.
   Point it at your text if you have one, and say who the diagram is for and what they should be able to do with it.
4. Compare the result with your text, and say where you disagree.

For Codex we tested only that the folder arrives, not that the skill works there.

**It may also start when you didn't ask for a diagram,** if your question is about how several things hang
together. If you don't want that in Claude Code, add the line `disable-model-invocation: true` under
`name: draw-diagram` in your copy of `SKILL.md`: then it starts only when you type `/draw-diagram`. In Codex, set
`allow_implicit_invocation` to `false` under `policy`, in a file `agents/openai.yaml` in the same folder. Both come from
the documentation; we have not tried them.

The GitHub CLI can do step 1 from a copy on your computer. This is for Claude Code and all your projects; for Codex,
use `--agent codex`:

```bash
gh skill install path/to/depict draw-diagram --from-local --agent claude-code --scope user
```

The CLI writes the path it copied from into the installed `SKILL.md`. It can't install Depict straight from GitHub: we
read in the source of version 2.108.0 that it looks for skills in subfolders only, and this one is at the top. The
source of another installer, `npx skills`, does look at the top, but we have not run it.

### Your own style

Change the colours in `PROMPT.md`, and its part *Look*. The agent takes most of the look from one of two pictures,
`fallacies-journey.svg` and `fallacies-status.svg` in the folder `examples`: put pictures of your own there, under the
same names. If you installed the skill, change the copy in your skills folder.

### Check the picture

Depict guides a model. It does not guarantee the result.

- **A program can check the file:** whether it is valid SVG, and whether it keeps to what `PROMPT.md` says about the
  file itself and about arrowheads.
- **Only someone who looks can check the picture:** whether every box and every arrow is true to your text, and
  whether you can read all of it.

The stats tell you what to look for. But the model that drew the picture wrote them too, so compare the SVG with your
text first.

### Make another version with an image model

You don't need one: the SVG is the exact version. An image model can give it more finish, but it can also lose
an arrow or invent a word. Google says of Nano Banana Pro that small text, fine details and spelling may go
wrong, and that you should always check diagrams
([source](https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/)).

1. Ask for a picture prompt, and read it. It holds every text in your diagram, so whoever runs the image model gets
   those too.
2. Change its paragraph on style if you want another look.
3. Give it to the image model. It needs nothing else.
4. Check the new picture with the stats. Count the items, connections, arrowheads and dashed connections,
   without the legend. The right counts are not enough, so also check:
   - each connection: both ends, which way it points, its label, its colour, and whether it is dashed
   - each item: its group, text, colour, and mark or icon
   - that no text was added

   You can also give the picture and the stats to your assistant, and ask what differs.
5. If something is wrong, ask for a repair and check the whole picture again. A repair can break something else.
   If it stays wrong, use the SVG.
6. Keep the SVG. If something changes, change it there first, and ask for new stats and a new picture prompt.

## Examples

One topic, logical fallacies, in eleven forms. The question picks the form, not the topic.

| The reader asks | Example |
|---|---|
| What kinds of fallacy are there? | [classify](examples/fallacies-classify.svg) |
| How are they connected? | [relate](examples/fallacies-relate.svg) |
| What is a discussion made of, and where do they sit? | [structure](examples/fallacies-structure.svg) |
| Which fallacy is this? | [flow](examples/fallacies-flow.svg) |
| How does a claim become something we accept? | [journey](examples/fallacies-journey.svg) |
| Who says what to whom? | [sequence](examples/fallacies-sequence.svg), an invented conversation |
| Which states can a claim be in? | [state](examples/fallacies-state.svg) |
| What makes one personal attack lead to the next? | [cause](examples/fallacies-cause.svg), a likely pattern, not measured |
| Why does a fallacy not prove the claim false? | [reason](examples/fallacies-reason.svg) |
| How do five lookalikes differ? | [compare](examples/fallacies-compare.svg) |
| Where does this argument stand? | [status](examples/fallacies-status.svg), an invented argument |

They show the look, not what this version of the prompt produces, and not every rule: they don't carry the sentence
that the prompt asks for without a text. In the status example a fault stands on a line, a dashed red one with a
cross, but no step has the mark for a fault. An AI made them with scripts, in several rounds of correction, and most
are older than the prompt. It drew the content from general knowledge, not from one source, and there is no single
agreed list of fallacies.

## What we know, and what we don't

In version 0.5.0 the agent looks at an example picture before it draws, and under the title of an *explain* diagram
stands its main idea. [In a small test](docs/test-2027-01-01-look.md) one person, who also designed the style, saw
four pairs without knowing which was which, and chose its drawings over those of our older skill every time. Four AI
checkers, asked which drawing they would hand over, chose each skill twice. In version 0.4.0 the skill got its name,
`draw-diagram`, and the picture prompt became something you ask for. [We tried both](docs/test-2027-01-01.md) in a
few runs. The results below are of 0.3.0 and the drafts. 1.0 stays reserved until people have shown that they can use
the pictures. [Our tests](docs/test-2026-12-27.md) were small, and only Claude models followed the prompt in them.
The texts and the drawings are not in this repo, so you can't check the results yourself.

**The drafts:**

- One person chose the pictures made with an older, shorter text all four times, also over version 0.1.0 of
  this prompt. That person also designed its style. An AI judge put the same pictures first only once in four.
- Version 0.2.0, built on that text, made pictures that were **more honest, but not easier to use**. All four
  marked their own readings or the gaps in the text; none of the four made without it did. AI readers answered
  as many questions right from its *explain* pictures, and fewer from its *status* pictures: 8 of 10 against
  10 of 10.

**Version 0.3.0, as a skill:**

- Six agents had to say for 50 messages whether they would use it. They were right 291 times out of 300.
- Nine other agents were handed the folder and used it. All nine read `PROMPT.md` before they drew. In a later test 29 of
  30 used it. The other one was among five who were asked for a picture prompt.
- Six of the nine had to draw from a text. A separate checker would hand over five of the six pictures. In the sixth
  one arrow is missing and one points the wrong way, although its maker said that all arrows were right.
- Two had no text to draw from. Their pictures came from what the model knows, and neither said so clearly. So 0.3.0 got
  a rule for that. With it, three of three new pictures say so under the title. **It does not make the content
  right:** nobody checked those three against a source.

**The stats and the picture prompt:**

- The four counts in the stats fitted the SVG code of 33 drawings: the last 22 of one test, and the 11 by 0.3.0 in a
  later one. Before that they were wrong twice. But two of the 33 have arrowheads that nobody can see, because a box
  or a label covers them, and **the stats count those too**. The prompt tells the model to count in the picture as
  well, and that did not prevent it.
- One drawing had an arrowhead that pointed backwards, and its stats did not show that.
- We put one mistake in each of 29 pictures, such as a missing arrow or a changed number. Fresh agents who had
  only the picture and the stats found 27, and called all four correct pictures correct.
- Four agents redrew a diagram from its picture prompt alone, with every word and every arrow right. But they
  were Claude models that wrote an SVG, **not image models**.
- **Expect mistakes from an image model.** We had four pictures of one diagram by Nano Banana Pro, and all four
  had a mistake in meaning. Depict wrote none of the prompts. Two of the pictures came from a prompt with the same
  parts as a picture prompt by Depict.

**What the prompt leaves open.** Agents fill these in differently, so say what you want:

- how to show what is unknown
- whether an ordinary "no" is a dashed red line
- which mark fits a step that waits for someone else
- whether a style of your own also covers the colours of the lines and the icons

**Not tested:**

- A picture prompt written by Depict in an image model, Nano Banana Pro or any other.
- Whether a person can find mistakes with the stats. Only AI readers tried.
- Whether a person can do what a picture was made for, which is the goal.
- Whether 0.5.0 draws better than 0.3.0, 0.4.0 or an AI without it. We compared it with our older skill only.
- Whether a pasted prompt gains from what is new in 0.5.0.
- How often the skill starts by itself, and how well it does in daily use. We tried version 0.4.0
  [four times in Claude Code](docs/test-2027-01-01.md#in-claude-code), beside our older skill.
- Any other client, and models of other companies.
- Installing it from GitHub itself. We tried `git clone` with a copy on the same computer, and an installer such as
  `npx skills` not at all.

[The background](docs/background.md) explains the ideas, the three levels of instruction, and where it all
comes from. It also gives the reasons for the rules in the prompt.

The aim is that a line gets into the prompt only if we have seen a model go wrong without it, or if the
model can't know it. Most lines have not been tested one by one. If you find one that does nothing, that is
worth an issue.

## Related

- [Diffract](https://github.com/contextvibes/diffract) reviews; Depict draws. They share a way of working.
- Depict is not related to [mstone/depict](https://github.com/mstone/depict), an open-source tool with
  the same name.

## License

[MIT](LICENSE)
