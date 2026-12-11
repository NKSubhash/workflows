Written for: the project team and the instructor reviewing the release-merge project.

# Charter: release-merge skill

## Problem

Release branches are merged into `development` and `master` by hand. In an AI-assisted documentation set up, it would be preferable to merge branches within the set up, rather than doing it the old-fashioned way.

## Users

- **The writer** who cuts a release and runs the skill.
- **Team members** who review the result and read the tag history.

## Trigger

The writer types `/release-merge <repository>`. Running the skill is the signal that the release is ready. The skill does not check whether documentation is finished.

## Inputs

- The repository (name or full path).
- The release branch, chosen by the writer from the `release/...` branches on `origin`.
- The tag, typed or chosen by the writer. The skill suggests a tag that follows the repository's existing tag pattern.

## Expected output

1. The release branch is merged into `development` and `development` is pushed.
2. `development` is merged into `master` and `master` is pushed.
3. An annotated tag is created on the new `master` commit and pushed.
4. A short report with the result of each step.

## Scope

**In:** on-demand run, repository lookup, release branch and tag chosen by the writer, merge and push to `development`, merge and push to `master`, tag creation and push, stops on uncommitted changes, missing branches, already-released branches, existing tags, conflicts, rejected pushes, and failed Git commands.

**Out:** release notes, editing documents, deployment, auto-approving pull requests, force-push, deleting branches or tags, and CI checks before merging.

## Success criteria

- The skill runs only when the writer types the command.
- It never force-pushes and never deletes or rewrites anything on the remote.
- It stops before any change when a precondition fails.
- It creates one tag per successful release, on the released `master` commit.
- Running it again on an already-released branch changes nothing.

## Source

The skill is in `release-merge/skills/release-merge/SKILL.md` in the `workflows` repository, packaged as the `release-merge` plugin. Testing was done on that repository. See `release-merge/docs/recommendation.md` for the results and limits.
