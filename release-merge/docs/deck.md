Written for: the workshop audience, who want the problem, a quick demo, and where to find the code.

# release-merge: Day 8 deck

## Slide 1: Problem and project

- Release branches were merged into `development` and `master` by hand.
- Merges could happen at the wrong time, and tags were picked ad hoc.
- **Input:** a release branch and a tag, chosen by the writer.
- **Output:** the release on `development` and `master`, an annotated tag, and a short report.

## Slide 2: Demo

- Demo video, two minutes or less: [link to be added after recording].
- Shows the command, the branch and tag questions, and the resulting tag on `master`.

## Slide 3: Workshop learnings and repository

- **Skill:** `/release-merge <repository>`, defined in `SKILL.md`.
- **Gates:** stops on uncommitted changes, missing branches, already-released branches, existing tags, conflicts, and rejected pushes.
- **Prompts:** the writer picks the release branch and the tag. No other questions are asked.
- **Safety:** pushes only add commits. No force-push, no deletions.
- **Repository:** `workflows` on GitHub, folder `release-merge/`.
