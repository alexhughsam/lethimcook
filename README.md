# lethimcook

A weekly meal-idea app for two, built by pointing Fable 5 at [`PROMPT.md`](PROMPT.md).

To kick off the build: open a fresh Fable 5 (Claude Code) session in this repo and paste the contents of `PROMPT.md` verbatim. It will ask one batch of questions about your tastes and the channels you follow, then run on a build → grade → fix loop until independent graders can't fail it anymore.

The prompt follows the goal-not-steps approach from ["How I Prompt Fable"](https://workbench.md/pub/IbaCrTjLJT?key=uQOQ2NPO3TTUSXyYDjyLf): it fixes the goal, the house rules, and a hard bar for "done", and leaves stack, architecture, and design decisions to the model.
