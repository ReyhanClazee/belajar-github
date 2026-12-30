# belajar-github
Repo latihan Reyhan buat belajar branch, issue, dan pull request di GitHub.

## Yang dipelajari di repo ini

- Membuat repository publik
- Membuat dan menutup issue
- Membuat branch dan pull request
- Merge pull request ke branch main





## Catatan pull request

Pull request dipakai buat mengusulkan perubahan dari branch terpisah sebelum digabung ke main. Di repo latihan ini, perubahan README diusulkan lewat pull request lalu di-merge setelah dicek.


## Pair programming notes

This repository is also a small practice ground for working as a pair: one person keeps the direction clear, and the other turns that direction into a reviewed, testable change. Writing the working agreement down makes the collaboration easier to repeat, especially when a change is small enough to tempt us to skip the review step.

### Roles

- **Reyhan sets the direction and reviews.** Reyhan decides what problem is worth solving, what is out of scope, and what "done" should look like. During review, Reyhan checks that the change matches that intent, reads the diff rather than only the summary, and asks for changes when the explanation or the result is not convincing yet.
- **Ai Coding writes and tests.** Ai Coding turns the agreed direction into code or documentation, keeps the change focused on one topic, and verifies the result before asking for review. That includes checking edge cases, re-reading the final diff for accidental edits, and reporting honestly what was tested and what was not.

Neither role is a rubber stamp. Direction without implementation stays an idea, and implementation without review can quietly solve the wrong problem. If the pair disagrees, the pull request description and review comments are the place to record the reasoning, so the decision is visible later instead of living only in chat.

### Workflow: branch, pull request, review, merge

1. **Start from an up-to-date `main`.** Before starting, sync the fork or local copy so the new work is based on the latest merged state.
2. **Create a focused branch.** Use a descriptive name such as `docs/catatan-pair-programming` or `fix/...`, and keep one topic per branch so the review stays readable.
3. **Make small, understandable commits.** Each commit should explain why the change exists, not only what files changed. Avoid mixing formatting cleanups with behavior changes in the same commit.
4. **Open a pull request into `main`.** Describe the goal, the approach, how it was tested, and anything the reviewer should look at closely. Link a related issue when there is one.
5. **Review before merging.** The reviewer reads the diff, checks the checklist below, and either approves or requests specific changes. Feedback should point at a line or a concrete risk, and follow-up commits should address it without rewriting unrelated history.
6. **Merge only after approval.** Once checks pass and the review is resolved, merge into `main` and delete the branch if it is no longer needed. If `main` moved in the meantime, update the branch and re-check the diff before merging.

### Checklist before merging

- [ ] The pull request solves one clear problem and stays within the agreed scope.
- [ ] The title and description explain the goal, the approach, and how the change was tested.
- [ ] The diff contains no accidental files, secrets, debug output, or unrelated formatting changes.
- [ ] Relevant tests or manual checks were run, and any untested area is stated plainly.
- [ ] Documentation is updated when behavior, setup, or the workflow changes.
- [ ] Review comments are resolved, or the reason for not applying a suggestion is explained.
- [ ] The branch is up to date with `main`, conflicts are resolved, and required checks pass.
- [ ] The merge will not surprise the next reader: commit messages and the pull request tell the story of the change.

Keeping this loop short and explicit is the point of the exercise: agree on direction, work on a branch, show the change in a pull request, review it together, and only then merge.
