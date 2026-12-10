# release-merge

A Claude Code skill that finishes the Git steps of a documentation release for one repository. It merges a `release/...` branch into `development`, merges `development` into `master`, and creates and pushes an annotated release tag that follows the repository's existing tag history.

The skill is designed to be cautious. It asks only for the release branch and the tag, and it stops at the first problem instead of trying to fix it.

## When to use it

Use it when a documentation release branch is ready to go live and you want the merge and tagging done the same way every time.

Do not use it to:

- Release a branch that still has uncommitted changes in the working tree.
- Resolve merge conflicts. The skill stops and reports them; you resolve them by hand.
- Force-push, rewrite history, or delete tags or branches. The skill never does any of these.

## Requirements

- Claude Code with the skill installed (see [Installation](#installation)).
- A local clone of the target repository with an `origin` remote.
- A `development` branch (or a case variant such as `Development`) and a `master` branch (or `Master`) on `origin`.
- Release branches named `release/...`. Version numbers in the branch name are used to match tags, for example `release/1.2.44_November_2026`.
- Push access to `origin` for `development`, `master`, and tags.

## Installation

Install it as a Claude Code plugin from the `workflows` marketplace. In a Claude Code session, run:

```text
/plugin marketplace add NKSubhash/workflows
/plugin install release-merge@workflows
```

Start a new Claude Code session so the skill is loaded. The skill is then available as `/release-merge`.

To get a newer version later, run these in your shell:

```bash
claude plugin marketplace update workflows
claude plugin update release-merge@workflows
```

## Usage

Type the command in the chat, with the repository name or full path:

```text
/release-merge <repository name or path>
```

For example:

```text
/release-merge my-repo
```

The skill only runs when you type `/release-merge` yourself. If it is triggered any other way, it stops without running any command.

### What you will be asked

1. **Release branch.** A list of the most recent `release/...` branches that are not yet on `master`, with their last-commit date and status. You can also type a branch name.
2. **Release tag.** A suggested tag, based on the tag pattern used by earlier releases in the same version line, plus a summary of what will be merged (commit count and changed files). Choosing or typing a tag is the go-ahead. After that the skill runs to the end without asking again.

If you pick **Cancel** at any point, the skill stops immediately and reports what it had already finished.

## What it does

| Step | Action | Git commands (summary) |
|---|---|---|
| 1 | Identify the repository and check that it is a repository root. | `rev-parse --show-toplevel` |
| 2 | Check for uncommitted changes and an `origin` remote, fetch with prune and tags, and find the `development` and `master` branches. | `status`, `remote`, `fetch --prune --tags`, `ls-remote --heads` |
| 3 | List release branches and ask which one to use. | `for-each-ref`, `branch -r --merged`, `tag` |
| 4 | Preview the merge and propose a tag that matches the existing pattern. | `rev-list --count`, `diff --stat`, `tag` |
| 5 | Recheck the working tree and tag, then merge and push `development`, then merge into `master`, create the tag, and push `master` with the tag. | `checkout`, `merge --ff-only`, `merge --no-edit`, `push origin <dev>`, `tag -a`, `push origin <master> --follow-tags` |
| 6 | Confirm the tag points at `master`, check the status line, and return to the branch you started on. | `log`, `tag --points-at HEAD`, `status`, `checkout` |

### Tag selection

- The skill looks for tags in the same version line first (the first number of the version, such as `1` for `1.2.44`).
- It keeps the existing prefix, separators, capitalization, and number of version parts. For example, if `release/1.2.42_June_2026` became `ga_release_1.2.42`, the next tag follows that same pattern and drops the month and year.
- It never invents a version part or sequence number that the branch name and tag history do not both support.
- Test, backup, temp, migration, and hotfix tags are ignored.

## Safety rules

- **Pushes only add commits.** Only two push commands are allowed: one to `development` and one to `master` with `--follow-tags`. No force options, no `+` refspecs, no deletes, and no pushes to other branches.
- **Rejected pushes stop the run.** If the remote refuses a push (for example because someone else pushed in the meantime), the skill stops and does not retry.
- **Nothing is rewritten.** The skill does not use `reset`, `rebase`, `clean`, `stash`, `merge --abort`, `tag -d`, `tag -f`, `checkout -f`, or `branch -D`.
- **Conflicts are reported, not resolved.** A merge conflict stops the run and shows `git status` output.
- **Already-released branches are refused.** If the branch is already contained in `master`, there is nothing new to merge and the skill stops.
- **Pre-approved commands only.** Each Git command is pre-approved by the skill. If Claude Code asks for approval of any other Git command, the skill stops.

## If the run stops partway

The skill reports exactly what finished and what did not. Typical cases:

| Where it stopped | State |
|---|---|
| Before any merge | Nothing changed. |
| `development` merge conflict | Nothing pushed. Resolve the conflict by hand. |
| `development` push rejected | `development` is merged locally but not pushed. Someone may have pushed during the run. |
| `master` merge conflict | `development` is already pushed. `master` and the tag were not changed. |
| `master` push rejected | The tag exists locally only. Review the remote before trying again. |

After any stop, review the repository state before rerunning the skill. Rerunning is not automatically safe, because some steps may already be complete.

## Output on success

```text
Release merge completed successfully.

Repository: <repository-name> (<path>)
Release branch: <release-branch>
Merged into: <dev>
Development merged into: <master>
Release tag created: <tag>
Tag applied to master commit: <short hash and subject>
Checked out now: <start, or master>
```

## Files

- `.claude-plugin/plugin.json` — the plugin manifest: name, version, and description.
- `skills/release-merge/SKILL.md` — the skill definition: instructions for Claude Code, allowed commands, and safety rules.
- `README.md` — this document, for people.

## Troubleshooting

- **"Run `/release-merge <repository name or path>`".** You typed the command without a repository. Add the name or path.
- **Repository not found or several matches.** Use the full path to the repository root.
- **"not a repository root".** The path you gave is a folder inside a repository. Point at the top-level folder.
- **Missing `origin` or branch.** Add the remote or check the branch name. The skill never creates a branch.
- **"uncommitted changes".** Commit or stash your work yourself, then run the skill again. The skill never stashes.
- **Tag already exists.** Choose a different tag. The skill never deletes or overwrites tags.

## Maintenance

If you change the allowed commands in `skills/release-merge/SKILL.md`, update the table and safety rules here to match. The pre-approved command list and the commands in the workflow must stay identical, because a changed command no longer matches its pre-approval.
