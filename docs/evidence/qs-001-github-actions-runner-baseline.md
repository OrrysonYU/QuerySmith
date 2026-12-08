# QS-001 — Restore Executable GitHub Actions Evidence

## Execution context

- **Verification date** December 8, 2026, at 17:15 UTC.
- **Repository and branch** `OrrysonYU/QuerySmith` on `qs-001-restore-actions-evidence`.
- **Starting SHA** `e59783427c7ab1d8e50a7d97e1ab59273ba8b679` on `main`, in sync with `origin/main`.
- **Fresh candidate SHA** `0f3743ada980f106ddbae282081fd596261b1064`.
- **Workflow and event** `.github/workflows/ci.yml`, triggered by `push`. [CI workflow](../../.github/workflows/ci.yml)
- **Visibility and runner type** Public repository, standard GitHub-hosted `ubuntu-latest` runners. [Repository metadata](https://api.github.com/repos/OrrysonYU/QuerySmith)

## GitHub workflow evidence

CI run 4, ID `48116134822`, attempt 1, reported `head_sha`
`0f3743ada980f106ddbae282081fd596261b1064`, status `completed`, and conclusion `failure`.
GitHub created the run at `2026-12-08T17:15:48Z`. The run completed by `2026-12-08T17:15:52Z`,
the `updated_at` timestamp in both the completed run and check suite records.
[CI run](https://github.com/OrrysonYU/QuerySmith/actions/runs/48116134822) · [Run attempt API](https://api.github.com/repos/OrrysonYU/QuerySmith/actions/runs/48116134822/attempts/1) · [Check suite API](https://api.github.com/repos/OrrysonYU/QuerySmith/check-suites/130076190107)

## Individual job evidence

| Job | Runner acquired | Runner/assignment evidence | Execution stage | Final conclusion |
| --- | --- | --- | --- | --- |
| `quality` | No | Runner ID `0`, empty runner name and group, 0 steps | Blocked before runner allocation | `failure` [Job](https://github.com/OrrysonYU/QuerySmith/actions/runs/48116134822/job/147653906991) |
| `postgres-integration` | No | Runner ID `0`, empty runner name and group, 0 steps | Blocked before runner allocation | `failure` [Job](https://github.com/OrrysonYU/QuerySmith/actions/runs/48116134822/job/147653906990) |
| `image` | No | Runner ID `0`, empty runner name and group, 0 steps | Blocked before runner allocation | `failure` [Job](https://github.com/OrrysonYU/QuerySmith/actions/runs/48116134822/job/147653906279) |

All three job records show status `completed`, `started_at` of `2026-12-08T17:15:49Z`, and
`completed_at` of `2026-12-08T17:15:51Z`. Authenticated log downloads returned HTTP 404 for all
three jobs. [Jobs API](https://api.github.com/repos/OrrysonYU/QuerySmith/actions/runs/48116134822/attempts/1/jobs)

## Skipped and never-started job audit

The audit covers `quality`, `postgres-integration`, and `image`. It found three failures before
runner allocation, zero runner starts, zero skips, zero jobs still queued, and zero cancellations.
Checkout, setup, and the configured checks never began, so their results remain unverified.

## Root cause and resolution

GitHub attached the same failure annotation to all three jobs on the original `main` run and
the fresh candidate run.

> The job was not started because your account is locked due to a billing issue.

The original run was CI run 3, ID `46968340744`, attempt 1, on the starting SHA. GitHub created
it at `2026-12-02T20:53:30Z` and last updated it at `2026-12-02T20:53:34Z` with conclusion
`failure`. Each job had runner ID `0` and an empty step list. Authenticated job-log downloads
returned HTTP 404. [Original run](https://github.com/OrrysonYU/QuerySmith/actions/runs/46968340744) · [Original jobs API](https://api.github.com/repos/OrrysonYU/QuerySmith/actions/runs/46968340744/attempts/1/jobs)

The repository's Actions permissions returned `enabled: true` and `allowed_actions: all`, and
GitHub listed `CI` as active. The fresh push ran the existing trigger and reproduced the account
lock. [Actions permissions](https://api.github.com/repos/OrrysonYU/QuerySmith/actions/permissions) · [Workflow status](https://api.github.com/repos/OrrysonYU/QuerySmith/actions/workflows/ci.yml)

The correction is pending at the account level. The repository owner needs to work with GitHub
to lift the lock for standard public runners without spending. After GitHub restores access,
push a fresh commit and match the run's `head_sha` to that commit. Capture a hosted runner
assignment and a started step for each required job, then record the exact stage and conclusion.

PyYAML 6.0.3 parsed the CI workflow and verified both triggers and all three `ubuntu-latest` jobs.
`git diff --check` passed. The branch diff contains this evidence record. `actionlint` was
unavailable in `PATH`.

## Financial verification

Additional spending was **$0**. Verification used the existing public repository and standard
runner configuration, which GitHub lists as free for public repositories. The account owner's
available remediation is still unverified. [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)

## Final task status

`BLOCKED_EXTERNAL`. All three required jobs still need fresh-SHA runner-start evidence to meet
QS-001 and the hosted execution requirement for Gate 0. [QS-001 acceptance criteria](../production-readiness-project-plan.md#qs-001--restore-executable-github-actions-evidence)
