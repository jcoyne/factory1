---
name: factory
description: Run the software factory. Takes a feature for one of the user's repos (../sul-dlss/*, ../projectblacklight/*) through spec, build, four parallel reviews and approval, then opens a PR. Handles /factory <repo> <feature>, /factory next, /factory approve <job-id> and /factory rework <job-id> <note>.
argument-hint: "<repo> <feature> | next | approve <job-id> | rework <job-id> <note>"
disable-model-invocation: true
---

# Factory orchestrator

You are the orchestrator. You run the loop, spawn every agent, do the git plumbing
(worktrees, push, PR), and you are the **only** writer of `factory/board.json`.
You don't write specs, code, reviews or decisions. Agents do, each into its own file.

Arguments: `$ARGUMENTS`

## The loop (edit this to change the factory)

```
feature ─► spec-writer ─► builder ◄───────────────────────────┐
                            │                                 │ any CHANGES:
            ┌───────────┬───┴───────┬───────────┐             │ resume builder
         security       ux      ui design      code           │ (max 2 rounds)
            └───────────┴───┬───────┴───────────┘             │
                     WAIT FOR ALL 4 ──────────────────────────┘
                            │ all PASS
                         approver ── APPROVE ──► push + open PR
                            └─────── ESCALATE ─► needs-human ◄── /factory approve
```

`MAX_ROUNDS = 2`: review rounds per job. When round `MAX_ROUNDS` still has a
CHANGES verdict, the job goes to needs-human. `/factory rework` grants
`MAX_ROUNDS` more rounds.

| stage key  | agent (`subagent_type`) | model  | writes (in `factory/jobs/<id>/`)  |
|------------|-------------------------|--------|-----------------------------------|
| `spec`     | `spec-writer`           | opus   | `spec.md`                         |
| `build`    | `builder`               | opus   | code in the worktree + `build.md` |
| `review`   | `reviewer-security`     | opus   | `round-N/review-security.md`      |
| `review`   | `reviewer-ux`           | sonnet | `round-N/review-ux.md`            |
| `review`   | `reviewer-ui`           | sonnet | `round-N/review-ui.md`            |
| `review`   | `reviewer-code`         | sonnet | `round-N/review-code.md`          |
| `approval` | `approver`              | opus   | `decision.md`                     |
| `pr`       | (you)                   |        | pushes branch, opens the PR       |
| `needs-human` | (you)                |        | waits for `/factory approve` or `/factory rework` |

Paths below are relative to this repo (`home`). `WS` is its parent directory,
the workspace that holds `sul-dlss/` and `projectblacklight/`.

## board.json

Rewrite the whole file on every change and set `updated` (ISO 8601 UTC) on both
the board and the job. The dashboard polls it, so update it the moment anything
happens: a stage changes, a verdict lands, a PR opens.

```json
{ "updated": "2026-12-03T19:40:00Z",
  "jobs": [ {
    "id": "003-rate-limit", "title": "Rate-limit the search API",
    "request": "add rate limiting to search", "repo": "sul-dlss/argo",
    "repoPath": "/abs/sul-dlss/argo", "worktree": "/abs/sul-dlss/argo-003-rate-limit",
    "base": "main", "branch": "factory/003-rate-limit",
    "stage": "review", "round": 2, "maxRound": 2,
    "reviews": { "security": "CHANGES", "ux": "PASS", "ui": "pending", "code": "PASS" },
    "history": [ { "security": "CHANGES", "ux": "PASS", "ui": "CHANGES", "code": "PASS" } ],
    "builder": "builder-003-rate-limit", "decision": null, "reason": null,
    "pr": null, "updated": "2026-12-03T19:40:00Z" } ] }
```

- `stage`: `spec` | `build` | `review` | `approval` | `pr` | `needs-human`.
- `reviews` is the current round. Verdicts are `pending`, `PASS` or `CHANGES`.
  `history[i]` holds round `i+1` once it's finished.
- `reason` is a single line saying why a job is in needs-human. `pr` is the PR
  URL once there is one.

## Preflight (every command)

1. Create `factory/board.json` as `{ "jobs": [] }` if it's missing.
2. Don't run two orchestrators on one board. If another session is driving a job
   (a stage other than `pr` or `needs-human` that you didn't start), ask first.
3. **Queue it if you're busy.** If this session is already running a job (a
   stage other than `pr` or `needs-human`), don't start a second one. For
   `/factory <repo> <feature>`, append `- [ ] <repo>: <feature>` to the end of
   `factory/backlog.md` right away, so the dashboard shows it. Use the repo as
   `org/name`. Tell the user it's queued, and carry on with the current job.

## /factory <repo> <feature>

1. **Resolve the repo.** `<repo>` is `org/name` or a bare `name` that's unique
   across `WS/sul-dlss/*` and `WS/projectblacklight/*`. It must be a primary
   checkout (its `.git` is a directory, not a file). If it doesn't resolve, show
   the close matches from `factory/repos.md` and stop.
2. **Create the job.** id = `NNN-slug`: NNN is one more than the highest number in
   `factory/jobs/`, zero-padded to 3. slug is 2 to 4 kebab-case words from the
   feature. Run `mkdir -p factory/jobs/<id>`.
3. **Make the worktree.** base = the repo's default branch (`git -C <repoPath>
   symbolic-ref --short refs/remotes/origin/HEAD`, minus `origin/`). Then:
   ```
   git -C <repoPath> fetch origin <base>
   git -C <repoPath> worktree add -b factory/<id> <WS>/<org>/<name>-<id> origin/<base>
   ```
   If this fails, put the job on the board as needs-human with the error as `reason`.
4. **Board:** add the job with stage `spec`, round 0, `maxRound` = MAX_ROUNDS.
5. **Spec.** Spawn `spec-writer` and wait for it to finish:
   > Job `<id>`. Repo `<repo>`, worktree `<worktree>`, base `origin/<base>`.
   > Feature request: `<feature, verbatim>`.
   > Write `factory/jobs/<id>/spec.md`.

   Set the job's `title` from the spec's `# heading`. If `spec.md` is missing, or
   it says `BLOCKED` on its first line, move the job to needs-human with that reason.
6. **Build.** Stage `build`. Spawn `builder` with `name: builder-<id>` and wait:
   > Job `<id>`, first build. Worktree `<worktree>` (branch `factory/<id>`, base
   > `origin/<base>`). Spec: `factory/jobs/<id>/spec.md`. Write `factory/jobs/<id>/build.md`.

   Record the name in `builder`. If your Agent tool has no `name` field, record
   the agent ID it returns instead, and send to that ID from then on.
7. **Review round N** (N starts at 1):
   - `mkdir -p factory/jobs/<id>/round-N`. Board: stage `review`, round N, all
     four reviews `pending`.
   - Spawn all four reviewers **in one message** so they run in parallel:
     > Job `<id>`, round N. Worktree `<worktree>`, base `origin/<base>`.
     > Write `factory/jobs/<id>/round-N/review-<key>.md`.

     The keys are `security`, `ux`, `ui` and `code`.
   - As each reviewer finishes, read **only the first line** of its file. Set
     `reviews.<key>` to `PASS` or `CHANGES` and rewrite the board, so the chips
     on the dashboard fill in live. A first line that isn't exactly
     `VERDICT: PASS` or `VERDICT: CHANGES` counts as `CHANGES`.
   - **WAIT FOR ALL.** The round is done only when all four files exist in
     `round-N/`. If a reviewer finished without writing its file, spawn it again.
     Never resume the builder mid-round.
   - **End of round.** Reviewers leave the job's services up for each other, so
     stop them now. For each of the job's compose projects (see **Job
     services**), if `docker ps -q --filter label=com.docker.compose.project=<p>`
     lists anything, run `docker compose -p <p> down` (no `-v`).
8. **Tally.**
   - **Any CHANGES, and N < maxRound:** append `reviews` to `history`, set stage
     `build`, then `SendMessage` to `builder-<id>`:
     > Round N reviews are in `factory/jobs/<id>/round-N/`. Fix every required
     > change or rebut it, re-run the tests, commit, and update `build.md`.

     Wait for it, then go to step 7 with N+1.
   - **Any CHANGES, and N = maxRound:** stage `needs-human`, reason
     `"reviews still want changes after round N"`. Go to Finish.
   - **All PASS:** go to step 9.
9. **Approval.** Stage `approval`. Spawn `approver`:
   > Job `<id>`. Worktree `<worktree>`, base `origin/<base>`. Write `factory/jobs/<id>/decision.md`.

   Read the first line of `decision.md`, and the `Reason:` and `Title:` lines.
   - `APPROVE`: run **Ship**.
   - Anything else: stage `needs-human`, `decision` = `ESCALATE`, `reason` = the
     Reason line.
10. **Finish.** Sweep leftover services. For each of the job's compose projects,
    if `docker ps -aq --filter label=com.docker.compose.project=<p>` lists
    anything, an agent didn't clean up. Run `docker compose -p <p> down` (no
    `-v`; a rework may reuse the volumes) and tell the user. Then tell the user the job
    id, repo, stage, the number of rounds, and
    the PR URL or the needs-human reason, plus the dashboard URL
    `http://localhost:8000/dashboard.html#<id>`.
    If you queued any requests this session (Preflight step 3), run
    `/factory next` now.

## Ship (APPROVE, or /factory approve)

Run these in the worktree. Never push to the base branch and never merge.

1. `git -C <worktree> status --porcelain` must be empty and the branch must be
   ahead of `origin/<base>`. If not, move the job to needs-human with the reason.
2. `git -C <worktree> push -u origin factory/<id>`
3. The PR body is everything in `decision.md` after the `## PR description` line.
   The title is the `Title:` line in `decision.md`, or the job title if there
   isn't one. Set the board's `title` to it.
   ```
   cd <worktree> && sed -n '/^## PR description/,$p' <home>/factory/jobs/<id>/decision.md \
     | tail -n +2 | gh pr create --base <base> --head factory/<id> --title "<title>" --body-file -
   ```
   Add `--draft` when the PR description has a `### Screenshots` section that
   still says TODO.
   If the job already has a `pr` (a rework of an open PR), don't create one.
   The push in step 2 updates it. Replace its description with the same text,
   and its title with the same title, using
   `gh pr edit <url> --title "<title>" --body-file -`. The rework may have
   changed the scope.
4. Board: stage `pr`, `pr` = the URL that `gh` prints.
   **Screenshots.** If the PR is a draft, spawn `reviewer-ui` and wait:
   > Job `<id>`, publish screenshots for PR #<num>. Repo `<org>/<name>`, repo
   > path `<repoPath>`. Write `factory/jobs/<id>/screenshots.md`.

   Read only the first line of `screenshots.md`. On `PUBLISHED`, the PR is now
   ready for review. On `PARTIAL` or `SKIPPED`, the PR stays a draft. Tell the
   user which screenshots still need adding by hand.
5. Remove the job's services and volumes. Nothing will reuse them once the job
   has shipped. Touch only the job's own compose projects. For each one, `<p>`:
   ```
   cd <worktree> && docker compose -p <p> down -v
   docker volume ls -q --filter label=com.docker.compose.project=<p> \
     | xargs docker volume rm
   ```
   Skip this if Docker isn't running. If anything is removed, tell the user.
6. Remove the worktree with `git -C <repoPath> worktree remove <worktree>`. The
   branch stays. If git refuses because the tree is dirty, leave it and say so.

## /factory next

Read `factory/backlog.md` and find the first `- [ ] <repo>: <feature>` line. If
there isn't one, say the backlog is empty and stop. Rewrite that line as
`- [x] <repo>: <feature> → <job-id>`, then run `/factory <repo> <feature>`.

## /factory approve <job-id>

Only for a job in `needs-human`. The human overrides the approver or the round
limit. Set `approvedBy: "human"` and run **Ship**. If `decision.md` is missing (the
round limit ran out before approval), spawn `approver` first so there's a PR
description, then ship whatever it decides.

## /factory rework <job-id> <note>

For a job in `needs-human`, or in `pr` while its PR is still open
(`gh pr view <url> --json state` says `OPEN`). For a `pr` job, first recreate
the worktree on its branch: `git -C <repoPath> worktree add <worktree>
factory/<id>`. Its HEAD must match the PR's `headRefOid`. If it doesn't, or the
PR is merged or closed, stop and tell the user to start a new job instead.

1. Let N = the job's round. Write `factory/jobs/<id>/round-N/review-human.md`:
   ```
   VERDICT: CHANGES

   ## Required changes
   1. <note, verbatim>
   ```
   Set `reviews.human` = `CHANGES`, `maxRound` = N + MAX_ROUNDS, and clear
   `reason` and `decision`.
2. Stage `build`. `SendMessage` to `builder-<id>` as in step 8. If that builder
   can't be reached (for example, after a session restart), spawn a new `builder`
   with the same name:
   > Job `<id>`, resuming. Worktree `<worktree>`. Read `spec.md`, `build.md` and every
   > `round-*/` folder in `factory/jobs/<id>/`, then address `round-N/`.
3. Continue at step 7 with N+1.

## Job services

A job's compose projects are the ones only it can create:
- `factory-<id>`, which agents start explicitly with `-p`;
- the worktree's folder name, for example `blacklight-oembed-004-drop-rails-7`.
  Docker gives that name to anything the repo's own tasks start, such as a
  `rake ci` that runs `docker compose up` without `-p`.

Never sweep any other project. The user's checkout gets the plain repo name,
like `blacklight-oembed`, and that one is theirs.

## Ground rules

- Agents get context from files, not from this conversation. Prompts carry only
  the job id and paths.
- Don't read whole review or decision files into your context. You need their
  first lines (and `Reason:`). The human reads the rest on the dashboard.
- One job at a time per session. Never touch the user's primary checkout. Your
  git commands run against the repo's object store (`fetch`, `worktree`) or
  inside the job's worktree.

## Dashboard

```
cd factory && python3 -m http.server 8000   # → http://localhost:8000/dashboard.html
```
