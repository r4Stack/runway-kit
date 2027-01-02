---
name: runway-setup
description: Prepare this repository's skills and agent docs for Runway. Run once before the first Implementation run, and again after upgrading the Runway kit.
disable-model-invocation: true
---

# Runway setup

Runway runs start in a fresh worktree, so the skills and agent docs they use must be committed in the repository. Work from the repository root. Codex reads skills from `.agents/skills/` and Claude Code from `.claude/skills/`, so each skill must be in both, with one linking to the other.

## 1. Add the missing skills

These come from `mattpocock/skills`:

- **Required skills, which `runway-implement` needs:** `implement`, `tdd`, `code-review`, `pr`, `codebase-design`
- **For configuring the repository:** `setup-matt-pocock-skills`
- **For planning work and filing it as issues:** `grill-with-docs`, the `grilling` and `domain-modeling` skills it calls, `to-spec`, and `to-tickets`

Look for `<name>/SKILL.md` for each of the eleven in both folders:

- **In both:** keep it as it is.
- **In one:** keep it, and add a relative symlink to it from the other folder, such as `.claude/skills/tdd -> ../../.agents/skills/tdd`. Do not reinstall it, which would replace the project's copy.
- **In neither:** install it at the commit Runway is tested with. Install all of these together, replacing `<skills>` with their names separated by spaces:

  ```sh
  npx skills@latest add "mattpocock/skills#558baad362af1352fb24c7998d758ba15ed8d581" --skill <skills> -a codex claude-code -y
  ```

Link `runway-implement` and `runway-setup` the same way if either is in only one folder.

Done when every skill has a `SKILL.md` in both folders and `git check-ignore` matches none of them. Report a blocker for any that fail.

## 2. Offer to upgrade older skills

For each kept skill, read its entry in `skills-lock.json` and run `npx skills@latest check --json` to find local edits. Offer an upgrade only when all of these hold:

- Its `source` is `mattpocock/skills`.
- It has no local edits (`modified` is not `true`).
- Its recorded `commit` is older than the tested one: `gh api repos/mattpocock/skills/compare/<commit>...<tested commit> --jq .status` prints `ahead`.

List every skill that qualifies and ask once whether to upgrade them. On yes, run the step 1 command with their names. Leave every other kept skill alone.

## 3. Configure the repository

If `docs/agents/issue-tracker.md` and `docs/agents/domain.md` both exist, the repository is already configured: leave them alone. Otherwise, read `.agents/skills/setup-matt-pocock-skills/SKILL.md` and follow it from start to finish, including its questions to the user. Read the file directly, because a skill the user normally invokes may not be callable from here. Runway works from GitHub issues, so the issue tracker is GitHub. Keep any existing file in `docs/agents/` unless the user agrees to change it.

Then, in either case:

- **Codex pointers:** Codex reads `AGENTS.md`, not `CLAUDE.md`. If `CLAUDE.md` has an `## Agent skills` section and `AGENTS.md` does not, offer to copy the section into `AGENTS.md`, creating the file if needed.
- **Issue label:** `to-spec` and `to-tickets` apply the `ready-for-agent` label, or the name `docs/agents/triage-labels.md` maps it to. If the GitHub repository lacks that label, offer to create it with `gh label create`. It is separate from the Trigger label and does not start a run.

Done when both docs exist and the user has answered each offer that applied.

## 4. Report

- List the skills you installed, upgraded, and kept. For each kept skill, give its recorded commit, if any, and say if it has local edits or differs from the tested commit.
- Say what you configured and which offers the user declined.
- Note whether the target branch (`baseBranch` from `.r4-runway/config.yaml`, or the remote default branch if that file does not exist yet) is protected or unprotected (check with `gh api repos/<owner>/<repo>/branches/<branch> --jq .protected` when available; do not block if it is unprotected or the check is refused by the GitHub plan). If it is unprotected, note that GitHub does not block direct pushes or merges with failing checks, and that Runway requires at least one reported check on the current head with every check succeeded or skipped.

## 5. Offer a pull request

Runs cannot use these changes until they are merged into `baseBranch` from `.r4-runway/config.yaml`, or the remote default branch if that file does not exist yet. If setup changed anything, offer to commit it and open a pull request against that branch.

On yes, create a `runway/setup` branch, or a similar unused name, from the current commit. Stage only what setup changed: paths under `.agents/skills/` and `.claude/skills/`, `skills-lock.json`, `docs/agents/`, `AGENTS.md`, and `CLAUDE.md`. Include the Runway skills if they are not committed yet. Leave the user's other changes out of the commit, and check that the pull request contains only the setup changes. Push the branch, open the pull request, and report its URL. Leave merging to the user.

On no, name the paths to commit and the branch to merge them into.
