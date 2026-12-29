# merge-when-green

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/ExaDev/merge-when-green) [![Release](https://img.shields.io/github/v/release/ExaDev/merge-when-green)](https://github.com/ExaDev/merge-when-green/releases/latest) [![CI](https://img.shields.io/github/actions/workflow/status/ExaDev/merge-when-green/ci.yml?branch=main)](https://github.com/ExaDev/merge-when-green/actions)

Merges a pull request once a named check has passed on its head commit, without relying on GitHub's own auto-merge or branch protection. It is [`merge-when`](https://github.com/ExaDev/merge-when) with the conditions fixed to "labelled, targeting the default branch, not a draft, no unresolved review thread and the named check green"; use `merge-when` directly to choose other conditions, such as approvals or a particular author.

## When to use this

- **A private repository on the Free plan**, where GitHub offers neither auto-merge nor required status checks. This is the case it was written for.
- **A repository where auto-merge is switched off**, by a repository or organisation setting you can't or won't change.
- **Merge rules kept in a workflow rather than in settings**: the merge waits for one aggregate check on the exact head commit, and for every review thread to be resolved, whichever plan the repository is on.
- **A setup with no personal access token to hand out**: with `fast-forward` the merge is a push made with a deploy key.

Where GitHub's native auto-merge with required checks is available and does what you need, use that. Nothing here stops anyone merging by hand; the action only saves waiting for the checks.

A pull request is merged when all of these hold: it carries the opt-in label, it targets the default branch (or `base`), it isn't a draft, it still has the commit being checked at its head, no review thread is unresolved, and the named check run succeeded on that commit. The merge is pinned to that commit with `--match-head-commit`, so a push made after the check passed is never merged unseen. Nothing stops anyone merging by hand; this only saves waiting.

## Use

The action has no triggers of its own, so a workflow supplies them: run it when CI finishes, and again when the label is added or the pull request leaves draft, so labelling an already-green pull request merges it at once.

```yaml
name: Merge when green

on:
  workflow_run:
    workflows: [CI]
    types: [completed]
  pull_request_target:
    types: [labeled, ready_for_review]

concurrency:
  group: merge-when-green-${{ github.event.workflow_run.head_sha || github.event.pull_request.head.sha }}
  cancel-in-progress: false

permissions:
  contents: read
  pull-requests: read
  checks: read

jobs:
  merge:
    if: >-
      (github.event_name == 'workflow_run' && github.event.workflow_run.event == 'pull_request' && github.event.workflow_run.conclusion == 'success')
      || (github.event_name == 'pull_request_target' && contains(github.event.pull_request.labels.*.name, 'automerge'))
    runs-on: ubuntu-latest
    steps:
      - uses: ExaDev/merge-when-green@v1
        with:
          merge-token: ${{ secrets.MERGE_TOKEN }}
          required-check: Required checks
```

Do not add a checkout step. Running no pull request code is what makes the `pull_request_target` trigger safe.

By default GitHub blocks `pull_request_target` in public repositories, enforced from 2 December 2026 ([GitHub's guide](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target)). In a public repository, create an [Actions policy](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution) targeting this workflow file, with an event rule that allows `pull_request_target`. The rule is an allowlist, so name every other event the file uses too (`workflow_run` in the example above). Without the policy, adding the label or marking a pull request ready merges nothing, while `workflow_run` still does.

A draft is never merged. To have labelled drafts marked ready once the check passes, and then merged, run [`ready-when-green`](https://github.com/ExaDev/ready-when-green) in a workflow beside this one: the `ready_for_review` event it causes starts this workflow again, which merges the pull request.

## Inputs

| Input                 | Default               | Meaning                                                                                                                                                                                                                                                                                                                                                          |
| --------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `merge-token`         |                       | An API token (a personal access token or an app token, never a deploy key) that performs the merge for `rebase`, `squash` and `merge`. Use one rather than `GITHUB_TOKEN` when the merge should start workflows (a release on `main`), because GitHub does not start workflows from pushes made with `GITHUB_TOKEN`. It needs permission to merge pull requests. |
| `ssh-key`             |                       | Private half of a write deploy key, for `fast-forward` only. A deploy key is an SSH key and cannot call the API, so it cannot be a `merge-token`.                                                                                                                                                                                                                |
| `required-check`      | required              | Name of the check run that must have succeeded on the head commit. Point it at one aggregate job that `needs` every other job and runs with `if: always()`, so it passes only when they all did.                                                                                                                                                                 |
| `label`               | `automerge`           | Label that opts a pull request in.                                                                                                                                                                                                                                                                                                                               |
| `base`                | default branch        | Branch a pull request must target. A stacked pull request targets its parent's branch, so labelling it merges nothing until it is retargeted.                                                                                                                                                                                                                    |
| `merge-method`        | `rebase`              | `rebase`, `squash` or `merge` (through the API, with `merge-token`), or `fast-forward` (an SSH push, with `ssh-key`).                                                                                                                                                                                                                                            |
| `rerun-lost-runners`  | `0`                   | How many times a workflow run whose failed jobs were all lost to their runner is re-run, never for a test or build failure or a job's own timeout. Needs a `workflow_run` trigger and `actions: write` on `read-token`.                                                                                                                                          |
| `read-token`          | `github.token`        | Token used to read pull requests, checks and review threads.                                                                                                                                                                                                                                                                                                     |
| `update-behind`       | `false`               | For `fast-forward`: rebase a pull request that is behind its base onto it and push the result to its branch, instead of leaving it. Never done for a fork. CI then runs on the new head and a later run merges it.                                                                                                                                               |
| `merge-behind`        | `false`               | For `fast-forward`: merge a pull request that is behind its base by pushing a merge commit of its tested head onto the base branch, instead of rebasing it. Its checks are not run again; the base branch's own checks test the combined tree. One that doesn't merge cleanly, or whose base keeps moving, is left to `update-behind`.                           |
| `release-files`       |                       | For `fast-forward`: the path of a file in the repository that lists what a release commit may change. Set, a pull request that is behind its base only by release commits is rebased onto it and merged without its checks running again, below.                                                                                                                 |
| `release-authors`     |                       | With `release-files`: the email addresses of release commits, separated by commas.                                                                                                                                                                                                                                                                               |
| `release-pusher`      | `github-actions[bot]` | With `release-files`: the login GitHub records as having pushed the release commits.                                                                                                                                                                                                                                                                             |
| `allow-merge-commits` | `false`               | For `fast-forward`: merge a pull request that holds merge commits, which puts them on the base branch, instead of refusing it. With `update-behind`, such a pull request that is behind is brought up to date by merging the base into it, since a rebase would drop its merge commits.                                                                          |
| `head-sha`            | event's head commit   | Commit to act on.                                                                                                                                                                                                                                                                                                                                                |

### Merging with a deploy key

A deploy key is an SSH key, so it cannot call the merge API. With `merge-method: fast-forward` the action instead fetches the pull request's head and pushes that exact commit to the base branch over SSH, which GitHub records as the pull request being merged, and which starts workflows (unlike a push made with `GITHUB_TOKEN`). The deploy key needs write access, and must be a bypass actor if the base branch is protected. Because it is a push of existing commits, a pull request that is behind its base is not merged (the push is rejected) and is left for its author to update, unless `update-behind` or `merge-behind` says otherwise; `rebase` is the API method that handles that case.

```yaml
- uses: ExaDev/merge-when-green@v1
  with:
    merge-method: fast-forward
    ssh-key: ${{ secrets.MERGE_DEPLOY_KEY }}
    required-check: Required checks
```

With `update-behind: true` a pull request behind its base is rebased onto it instead, and has to pass its checks again before a later run merges it. Where CI takes longer than the gap between merges, that can repeat for hours, each rebase replacing a green head. `merge-behind: true` breaks the loop: a behind pull request that merges cleanly is merged with a merge commit of the head that passed, pushed to the base branch with the same deploy key, and only one that conflicts falls back to `update-behind`. A pull request that is not behind is still fast-forwarded.

```yaml
- uses: ExaDev/merge-when-green@v1
  with:
    merge-method: fast-forward
    merge-behind: true
    update-behind: true
    ssh-key: ${{ secrets.MERGE_DEPLOY_KEY }}
    required-check: Required checks
```

The trade-off: the combined tree (the tested head merged with whatever reached the base since) is not checked before it lands. The checks that run on a push to the base branch are the gate for it, so they must run on that push, and a failure there is fixed on the base branch. Leave `merge-behind` off where every tree must pass before it reaches the base.

### Merging over release commits

A release that commits its version bump to the base branch puts every open pull request behind it, and with `update-behind` each of them runs its checks again although nothing they test has changed. `release-files` lets such a pull request merge on the checks it has already passed:

```yaml
permissions:
  contents: write
  pull-requests: read
  checks: read

jobs:
  merge:
    runs-on: ubuntu-latest
    steps:
      - uses: ExaDev/merge-when-green@v1
        with:
          merge-method: fast-forward
          update-behind: true
          release-files: scripts/release-version-files.txt
          release-authors: semantic-release-bot@martynus.net, 41898282+github-actions[bot]@users.noreply.github.com
          ssh-key: ${{ secrets.MERGE_DEPLOY_KEY }}
          required-check: Required checks
```

Every commit the base has gained must only edit files listed in that file or `CHANGELOG.md`, be by `release-authors`, and have been pushed by `release-pusher` according to GitHub's activity log. The base stays linear, and the job's `GITHUB_TOKEN` needs `contents: write` to move the pull request's branch without starting its checks. Anything else leaves the pull request to `merge-behind` and `update-behind`. [`merge-when`](https://github.com/ExaDev/merge-when#merging-over-release-commits) describes each condition.

A pull request with more than one page of review threads counts as having an unresolved one.

## Development

This repository's own merges go through the wrapper, so every labelled pull request here also exercises `merge-when`.

This repository merges its own labelled pull requests with the action, using `fast-forward` and the release deploy key (`.github/workflows/merge-when-green.yml`). The merging itself is done by `merge-when`, which holds the script and its tests; `npm test` here runs the unit tests for the release plugins. CI also runs commitlint, actionlint, typecheck, lint and format checks, aggregated into one `Required Checks` job.

Releases are made by semantic-release from conventional commits on `main`: it tags the version, publishes the GitHub Release, updates `CHANGELOG.md` and moves the major tag (`v1`) that consumers pin to.
