# Changelog

The version of Depict is in the first lines of [PROMPT.md](PROMPT.md).

## 0.5.0, 1 January 2027

The agent now looks at an example before it draws. In a blind choice between four pairs, one person, who also
designed the style, chose these drawings over those of an older skill of ours four times out of four. Four AI checkers,
asked which drawing they would hand over, chose each skill twice.

**If you have 0.3.0,** the version published before this one, read [0.4.0](#040-1-january-2027) too: the skill has a new
name, and an update takes more than a `git pull`.

- **Changed:** the agent opens one example picture before it draws, or two if you ask for both types.
  [SKILL.md](SKILL.md) and step 3 of the prompt say which: `fallacies-journey.svg` for *explain*,
  `fallacies-status.svg` for *status*. Before, this was the last sentence of the part *Look*, and optional, and most
  agents skipped it.
- **New rule:** under the title of an *explain* diagram stands its main idea. What is not from the text now goes to the
  bottom, in small type, and only if there is something to say. Check the line at the bottom: in one of four drawings
  it was wrong.
- **Changed:** the prompt gives the two colours of the icons, and says that names and labels are bold.
- **New rule:** to change a diagram, the agent starts from its SVG, does only what you ask, and leaves the rest as
  it was.
- **Changed:** without a text, the sentence that says so comes after the main idea or the date. Before, two rules wanted
  the same line.
- **Changed:** the agent checks the label of each arrow too, looks at the whole picture, and gives the SVG and its stats one
  name.
- **New:** the README says what the prompt leaves open, and more of what we did not test.
- **New:** [test notes](docs/test-2027-01-01-look.md).

**If you have a style of your own,** replace those two example pictures, under the same names.

## 0.4.0, 1 January 2027

Never published by itself: these changes come with 0.5.0.

- **The skill has a new name: `draw-diagram`.** It was called `depict`, which did not say what it does. The project and
  the prompt are still called Depict. A skill must have the same name as its folder, so this update takes more than
  a `git pull`:
  1. Install it again, as `draw-diagram`, by the steps in the [README](README.md#install-the-skill).
  2. Carry over what you changed in your old copy, such as your own colours.
  3. Delete the folder `depict`.

  If you cloned it as the README says and changed nothing, you can also rename the folder `depict` to `draw-diagram` and
  run `git pull` in it. In a clone of one version, made with `--branch v0.3.0`, that does not work: git refuses, or
  says "Already up to date", and the skill stays at 0.3.0. Install it again.
- **Changed:** you get a picture prompt only if you ask for one. Before, Depict wrote one for every diagram. It holds
  every text in the diagram, so whoever runs the image model gets those too. You still get the SVG and its stats every
  time, also when you ask for a picture prompt.
- **New:** [test notes](docs/test-2027-01-01.md) on both changes.

The drawing rules are those of 0.3.0, word for word.

## 0.3.0, 27 December 2026

The first release. The drawing rules are those of the last draft, 0.2.2, word for word, with one added. 1.0 stays
reserved until people have shown that they can do what a picture was made for.

- **New rule:** without a text to draw from, the picture must say under its title that it comes from an AI's general
  knowledge. Before, two of two such pictures did not say so clearly.
- **New:** Depict hands over three files instead of one. Next to the SVG you get its stats, to check a picture with, and
  a picture prompt, for an image model such as Nano Banana Pro. Depict only writes that prompt.
- **New:** [SKILL.md](SKILL.md), so that you can install this folder as an agent skill. It says when to use
  Depict, also for a picture prompt, and points to `PROMPT.md`. It holds no drawing rules.
- **New:** the README explains both ways to use Depict, how to check a picture, and how to use an image model.
- **New:** [test notes](docs/test-2026-12-27.md) on the skill: when it starts, whether agents read the prompt
  first, and which ways to install it work. Also on the stats and the picture prompt.

## Before the first release

0.1.0, 0.2.0, 0.2.1 and 0.2.2 were drafts and were never published. We tested 0.1.0 and 0.2.0; the
[test notes](docs/test-2026-12-27.md) say what we learned.
