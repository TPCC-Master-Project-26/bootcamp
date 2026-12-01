# Lesson 2: Pull requests and merge conflicts

In real projects, several people change the same files at the same time.
Usually git combines their work by itself. When two people change the **same
line** in different ways, git can't know which version is right, and you get a
**merge conflict**. In this lesson you cause one on purpose, see it on GitHub
and resolve it yourself.

## What you will learn

- **Pull request (PR):** a request to merge one branch into another, where
  others can review the changes first.
- **Base branch:** the branch a pull request merges *into*. It isn't always
  `main`.
- **Merge conflict:** what happens when two branches change the same line
  differently, and how to fix it.
- **Conflict markers:** the `<<<<<<<`, `=======` and `>>>>>>>` lines git uses
  to show both versions.

## Before you start

Finish [lesson 1](../01-first-commit/). Open the `bootcamp` folder in your AI
agent.

## Start

Type this to your agent:

> start lesson 2

The lesson goes like this:

1. **You** run the **Set up lesson 2** workflow on GitHub. It creates a branch
   called `practice/<your-username>` where a pretend teammate has already
   changed the team motto in [`team-motto.md`](team-motto.md).
2. Your agent creates `lesson-2/<your-username>`, sets the same motto line to
   your own idea, commits and pushes it after you approve.
3. **You** open a pull request on GitHub, with `practice/<your-username>` as
   the base branch. GitHub tells you there is a conflict.
4. **You** resolve the conflict on GitHub, keeping both ideas in one motto.
   Your agent explains what you're looking at, but you do the editing.
5. **You** merge the pull request into `practice/<your-username>` (not `main`).

## How you know you passed

A check called **Check lesson 2** runs every time your `lesson-2` branch
changes. It shows on your pull request.

- Right after your first push it fails with "Not finished yet". That's
  expected: you haven't resolved the conflict yet.
- After you resolve the conflict, it should turn green. It passes when your
  branch includes your teammate's change, no conflict markers are left, and
  the motto line has both your teammate's idea and yours.

## Questions to ask your agent

- Why could git combine some changes by itself but not this one?
- What would have happened if I had just deleted my teammate's motto?
- How do real teams avoid conflicts, and what do they do when one happens?
