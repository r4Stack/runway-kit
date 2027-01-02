# Runway kit

The Runway kit provides a reusable GitHub Actions workflow, and the `runway-implement` and `runway-setup` skills. It only works with a private Runway receiver and an execution host. An **Authorized requester** adds the **Trigger label** to an issue in an **Enrolled repository** to request an **Implementation run**.

## Set up a repository

1. Work with your Runway operator to enroll the repository, choose the Trigger label and authorized requesters, and obtain the approved kit release's full 40-character commit SHA and workflow settings.
2. Copy [the example config](examples/config.yaml) to `.r4-runway/config.yaml` on the repository's default branch. Set `baseBranch` to the branch where Runway should open draft PRs and configure CI checks there. Branch protection is optional: on a protected branch, CI passes only when the required checks pass; on an unprotected branch, CI passes only when at least one check is reported on the current head and every reported check has succeeded or was skipped (no checks is `missing`). Without protection, GitHub does not block direct pushes or merges with failing checks.
3. Copy [the caller workflow](examples/consumer-workflow.yml) to `.github/workflows/runway-assignment.yml` on the default branch. In `uses`, replace `REPLACE_WITH_FULL_40_CHAR_COMMIT_SHA` with the full kit commit SHA. Set the Actions variables and secret named in the caller to the values supplied by your operator.
4. Have the operator set `approvedWorkflowPath` to `r4Stack/runway-kit/.github/workflows/issue-labeled.yml` and `approvedWorkflowSha` to the same full SHA. The receiver checks that exact reference. Release tags can help find commits, but the caller and enrollment must use a full commit SHA.

## Add the skills to the repository

Runway runs start in a fresh worktree, so the skills must be committed to the repository. Run this in the repository:

```sh
npx skills@latest add "r4Stack/runway-kit#v0.4.0" --skill runway-implement runway-setup -a codex claude-code
```

This installs the skills for both Codex and Claude Code. Runway's own runs use Codex. Then run `$runway-setup` in Codex or `/runway-setup` in Claude Code. It asks before changing anything you already have, and it:

1. Installs the skills the repository lacks from [`mattpocock/skills`](https://github.com/mattpocock/skills), at the commit Runway is tested with:
   - `implement`, `tdd`, `code-review`, `pr`, and `codebase-design`, the **Required skills** for an Implementation run.
   - `setup-matt-pocock-skills`, which configures the repository.
   - `grill-with-docs`, `grilling`, `domain-modeling`, `to-spec`, and `to-tickets`, for planning work and filing it as issues.
2. Keeps the skills the repository already has, and offers to upgrade unedited ones that are older than the tested commit.
3. Follows `setup-matt-pocock-skills` to record the issue tracker and domain docs in `docs/agents/`, unless that is already done.
4. Offers to add the agent docs section to `AGENTS.md` if only `CLAUDE.md` has it, and to create the `ready-for-agent` label the planning skills use.
5. Offers to open a pull request with the changes. Runs can use the skills once it is merged.

If you decline the pull request, commit `.agents/skills/`, `.claude/skills/`, `skills-lock.json`, and the changes to `docs/agents/`, `AGENTS.md`, or `CLAUDE.md` yourself.

## Upgrade

Read the release notes and apply any required receiver or host updates first. Follow the [pinning instructions](#set-up-a-repository) to update the caller and enrollment for one repository at a time. Verify a disposable issue triggers an Implementation run before moving on to the next repository. To upgrade the Runway skills, [run the `add` command](#add-the-skills-to-the-repository) with the new release, run `runway-setup` again, and merge the result.

## License and security

See the [license](LICENSE) and [security policy](SECURITY.md).
