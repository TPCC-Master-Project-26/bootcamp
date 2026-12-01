# Lesson 1: Your first commit

In this lesson your AI agent creates a branch, adds a file about you, commits
it and pushes it to GitHub. You watch, approve and then explain what happened.

## What you will learn

- **Repository (repo):** a project folder that git tracks, with its full history.
- **Branch:** a separate line of work, so your changes don't touch `main`.
- **Commit:** a saved snapshot of your changes, with a message saying what and why.
- **Push:** sending your commits from your computer to GitHub.
- **Working with an agent:** letting AI run commands while you stay in control.

## Before you start

Finish the [setup steps](../../README.md#setup-do-this-once-by-hand). You need
access to this repo, a copy of it on your computer, and an AI agent open in
that folder.

## Start

Type this to your agent:

> start lesson 1

The agent will:

1. Ask for your name and GitHub username.
2. Create a branch called `lesson-1/<your-username>`.
3. Create `students/<your-username>.md` with a short introduction about you.
4. Solve a small puzzle based on your username.
5. Commit the file, with the puzzle answer in the commit message.
6. Show you what it will push and wait for your approval.
7. Push the branch and show you where to find it on GitHub.
8. Ask you to explain what happened.

## The puzzle

Before committing, the agent computes a short code from your GitHub username.
It is easy for an agent and tedious by hand. Everyone's answer is different, so
copying a friend's commit message won't work.

## How you know you passed

After you push, GitHub runs an automatic check called **Check lesson 1**. Open
the repo on GitHub, click the **Actions** tab and find the run with your branch
name. (Other learners' runs are there too.)

- A green tick means your branch name, file and puzzle answer are all correct.
- A red cross means something is off. Click the run to read the error, then ask
  your agent to help you fix it. Fixing a failed check is part of the lesson.

Then open a **pull request** from your branch into `main`. In the description,
explain in your own words what the agent did and why each step was needed.
That explanation is the part that shows you understood. A mentor reviews your
pull request and merges it. Don't merge it yourself.

## Questions to ask your agent

- What's the difference between my computer's copy and the one on GitHub?
- Why did we make a branch instead of working on `main`?
- How can many people push to the same repo without breaking each other's work?
- What would happen if I committed but didn't push?
