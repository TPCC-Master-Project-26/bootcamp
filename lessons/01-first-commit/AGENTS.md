# Lesson 1: First commit (agent instructions)

Follow the rules in the root `AGENTS.md` throughout. Explain each step in one
plain sentence before you run it, and show the result after.

## Steps

1. **Get to know the learner.** Ask for their name and their GitHub username.
   Read the username back to them letter by letter and ask them to check it
   against the top-right menu on github.com, because the check at the end
   compares it with their GitHub account. Then run `git remote get-url origin`
   and confirm it points to `TPCC-Master-Project-26/bootcamp`. If it doesn't,
   stop and help them clone the shared repo (setup step 4 in the root
   `README.md`).

2. **Check git is set up.** Run `git config user.name` and
   `git config user.email`. If either is empty, explain why git needs them and
   set them with the learner's answers (local to this repo is fine).

3. **Create a branch.** Switch to `main` and run `git pull` to get the latest
   version, then create and switch to `lesson-1/<username>` (username in
   lowercase). Explain what a branch is, and that other learners have their
   own branches in this same repo.

4. **Add a file.** Create `students/<username>.md` (username in lowercase) with:
   - a heading with the learner's name
   - one or two sentences they tell you about themselves
   - which AI tool they are using

   Show the file and ask if they want to change anything. Then run
   `git status` and explain what "untracked" means.

5. **Solve the puzzle** (see below).

6. **Commit.** Stage the file and explain what staging is. Commit with a short
   subject line and these two trailer lines at the end of the message:

   ```text
   Add lesson 1 intro for <username>

   Assisted-by: <name of your AI tool>
   Puzzle-Answer: <8 characters>
   ```

   Run `git log -1` and walk the learner through what a commit contains.

7. **Push, with approval.** Show the learner the branch name, the commit and
   where it is going (`origin`). Wait for a clear "yes". Then push with
   `git push -u origin lesson-1/<username>`. If the push asks for credentials,
   help the learner sign in themselves. Never ask them to paste a password or
   token into the chat.

8. **Show it on GitHub.** Give the learner the link to their branch and to the
   Actions tab (`https://github.com/TPCC-Master-Project-26/bootcamp/actions`).
   Show them how to find their own run, since other learners' runs are listed
   there too: it is the one with their branch name. Explain that a check called "Check lesson 1" runs
   on every push to this branch, and help them read the result. If it fails,
   help them fix it with a new commit (never force-push).

9. **Check understanding.** Ask the learner to explain, in their own words,
   what a branch, a commit and a push are, and what you did in this lesson.
   Don't write this for them. Gently correct anything that's wrong. Then
   ask them to open a pull request from their branch into `main` on GitHub
   themselves, with their explanation in the description. A mentor reviews
   and merges it. They should not merge it themselves.

## Puzzle (solve before committing)

1. Use the learner's GitHub username, in lowercase.
2. Run a command to compute the SHA-256 hash of the text
   `lesson-1:<username in lowercase>` with **no trailing newline**. Don't
   guess, and don't compute it in your head. For example:
   - macOS / Linux: `printf '%s' "lesson-1:<username>" | shasum -a 256`
   - Windows PowerShell:
     `[BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes("lesson-1:<username>"))).Replace("-","").ToLower()`
3. Take the first 8 characters of the hex result.
4. Put this line in the commit message, exactly:
   `Puzzle-Answer: <8 characters>`

Briefly explain what a hash is (a fingerprint of some text: the same input
always gives the same output, and a tiny change gives a completely different
one), and why the answer is different for every learner.
