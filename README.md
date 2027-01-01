# Runway kit

The Runway kit provides a reusable GitHub Actions workflow, and the `runway-implement` skill. It only works with a private Runway receiver and an execution host. An **Authorized requester** adds the **Trigger label** to an issue in an **Enrolled repository** to request an **Implementation run**.

## Set up a repository

1. Work with your Runway operator to enroll the repository, choose the Trigger label and authorized requesters, and obtain the approved kit release's full 40-character commit SHA and workflow settings.
2. Copy [the example config](examples/config.yaml) to `.r4-runway/config.yaml` on the repository's protected default branch. Set `baseBranch` to the protected branch where Runway should open draft PRs and configure required CI checks there.
3. Copy [the caller workflow](examples/consumer-workflow.yml) to `.github/workflows/runway-assignment.yml` on the default branch. In `uses`, replace `REPLACE_WITH_FULL_40_CHAR_COMMIT_SHA` with the full kit commit SHA. Set the Actions variables and secret named in the caller to the values supplied by your operator.
4. Have the operator set `approvedWorkflowPath` to `r4Stack/runway-kit/.github/workflows/issue-labeled.yml` and `approvedWorkflowSha` to the same full SHA. The receiver checks that exact reference. Release tags can help find commits, but the caller and enrollment must use a full commit SHA.

## Add the skills to the repository

Runway runs start in a fresh worktree, so the skills must be committed to the repository. `runway-implement` loads `implement`, `tdd`, `code-review`, and `pr` from [`mattpocock/skills`](https://github.com/mattpocock/skills). Run these in the repository:

```sh
npx skills@latest add "r4Stack/runway-kit#v0.1.0" --skill runway-implement -a codex
npx skills@latest add "mattpocock/skills#558baad362af1352fb24c7998d758ba15ed8d581" --skill implement tdd code-review pr -a codex
```

Runway is tested with that `mattpocock/skills` commit. If the repository already has these four skills, keep its versions and skip the second command. Commit `.agents/skills/` and `skills-lock.json`.

## Upgrade

Read the release notes and apply any required receiver or host updates first. Follow the [pinning instructions](#set-up-a-repository) to update the caller and enrollment for one repository at a time. Verify a disposable issue triggers an Implementation run before moving on to the next repository. To upgrade `runway-implement`, run its `add` command with the new SHA and commit the result.

## License and security

See the [license](LICENSE) and [security policy](SECURITY.md).
