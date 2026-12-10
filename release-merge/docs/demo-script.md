Written for: the person recording the two-minute demo of the release-merge skill.

# Demo script: release-merge (two minutes or less)

## Before recording

- Clear the desktop and close other browser tabs.
- Open a terminal in the `workflows` repository and check that the working tree is clean.
- Confirm the repository has a release branch that is not yet on `master`, and no tag for it.
- Do not show tokens or any account details. Hide the remote URL if it is visible.

## Script

1. **Start (0:00 to 0:15).** Say: "This is the release-merge skill. It merges a release branch into `development` and `master`, then tags the release." Show `release-merge/skills/release-merge/SKILL.md` briefly.
2. **Run the command (0:15 to 0:30).** Type `/release-merge workflows`. Show the repository line the skill prints.
3. **Choose the branch (0:30 to 0:45).** Show the list of release branches and their status. Pick the branch.
4. **Choose the tag (0:45 to 1:00).** Show the summary of commits and files, and the suggested tag. Type or choose the tag.
5. **Merge and tag (1:00 to 1:30).** Show the merge into `development`, the merge into `master`, and the tag being created and pushed.
6. **Result (1:30 to 1:50).** Show the final report, then run `git log --oneline --decorate -3` and `git tag --list` to show the tag on `master`.
7. **Close (1:50 to 2:00).** Say: "The skill stops on conflicts and rejected pushes. It never force-pushes."

## Narration

Narrate each step, or add on-screen captions. Record on the real `workflows` repository, and keep any personal details out of the frame.
