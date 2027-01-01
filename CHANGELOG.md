# Changelog

The version of Depict is in the first lines of [PROMPT.md](PROMPT.md).

## Not released yet

- **The skill has a new name: `draw-diagram`.** It was called `depict`, which did not say what it does. The project and
  the prompt are still called Depict, and no drawing rule changed. If you installed it as `depict`, rename that folder
  to `draw-diagram` and run `git pull` in it: a skill must have the same name as its folder.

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
