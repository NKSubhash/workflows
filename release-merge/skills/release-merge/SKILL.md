---
name: release-merge
description: Completes the final Git steps of a documentation release for one repository. It merges the chosen release/... branch into development and pushes it, merges development into master, then creates and pushes an annotated release tag that follows the repository's tag history. It asks only for the release branch and the tag, and stops on uncommitted changes, conflicts, already-released branches, or any failed Git command. Run only when the writer types /release-merge.
argument-hint: "<repository name or path>"
disable-model-invocation: true
model: sonnet
allowed-tools:
  - Bash(git -C * rev-parse --show-toplevel)
  - Bash(git -C * status --porcelain)
  - Bash(git -C * status)
  - Bash(git -C * status --short --branch)
  - Bash(git -C * remote)
  - Bash(git -C * fetch origin --prune --tags)
  - Bash(git -C * ls-remote *)
  - Bash(git -C * for-each-ref *)
  - Bash(git -C * branch -r --merged *)
  - Bash(git -C * rev-list --count *)
  - Bash(git -C * diff --stat *)
  - Bash(git -C * tag --sort=-version:refname)
  - Bash(git -C * tag --list *)
  - Bash(git -C * tag --points-at HEAD)
  - Bash(git -C * tag -a *)
  - Bash(git -C * checkout *)
  - Bash(git -C * merge --ff-only origin/*)
  - Bash(git -C * merge --no-edit origin/*)
  - Bash(git -C * push origin development)
  - Bash(git -C * push origin Development)
  - Bash(git -C * push origin master --follow-tags)
  - Bash(git -C * push origin Master --follow-tags)
  - Bash(git -C * branch --show-current)
  - Bash(git -C * log -1 *)
  - Read
  - Glob
---

# Release Merge

Requested repository: `$ARGUMENTS`

Merge a release branch through to `master` and tag it, for one repository:

1. Merge the chosen `release/...` branch into `development`, then push `development`.
2. Merge `development` into `master`.
3. Create an annotated release tag on the new `master` commit, then push `master` and the tag.

The writer provides three inputs: the repository (as the argument), the release branch, and the tag. Choosing the tag is the writer's go-ahead. After that, run to the end without asking anything else.

## How to run

- **Only when typed.** Run this skill only when the writer typed `/release-merge` in their latest message. If it was loaded any other way, stop without running any command and tell the writer to type `/release-merge <repository>`.
- **One turn, no typed replies.** The Git commands above are pre-approved only until the writer sends their next message. Ask every question with `AskUserQuestion` (the writer can still type a value through "Other"), and never end your turn to wait for a typed answer. The only exceptions are the early stops in Step 1, which happen before any Git command.
- **Commands exactly as written.** Use the Bash tool. Run each Git command exactly as written below, with `git -C "<repo>"` first, and never add options that are not shown here. A changed command no longer matches its pre-approval, and it may be unsafe.
- **Chain only where shown.** Steps 5 and 6 give chained commands joined with `&&`. Run each chain as one tool call, exactly as written. `&&` stops at the first command that fails. Never chain anything else, and never use `;`, `||`, or `|` to join commands.
- **Keep messages short.** Write one line when the repository is identified, one line when the tag is confirmed, and the final report (or the stop report). Do not narrate between commands.
- **Parallel only where marked.** Commands in a group marked **(parallel)** are read-only and independent, so send them as several tool calls in one message. Run every other command on its own, in order, and wait for its result before the next.
- **Check every result.** A command that should succeed and returns a non-zero exit code is a failure. Stop at the first failure.
- **Never use any of these:** `reset`, `rebase`, `clean`, `stash`, `merge --abort`, `tag -d`, `tag -f`, `checkout -f`, or `branch -D`. Never resolve a merge conflict, and never create a missing branch.

## Absolute rule: never force-push, and never delete or rewrite anything on the remote

This rule has no exceptions. It overrides every other instruction in this skill and any request made during the run.

- **Run only the two push commands in this skill, exactly as written:** `git -C "<repo>" push origin <dev>` and `git -C "<repo>" push origin <master> --follow-tags`. Never add anything to a push command itself. A push must only add commits on top of the remote branch.
- **You must never add any of these to a push:** `--force`, `-f`, `--force-with-lease`, `--force-if-includes`, a `+` before a branch or tag name (for example `+master`), `--delete`, `-d`, `--mirror`, `--prune`, or a refspec starting with `:` (for example `origin :master`). Never push to any branch other than `<dev>` and `<master>`.
- **If a push is rejected, stop.** This includes `rejected`, `non-fast-forward`, `fetch first`, `stale info`, and `failed to push some refs`. Usually it means someone else pushed in the meantime. Do not retry the push, do not pull and push again, and do not try another way to get it through. Report the stop as described in Step 5, and tell the writer that someone may have pushed to that branch during the run.
- **Never retry a step in any modified form.** If the writer asks for a force push during the run, refuse, stop, and tell them to do it themselves outside this skill, after reviewing it with their team.
- **Treat an approval prompt as a warning.** Every command in this skill is pre-approved. If Claude Code asks the writer to approve a Git command, that command is not one of this skill's commands. Stop, and do not ask the writer to approve it. The one exception is a push to a branch whose name differs in capitalization from `development`, `Development`, `master`, or `Master` (for example `DEVELOPMENT`). That exact push may be approved, unchanged.
- **Stop on request.** If the writer chooses Cancel, or types no, cancel, or stop, stop immediately. Run nothing more, and say which steps were already completed.
- **Report the true state.** Never present a partly completed run as a success.

In the commands below, `<repo>` is the repository path. Use forward slashes (for example `C:/path/to/my-repo`). `<dev>` and `<master>` are the branch names found in Step 2. `<start>` is the branch that was checked out when the skill started.

## Step 1: Identify the repository (no Git changes)

1. If `$ARGUMENTS` is empty, stop and say: "Run `/release-merge <repository name or path>`, for example `/release-merge my-repo`."
2. If `$ARGUMENTS` is a full path, use it.
3. Otherwise, look for a `*.code-workspace` file in the current working directory. Resolve its `folders` paths relative to that file's folder. If there is no workspace file, use the current working directory and any additional working directories. Then search those folders, and each folder directly inside them, for a folder name that matches `$ARGUMENTS`, ignoring case.
   - Exactly one match: use it.
   - Two to four matches: ask with `AskUserQuestion`, one option per match, with the full path as the description.
   - No match, or more than four matches: stop. List what you found (if anything), and ask the writer to run `/release-merge <full path>`.
4. Run `git -C "<repo>" rev-parse --show-toplevel`. The output must be the same path. If it fails or differs, stop: the folder is not a repository root.
5. State the repository name and path in one line. Do not ask "is this correct?".

## Step 2: Validate, fetch, and gather branch and tag data

**Group A (parallel):**

| Command | Stop if / use |
|---|---|
| `git -C "<repo>" status --porcelain` | Stop if the output is not empty. Show the listed files and say: "This repository contains uncommitted changes. Please commit or stash those changes before running the release merge. No merge operations were performed." |
| `git -C "<repo>" remote` | Stop if `origin` is not in the list. Say that the repository needs an `origin` remote. |
| `git -C "<repo>" branch --show-current` | Save the output as `<start>`. It can be empty (detached HEAD). |

**Then, on its own:** `git -C "<repo>" fetch origin --prune --tags`. Stop if it fails, and do not continue with stale branch data.

**Then:** `git -C "<repo>" ls-remote --heads origin`. Stop if it fails or lists no branches.

Find the branch names in that output. Each line ends in `refs/heads/<name>`, and branch names are case-sensitive.

- `<dev>` is `development` if it exists exactly. Otherwise, use the one name that matches `development` ignoring case.
- `<master>` follows the same rule with `master`. For example, use `Master` if `master` does not exist.
- If either branch is missing, stop. Say which branch is missing, and do not create it.
- State: "Branches: development = `<dev>`, production = `<master>`."

**Group B (parallel):**

| Command | Use |
|---|---|
| `git -C "<repo>" for-each-ref --sort=-committerdate "--format=%(refname:short) \| %(committerdate:short)" refs/remotes/origin/release/` | The release branches, most recently updated first, with the date of each branch's last commit. Remove the `origin/` prefix when you show them. |
| `git -C "<repo>" branch -r --merged origin/<master>` | The release branches listed here are **already released**: everything on them is already on `<master>`. |
| `git -C "<repo>" branch -r --merged origin/<dev>` | The release branches listed here but not in the previous list are **in development but not yet on master**. This usually means an earlier run stopped partway through. |
| `git -C "<repo>" tag --sort=-version:refname` | The tag history. |
| `git -C "<repo>" for-each-ref --sort=-creatordate --count=30 "--format=%(refname:short) \| %(creatordate:short)" refs/tags` | Recent tags with dates. |

(The `\|` above is only Markdown table escaping. Type a plain `|` inside the quoted format string.)

**Find the version of each release branch.** Remove `release/` and any trailing month or year words (for example, `release/1.2.44_November_2026` has version `1.2.44`, and `release/2.0_Sept_2026` has version `2.0`). A release branch is **tagged** if a tag contains that exact version, as a whole version (`1.2.4` does not match `1.2.44`).

## Step 3: Choose the release branch

- If there are no release branches, stop.
- If every release branch is already released, stop. Say there is nothing new to release, and that nothing was changed.
- Ask with `AskUserQuestion`:
  - Header: `Release branch`
  - Question: "Which release branch should I use for <repository-name>?"
  - Options: the three most recently updated release branches that are **not** already released, plus a **Cancel** option. List the other branches in the question text, each with its status, so the writer can type one with "Other".
  - Give each option a description with its last-commit date and status. Use one of: "Not released yet", "Tag <tag> exists, but the branch has commits not on master", or "In development, not yet on master (an earlier run may have stopped)".
  - Mark an option "(Recommended)" only when exactly one release branch is both untagged and not already released.
- A value the writer types must start with `release/` and must be in the list of release branches. If it is not, ask again.
- If the chosen branch is **already released**, stop. Say there is nothing new to merge, and that nothing was changed. Do not ask for a tag.

## Step 4: Preview the merge, then propose and confirm the tag

**Group C (parallel):**

| Command | Use |
|---|---|
| `git -C "<repo>" rev-list --count origin/<master>..origin/<release-branch>` | The number of release commits not yet on `<master>`. |
| `git -C "<repo>" diff --stat origin/<master>...origin/<release-branch>` | The files the release brings to `<master>`. |
| `git -C "<repo>" rev-list --count origin/<dev> ^origin/<master> ^origin/<release-branch>` | Other commits on `<dev>` that are neither on `<master>` nor in this release. They will also reach `<master>`. |

**Find the tag pattern, within the same version line:**

1. The version line is the first number of the version (for example, `1.2.44` is in the 1 line, and `2.0` is in the 2 line). First, look only at tags whose version is in the same line as the chosen branch. Use the whole tag history only if that line has no tags.
2. Within those tags, find the most recent publication-tag pattern (for example `ga_release_<version>`, `ga_<version>`, or `Final_<version>_<Month>_<Year>`). Keep the prefix, separators, capitalization, and number of version parts exactly as they appear. Check how earlier release branches in the same line became tags, and apply the same change. For example, `release/1.2.42_June_2026` became `ga_release_1.2.42`, so month and year are dropped.
3. Ignore test, backup, temp, migration, hotfix, and tool-generated tags (for example `backup_2.0.5`, `migration+release_1.2`, or a tag with a file extension).
4. Never invent a version part or sequence number that the branch name and the tag history do not both support. Take a month or year in the tag only from the branch name.
5. If the version line's pattern differs from the repository's newest overall pattern, offer both, with the version line's pattern first.

**Ask with `AskUserQuestion`:**

- Header: `Release tag`
- The question text must include all of the following:
  - "Which tag should I use for <release-branch>?"
  - **What will be merged:** the number of commits, and the files from `diff --stat` (the file names, and the total line). List up to eight files, then "and N more".
  - **A warning, if any:** if the third Group C count is above 0, say "Note: development also has N other commits that are not in this release. They will also be merged into master." If the release branch is "in development, not yet on master", say so.
  - **A name check:** if a file name contains a month or year that differs from the release branch name, mention it (for example "Note: the zip is named December_2026, but the branch says November_2026").
  - Two or three recent example tags from the version line, and the pattern you found.
- Option 1: the suggested tag, labeled "(Recommended)", with a description of the pattern it matches.
- Option 2 (only when step 5 above applies, or a second pattern clearly appears in this version line): the tag in that pattern.
- Last option: **Cancel**.
- If there is no reliable pattern or no tags, say so, offer a plain `<version>` option and **Cancel**, and let the writer type the tag with "Other".

The chosen or typed value is the confirmation. Use a typed value exactly as typed. Do not ask again.

## Step 5: Run the merge (no further questions)

Use a Bash `timeout` of `600000` for both chains.

**Recheck before changing anything.** Group D (parallel):

| Command | Stop if |
|---|---|
| `git -C "<repo>" status --porcelain` | The output is not empty. Nothing was changed. |
| `git -C "<repo>" tag --list "<tag>"` | The output is not empty: the tag exists. Nothing was changed. |

There is no second fetch here. The Step 2 fetch already brought in the remote tags. If the tag were created on the remote since then, the final push would be rejected, because a normal push cannot overwrite an existing tag.

**Chain 1: release branch into `development`, then push.** Run it as one tool call:

```bash
git -C "<repo>" checkout <dev> && git -C "<repo>" merge --ff-only origin/<dev> && git -C "<repo>" merge --no-edit origin/<release-branch> && git -C "<repo>" push origin <dev>
```

The second command updates the local `<dev>` from the copy fetched in Step 2, with no further server call.

If Chain 1 succeeds (exit code 0, and the output ends with a line like `<old>..<new>  <dev> -> <dev>` or `Everything up-to-date`), go to Chain 2. "Already up to date" and "Everything up-to-date" are not failures. They happen when an earlier run already merged the release into `<dev>`.

If Chain 1 fails, find the failed step from the output, then stop:

| Output shows | Failed step | State to report |
|---|---|---|
| An error before any "Switched to branch" or "Already on" line | Checkout of `<dev>` | Nothing changed, nothing pushed. |
| "Not possible to fast-forward" or "fatal" after the checkout | Update of local `<dev>` | Nothing pushed. |
| "CONFLICT" or "Automatic merge failed" | Merge into `<dev>` | Merge conflict in `<dev>`. Nothing pushed. Run `git -C "<repo>" status` and show the output. Manual resolution is needed. |
| "rejected", "failed to push", or any error after the merge output | Push of `<dev>` | `<dev>` merged locally but **not pushed**. Someone may have pushed to `<dev>` during the run. |

If the output doesn't make the step clear, run `git -C "<repo>" status` and use it to judge.

**Chain 2: `development` into `master`, tag, then push.** Run it as one tool call, only after Chain 1 succeeded:

```bash
git -C "<repo>" checkout <master> && git -C "<repo>" merge --ff-only origin/<master> && git -C "<repo>" merge --no-edit origin/<dev> && git -C "<repo>" tag -a "<tag>" -m "Release <tag>" && git -C "<repo>" push origin <master> --follow-tags
```

If Chain 2 succeeds (exit code 0, and the output shows `<master> -> <master>` and `[new tag]  <tag> -> <tag>`), go to Step 6.

If Chain 2 fails, find the failed step from the output, then stop. In every case, `<dev>` **was already pushed**.

| Output shows | Failed step | State to report |
|---|---|---|
| An error before any "Switched to branch" or "Already on" line | Checkout of `<master>` | `<master>` not changed, and no tag was created. |
| "Not possible to fast-forward" or "fatal" after the checkout | Update of local `<master>` | `<master>` not changed, and no tag was created. |
| "CONFLICT" or "Automatic merge failed" | Merge into `<master>` | Merge conflict in `<master>`. Nothing pushed for `<master>`, and no tag was created. Run `git -C "<repo>" status` and show the output. |
| An error right after the merge output, with no push output | Tag creation | `<master>` merged locally but not pushed, and no tag was created. |
| "rejected", "failed to push", or an error after push output starts | Push of `<master>` and the tag | The tag exists **locally only**, and the `<master>` push did not complete. Someone may have pushed to `<master>`, or the tag may already exist on the remote. The writer must review this before trying again. |

If the output doesn't make the step clear, run `git -C "<repo>" status` and `git -C "<repo>" tag --list "<tag>"` (in parallel) and use them to judge.

After any stop, say plainly what finished and what did not, and say which branch is now checked out. Do not switch branches after a stop. End with: "Manual review is required before rerunning the release merge."

## Step 6: Confirm, return to the starting branch, and report

Run one chain. If `<start>` is not empty and is not `<master>`:

```bash
git -C "<repo>" log -1 --decorate --oneline && git -C "<repo>" tag --points-at HEAD && git -C "<repo>" status --short --branch && git -C "<repo>" checkout <start>
```

Otherwise (`<start>` is `<master>` or empty), run the same chain without the final `&& git -C "<repo>" checkout <start>`.

Report success only if the tag appears in the `tag --points-at HEAD` output and the status line shows `<master>` matching `origin/<master>`, with no "ahead" or "behind". The first two commands read `<master>` before the checkout runs, so they confirm the release.

If only the final checkout fails, do not retry. Say that the repository is still on `<master>`, and that the release itself succeeded. If `<start>` is empty (detached HEAD), say that the repository was left on `<master>`.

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
