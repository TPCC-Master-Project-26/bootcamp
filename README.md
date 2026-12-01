# TPCC Bootcamp

Welcome! This bootcamp gets you ready for the TPCC masters project. You don't
need any experience with git, GitHub or AI coding tools. You will learn all
three by doing, with an AI agent as your tutor.

## How it works

Each lesson lives in its own folder under [`lessons/`](lessons/). A lesson has
two files:

- `README.md` is for you. It says what you will learn and how to start.
- `AGENTS.md` is for your AI agent. It tells the agent how to tutor you.

You open the repo in an AI tool and say **"start lesson 1"**. The agent reads
the lesson, explains each step in plain language and runs the commands for you.
Your job is to follow along, approve important steps and make sure you
understand what happened.

| Lesson | What you learn |
| ------ | -------------- |
| [01 First commit](lessons/01-first-commit/) | Branches, commits, pushing to GitHub, working with an AI agent |

More lessons are coming.

## Setup (do this once, by hand)

### 1. Create a GitHub account

Sign up at <https://github.com/signup> if you don't have one. Remember your
username: lesson 1 needs it.

### 2. Install Git

Follow the official guide for your system at <https://git-scm.com/install/>.
In short:

- **macOS:** open Terminal and run `git --version`. If git isn't installed,
  macOS offers to install it.
- **Windows:** install [Git for Windows](https://git-scm.com/download/win) and
  keep the default options.
- **Linux:** install `git` with your package manager, for example
  `sudo apt install git`.

Check that it worked by running `git --version` in a terminal.

### 3. Install an AI coding agent

Pick **one** of these. Any agent that reads `AGENTS.md` and can run terminal
commands works.

- [Claude Code](https://claude.com/claude-code)
- [OpenAI Codex app](https://openai.com/codex)
- [Cursor](https://cursor.com) (use Agent mode)
- [GitHub Copilot](https://github.com/features/copilot) in VS Code (use Agent mode)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) (this repo's
  `.gemini/settings.json` tells it to read `AGENTS.md`)

Sign in to the tool and make sure it can run commands in your terminal.

### 4. Make your own copy of this repo

1. At the top of this repo's GitHub page, click **Use this template** and then
   **Create a new repository**.
2. Choose your own account as the owner and give it a name, such as
   `tpcc-bootcamp`.
3. Copy your new repo to your computer. Your agent can do this for you: open
   it in an empty folder and ask it to "clone https://github.com/YOUR-USERNAME/tpcc-bootcamp".

You will push your work to **your copy**, not to this repo.

### 5. Start lesson 1

Open your copy's folder in your AI tool and type:

> start lesson 1

## Ground rules

- **Read before you approve.** The agent will ask before it pushes. Check what
  it is about to send.
- **Ask "why?" often.** The agent is told to explain itself. Make it.
- **Never share secrets.** Don't paste passwords or tokens into the chat, and
  never let them get committed.
- **You must understand your work.** AI does the typing, but at the end of each
  lesson you explain what happened in your own words.
