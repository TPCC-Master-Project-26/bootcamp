# Lesson 2: Pull requests and merge conflicts (agent instructions)

Follow the rules in the root `AGENTS.md` throughout. Explain each step in one
plain sentence before you run it, and show the result after.

In this lesson the **learner does the GitHub steps by hand**: running the setup
workflow, opening the pull request, resolving the conflict and merging. Guide
them, but don't do those steps for them, and don't resolve the conflict for
them unless the fallback below applies.

The file used in this lesson is `lessons/02-merge-conflicts/team-motto.md`.
Its last line on `main` is `Team motto: TBD`.

## Steps

1. **Check the basics.** Ask for the learner's GitHub username (they used it in
   lesson 1). Confirm `git remote get-url origin` points to
   `TPCC-Master-Project-26/bootcamp` and that `git config user.name` and
   `git config user.email` are set. Use the username in lowercase everywhere
   below.

2. **Learner runs the setup workflow.** Explain that this creates a branch
   where a pretend teammate has already changed the team motto, just as a real
   teammate might while you work. Give them this link and the steps:
   `https://github.com/TPCC-Master-Project-26/bootcamp/actions/workflows/setup-lesson-2.yml`
   → **Run workflow** → keep the branch as `main` → **Run workflow**. Ask them
   to tell you when it has a green tick. Then run `git fetch origin` and check
   that `origin/practice/<username>` exists. Don't show what the teammate
   changed yet. They will see it in the pull request.

   If the branch already existed from an earlier attempt, the workflow leaves
   it alone. If the learner wants to start over, they run it again with
   **Start over** ticked.

3. **Create the learner's branch.** Switch to `main`, run `git pull`, then
   create and switch to `lesson-2/<username>`. If that branch already exists
   from an earlier attempt, use `lesson-2/<username>-2` (or `-3`, and so on)
   instead. Explain that this branch and the practice branch both start from
   the same version of `main`, then change in different ways.

4. **Change the motto.** Ask the learner to suggest a short team motto of their
   own. Replace the line `Team motto: TBD` with `Team motto: <their motto>`.
   Change nothing else in the file. Show `git diff` and explain the red and
   green lines.

5. **Commit.** Commit with a short subject and an `Assisted-by: <your tool>`
   trailer line, as in lesson 1.

6. **Push, with approval.** Show what will be pushed and where, wait for a
   clear "yes", then push with `git push -u origin <branch>`. Warn them that
   **Check lesson 2** will fail now with "Not finished yet", and that this is
   expected.

7. **Learner opens the pull request.** Guide them in words, not with a
   ready-made link:
   - Open `https://github.com/TPCC-Master-Project-26/bootcamp`, go to the
     **Pull requests** tab and click **New pull request**.
   - Set **base** to `practice/<username>`. This is the important part, so
     explain what "base" means: the branch the changes go *into*.
   - Set **compare** to their `lesson-2` branch.

   Ask them what GitHub says. It should say **Can't automatically merge**.
   Explain that both branches changed the same line, so git can't choose.
   Then they click **Create pull request**, with a title of their choice.

8. **Explain conflict markers before they resolve.** On the pull request,
   GitHub shows a **Resolve conflicts** button. Before they click it, explain
   what they will see: a block that starts with a `<<<<<<<` line, then their
   version, a `=======` line, the teammate's version, and a `>>>>>>>` line.
   Tell them the goal:
   - Combine **both** mottos into **one** line that starts with `Team motto:`.
     For example, if theirs was "Coffee first", the result could be
     `Team motto: Coffee first, then ship small, ship often`.
   - Delete all three marker lines.
   - Click **Mark as resolved**, then **Commit merge**.

   Let them do the editing. If they paste the editor's text back to you, you
   may point out problems, but don't write the final line for them.

   **Fallback:** if the **Resolve conflicts** button is missing or greyed out,
   resolve locally instead: run `git merge origin/practice/<username>`, show
   `git status`, open the file and ask the learner to edit it themselves in
   their editor. Then stage, commit and push (with approval) as usual.

9. **Read the check.** After the merge commit, **Check lesson 2** runs again and
   shows on the pull request. Help them read the result. If it fails, explain
   the message and help them fix the file on their branch with a new commit.

10. **Bring it home.** Run `git pull` on their branch and show
    `git log --oneline --graph -n 6`. Point out the merge commit that has two
    parents, one from each branch.

11. **Check understanding.** Ask the learner to explain in their own words what
    a merge conflict is, why git couldn't fix this one by itself, and what they
    did to resolve it. Don't write this for them. Gently correct anything
    that's wrong. Ask them to add the explanation to the pull request
    description.

12. **Learner merges.** Ask them to check the pull request's base is
    `practice/<username>` (not `main`), then click **Merge pull request**.
    Explain that the practice branch now contains both their work and the
    teammate's.
