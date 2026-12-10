Written for: the project team and the instructor deciding whether to keep using and extend the release-merge skill.

# Recommendation: release-merge skill

## Recommendation

**Continue.** Keep the skill as the standard way to merge a release branch into `development` and `master` and tag it. It has run end to end on the `workflows` repository, producing `test-1` and `test-2`, and its stop conditions have been checked against real branches and tags.

Before wider use, add the checks and tests listed under "Next steps."

## What was tested

| Area | Result |
|---|---|
| Successful release (`test-1`, `test-2`) | Passed. The release was merged into `development` and `master`, tagged, and pushed. |
| Uncommitted changes | Checked. The status check reports the change, so the skill would stop. |
| Existing tag | Checked. The tag list shows the existing tag, so the skill would stop. |
| Already-released branch | Checked. `release/test-1` was on `master` after the `test-2` release, so the skill would refuse it. |
| Missing `master` branch | Observed. The first run stopped at the branch check and changed nothing. |
| Merge conflict | Not tested. |
| Rejected push | Not tested. |
| Dry run | Not built. |
| CI check before merge | Not built. |

## Limits

- **Conflicts stop the run.** The skill never resolves a conflict. A person must resolve it, then run the skill again.
- **Rejected pushes stop the run.** This usually means someone pushed to the same branch during the run. Check the remote before retrying.
- **Branch protection can block the run.** If `development`, `master`, or tags are protected, the push fails and the skill stops.
- **Token needs push rights.** The GitHub login used by Git must be allowed to push to `development`, `master`, and tags.
- **Partial runs need review.** If the run stops after `development` is pushed, `master` and the tag are not changed. The writer must check the state before running again.
- **Tags follow history, not a fixed format.** A repository with no tags gets a tag the writer types. Tag names are not checked against any standard.
- **Manual trigger only.** The skill runs only when a person types the command.

## Next steps

1. Test the conflict and rejected-push stops on a real branch pair, with the writer's approval. These need conflicting commits on real branches.
2. Add a dry-run mode, so the writer can see the planned steps without any change.
3. Decide whether a CI check should block the merge, and if so, which check.
4. Record the GitHub permissions a writer needs, if other writers will use the skill.
