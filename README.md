# Software factory

A small software factory built from a Claude Code skill, subagents, and markdown
files. You give it a repo and a feature request. It writes a spec, builds the
change in a git worktree, runs four reviewers in parallel, has an approver make
the final call, and opens a pull request. A live dashboard shows each job as it
moves through the loop.

It works on the repos under `../sul-dlss/*` and `../projectblacklight/*`. This
repo is only the control plane: the factory's code and its job records.

## The loop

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

| Stage    | Agent               | Model  | Writes (in `factory/jobs/<id>/`) |
|----------|---------------------|--------|----------------------------------|
| spec     | `spec-writer`       | opus   | `spec.md`                        |
| build    | `builder`           | opus   | code in the worktree, `build.md` |
| review   | `reviewer-security` | opus   | `round-N/review-security.md`     |
| review   | `reviewer-ux`       | sonnet | `round-N/review-ux.md`           |
| review   | `reviewer-ui`       | sonnet | `round-N/review-ui.md`, screenshots |
| review   | `reviewer-code`     | sonnet | `round-N/review-code.md`         |
| approval | `approver`          | opus   | `decision.md`, with the PR description |

The session that runs `/factory` becomes the orchestrator. It spawns every
agent, does the git work (worktrees, push, PR), and is the only writer of
`factory/board.json`. Agents pass context to each other through files, not
through the conversation.

## Usage

Run these in Claude Code from this directory.

| Command | What it does |
|---------|--------------|
| `/factory <repo> <feature>` | Start a job. `<repo>` is `org/name`, or just `name` if it's unique. |
| `/factory next` | Run the first unchecked item in `factory/backlog.md`. |
| `/factory approve <job-id>` | Ship a job that's waiting on you, overriding the approver or the round limit. |
| `/factory rework <job-id> <note>` | Send a waiting job back to the builder with your note, and allow 2 more rounds. |

For example:

```
/factory purl upgrade websocket-driver
```

### Dashboard

```
cd factory && python3 -m http.server 8000
```

Then open http://localhost:8000/dashboard.html. It polls `board.json` and shows
each job's stage, the review verdicts round by round, and the PR link. Click a
job to read its spec, build notes, reviews and decision.

## How a job runs

1. **Worktree.** Each job gets its own worktree next to its repo, on a
   `factory/<job-id>` branch from the default branch. For example,
   `../sul-dlss/purl-003-upgrade-websocket-driver`. Your own checkout is never
   touched.
2. **Spec.** `spec-writer` reads the repo's `CLAUDE.md`, `AGENTS.md`, README and
   CI config. It writes a spec with testable acceptance criteria and the
   confirmed test and lint commands.
3. **Build.** `builder` makes the smallest change that meets the spec, runs the
   tests and linter, and commits.
4. **Review.** The four reviewers run in parallel, and each writes
   `VERDICT: PASS` or `VERDICT: CHANGES`. If any asks for changes, the builder
   fixes them or rebuts them, and a new round starts. After 2 rounds, the job
   goes to you.
5. **Approval.** `approver` re-checks the work and decides APPROVE or ESCALATE.
   It always escalates changes to auth, secrets, migrations, CI config or
   dependencies, and changes whose tests couldn't run.
6. **Ship.** The orchestrator pushes the branch and opens the PR. For a UI
   change, `reviewer-ui` publishes its screenshots to the repo's
   `pr-screenshots` branch, in a folder named for the PR number, and embeds them
   in the PR description. The factory never merges.

## Rules agents follow

The full rules are in [`CLAUDE.md`](CLAUDE.md). The main ones:

- **Worktree only.** Work in the job's worktree, never in your checkout.
- **The target repo's conventions win.** Read its `CLAUDE.md`, `AGENTS.md`,
  `.rubocop.yml` and CI config before writing or judging code.
- **Shared services.** An agent may start a service the tests need, such as
  RustFS, Solr or a database, under the job's own compose project
  (`factory-<job-id>`). It must stop it when it's done, and it never stops or
  resets a service it didn't start. The job's volumes are removed when the job
  ships.
- **No AI attribution** in commits or PRs.

## Layout

```
.claude/
  skills/factory/SKILL.md   the orchestrator: the loop, board updates, ship steps
  agents/*.md               spec-writer, builder, four reviewers, approver
  settings.json             gives Claude Code access to ../sul-dlss and ../projectblacklight
CLAUDE.md                   rules for every agent
BUILD-PROMPT.md             the prompt the factory was first built from
factory/
  dashboard.html            the live board
  repos.md                  a profile of each target repo (stack, branch, test and lint commands)
  scan-repos.sh             regenerates repos.md: bash factory/scan-repos.sh > factory/repos.md
  backlog.md                queued work for /factory next
  board.json                live job state (git-ignored)
  jobs/<job-id>/            each job's spec, build notes, reviews and decision (git-ignored)
```

## Changing the factory

- **The loop:** edit `.claude/skills/factory/SKILL.md`, which defines the stages,
  the round limit (`MAX_ROUNDS`) and the ship steps.
- **An agent:** edit its file in `.claude/agents/`.
- **The rules:** edit `CLAUDE.md`, which every agent reads first.
