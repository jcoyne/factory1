# Software factory

This repo is a control plane. It holds the factory (`.claude/skills/factory`,
`.claude/agents`, `factory/`). The code it works on lives in the repos under
`../sul-dlss/*` and `../projectblacklight/*`.

## Rules for every factory agent

- **Work in the job's worktree, never in the user's checkout.** Each job has a
  worktree next to its repo (`../sul-dlss/argo-003-rate-limit`) on branch
  `factory/<job-id>`. The primary checkout (`../sul-dlss/argo`) may have
  uncommitted work. Don't cd into it, switch its branch, or write to it.
- **The target repo's conventions win.** Read its `CLAUDE.md`, `AGENTS.md`,
  `README`, `.rubocop.yml` and CI config (`.github/workflows/`, `.circleci/`)
  before you judge or write code. `factory/repos.md` has a starting profile
  (stack, default branch, test and lint commands). It is a hint, not the truth.
- **Diff against the base:** `git -C <worktree> diff origin/<base>...HEAD`.
- **Shared services:** never stop, reset or recreate a service you didn't start.
  The user may be running it. If a test needs a service (a docker container,
  Solr, a database) that isn't up, you may start it for your run, and then you
  must stop it:
  1. Check first. If something already listens on the service's port
     (`lsof -iTCP:<port> -sTCP:LISTEN`), use it as it is.
  2. Start only the services the tests need, from the worktree, under the job's
     own compose project: `docker compose -p factory-<job-id> up -d <service>`.
     For a non-docker service (e.g. `solr_wrapper`), start it in the background
     and note its PID.
  3. Stop what you started before you finish, even if the tests fail or you're
     blocked: `docker compose -p factory-<job-id> down`, or kill the PID.
     Don't pass `-v`. The job's volumes stay so its later agents (the next
     round, the approver) can reuse them. The orchestrator removes them when
     the job ships. Never remove any other volume. The `factory-<job-id>`
     project belongs to the job, so any agent of that job may take it down.
  4. Say in your file what you started and that you stopped it.

  **Reviewers run in parallel.** In a review round, don't take the job's compose
  project down, because another reviewer may be using it. The orchestrator stops
  it once all four reviews are in. Still kill any process you started yourself,
  such as a Rails server.

  Don't start Docker itself. If it isn't running, or a service won't start, run
  what you can and say what you couldn't.
- **Git:** never add Claude or AI attribution (no `Co-Authored-By`, no "Generated
  with" lines) to commits or PRs. Only the orchestrator pushes or opens PRs.
  The one exception is `reviewer-ui` in publish mode, which pushes the
  `pr-screenshots` branch and edits that PR's Screenshots section.
- **Files:** the job folder is `factory/jobs/<job-id>/` in this repo. Write only
  your own file there. `reviewer-ui` also writes `round-N/screenshots/` and,
  in publish mode, `screenshots.md`.
