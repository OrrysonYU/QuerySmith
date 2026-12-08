# QS-001 GitHub Actions runner evidence

**Status** Blocked by the GitHub account billing lock in the latest observed CI run.

QuerySmith is public. The `CI` workflow uses standard GitHub-hosted `ubuntu-latest` runners,
which GitHub lists as free for public repositories. [Repository metadata](https://api.github.com/repos/OrrysonYU/QuerySmith) · [CI workflow](../.github/workflows/ci.yml) · [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)

An authenticated check of the repository's Actions permissions returned `enabled: true` and
`allowed_actions: all`. GitHub marked `CI` as active. [Actions permissions](https://api.github.com/repos/OrrysonYU/QuerySmith/actions/permissions) · [Workflow status](https://api.github.com/repos/OrrysonYU/QuerySmith/actions/workflows/ci.yml)

## Baseline

A push to `main` at `e59783427c7ab1d8e50a7d97e1ab59273ba8b679` triggered CI run 3
(ID `46968340744`, attempt 1). GitHub created it at `2026-12-02T20:53:30Z` and last updated it
at `2026-12-02T20:53:34Z` with conclusion `failure`. [CI run](https://github.com/OrrysonYU/QuerySmith/actions/runs/46968340744)

| Required job | Stage | Runner ID | Steps started | GitHub conclusion | Evidence |
| --- | --- | ---: | ---: | --- | --- |
| `quality` | Runner assignment blocked | 0 | 0 | `failure` | [Job](https://github.com/OrrysonYU/QuerySmith/actions/runs/46968340744/job/143775567016) |
| `postgres-integration` | Runner assignment blocked | 0 | 0 | `failure` | [Job](https://github.com/OrrysonYU/QuerySmith/actions/runs/46968340744/job/143775566941) |
| `image` | Runner assignment blocked | 0 | 0 | `failure` | [Job](https://github.com/OrrysonYU/QuerySmith/actions/runs/46968340744/job/143775566554) |

GitHub attached the same failure annotation to all three jobs.

> The job was not started because your account is locked due to a billing issue.

The job records contain no steps and show runner ID `0` even though GitHub populated `started_at`.
The authenticated job-log download returned HTTP 404 for each job.
[Jobs API response](https://api.github.com/repos/OrrysonYU/QuerySmith/actions/runs/46968340744/attempts/1/jobs)

## Acceptance check

The repository owner resolves the account billing lock. Push a fresh commit and verify the CI run's
`head_sha` matches the pushed SHA. For each required job, confirm GitHub assigned a hosted runner
and recorded a started step. Record the run URL, attempt, stage reached, and final conclusion for
each job. Flag every missing, skipped, or never-started job as missing runner evidence.
[QS-001 acceptance criteria](production-readiness-project-plan.md#qs-001--restore-executable-github-actions-evidence)
