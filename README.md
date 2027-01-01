# Runway kit

The Runway kit provides a reusable GitHub Actions workflow, the `runway-implement` skill, and a lockfile for its four companion skills. It only works with a private Runway receiver and an execution host. An **Authorized requester** adds the **Trigger label** to an issue in an **Enrolled repository** to request an **Implementation run**.

## Set up a repository

1. Work with your Runway operator to enroll the repository, choose the Trigger label and authorized requesters, and obtain the approved kit release's full 40-character commit SHA and workflow settings.
2. Copy [the example config](examples/config.yaml) to `.r4-runway/config.yaml` on the repository's protected default branch. Set `baseBranch` to the protected branch where Runway should open draft PRs and configure required CI checks there.
3. Copy [the caller workflow](examples/consumer-workflow.yml) to `.github/workflows/runway-assignment.yml` on the default branch. In `uses`, replace `REPLACE_WITH_FULL_40_CHAR_COMMIT_SHA` with the full kit commit SHA. Set the Actions variables and secret named in the caller to the values supplied by your operator.
4. Have the operator set `approvedWorkflowPath` to `r4Stack/runway-kit/.github/workflows/issue-labeled.yml` and `approvedWorkflowSha` to the same full SHA. The receiver checks that exact reference. Release tags can help find commits, but the caller and enrollment must use a full commit SHA.

## Install skills on the execution host

Set `kit_sha` to the full commit SHA of the approved release before cloning and checking it out on the execution host.

```sh
git clone https://github.com/r4Stack/runway-kit.git runway-kit &&
  approved_commit=$(git -C runway-kit rev-parse --verify --end-of-options "${kit_sha}^{commit}") &&
  test "$approved_commit" = "$kit_sha" &&
  git -C runway-kit checkout --detach "$approved_commit" &&
  (cd runway-kit && npx skills@1.13.1 install --frozen-lockfile)
```

The last command restores `implement`, `tdd`, `code-review`, and `pr` from [skills-lock.json](skills-lock.json) to `.agents/skills/` in the kit checkout and fails if the restored content differs from the lockfile.

Link [`skills/runway-implement`](skills/runway-implement/) and the four restored directories from `.agents/skills/` into the execution agent's shared skill directory on the host. Keep the checkout accessible to the agent and verify it can discover all five skills.

## Upgrade

Read the release notes and apply any required receiver or host updates first. Follow the [pinning instructions](#set-up-a-repository) to update the caller and enrollment for one repository at a time. Verify a disposable issue triggers an Implementation run before moving on to the next repository. To upgrade the host's shared skills, repeat the frozen install in a separate checkout of the new release and switch all five links together.

Upstream skill updates require a reviewed lockfile change and a bump to [VERSION](VERSION).

## License and security

See the [license](LICENSE) and [security policy](SECURITY.md).
