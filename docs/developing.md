# Developing with the factory

A day-to-day guide for developers on repos enrolled in the software factory. The design and the reasons behind things are in [software-factory.md](software-factory.md) and [orchestrator.md](orchestrator.md); this page covers what you need to know to use it.

## Before you start

- **Your repo is enrolled.** It has a `.factory/` folder, a caller workflow and the GitHub App installed. If not, follow [Enrolling a repo](software-factory.md#enrolling-a-repo).
- **The App is installed** on your repo.
- **You have triage access** (or higher) on the repo, so you can add labels. Only people with triage access can trigger runs.

## Writing a ticket or spec

Agents read the **title**, the **body** and **comments from people with write access**. Comments from outsiders are ignored, and status comments and notices are filtered out. Put decisions where the agent will see them.

A good ticket has:

- A **clear title** that says what to build or fix.
- **`## Acceptance criteria`** as `- [ ]` checkboxes.
- What's **in scope and out of scope**.

The `/to-tickets` skill and auto-tickets produce tickets with this shape:

```markdown
## Parent
Spec #42

## What to build
One or two paragraphs describing the change.

## Acceptance criteria
- [ ] First criterion
- [ ] Second criterion

## Blocked by
- #100
- #101
```

Tickets you write by hand should look the same, so the agent finds each section where it expects it.

### Example ticket

> **Title:** Add a /health endpoint that returns 200
>
> ## What to build
>
> A `GET /health` route that returns `200 OK` with `{"status": "ok"}`. It needs no authentication.
>
> ## Acceptance criteria
>
> - [ ] `GET /health` returns 200 with `{"status": "ok"}`
> - [ ] No authentication required
> - [ ] A test covers the endpoint

## Get one ticket built

Add **`agent:explore`** to a ticket. The factory runs three steps:

1. **Explore** reads the ticket and the code, posts its findings and plan as a comment, and decides what to do next.
2. **Implement** builds the ticket on a new branch, commits, and opens a **draft PR** that closes the ticket.
3. **Review** checks the PR against the repo's coding standards and the ticket's spec, fixes what it can, and **marks the PR ready**. It requests a review from you — that's how you hear it's done.

You merge the PR.

Each trigger gets **2 attempts**. If attempt 1 fails, attempt 2 is told why (the failure reason and the check output), so it can fix the problem. If both fail, the ticket gets `agent:blocked`.

### Joining partway

You don't have to start from explore:

- **`agent:implement`** skips explore and goes straight to building. Use it when the ticket is already clear, or after you've fixed a `needs-a-human` ticket.
- **`agent:review`** on a PR you wrote by hand gives a **findings-only review**: it pushes nothing, doesn't mark the PR ready, and doesn't request reviewers. You asked for an opinion, not commits on your branch.

### What `easy-call` does for outsiders

When `agent:explore` returns `easy-call` on a ticket opened by someone **without** write access, the factory posts the findings and **waits** for someone with write access to add `agent:implement`. It never builds from an outsider's text unread. A human has to see the plan first.

### Factory PRs

A factory PR stays a **draft** until review has run. "Ready" means someone has read it, not that it's approved. If either axis of the review is `changes-requested`, the PR also gets `needs-a-human`.

## Build a whole spec

Add **`agent:implement-spec`** to a spec issue. The factory labels the issue `spec` and runs:

1. **Spec explore** — explores the spec before any tickets exist, so a duplicate or unready spec costs nothing to clean up.
2. **Auto-tickets** — breaks the spec into **1 to 12 tickets**, each labelled `spec:<n>`, with `## Blocked by` edges. Building starts at once: there is no "approve the breakdown" pause.
3. **Implement each ticket** — one at a time on the integration branch `factory/spec-<n>`, blockers first. Each landing is a fast-forward merge. The first ticket to land opens a **draft spec PR** whose body tracks the tickets' progress.
4. **One review** — runs on the whole spec PR when every open ticket has `agent:built`. It checks the spec and every ticket's acceptance criteria. The PR goes ready, and you merge it.

The spec PR's footer closes the spec and every ticket, so merging closes them all.

### When a spec stalls

A ticket stuck at `needs-a-human`, `waiting` or `agent:blocked` holds back every ticket that depends on it. The rest of the queue keeps moving. When nothing is buildable or in flight, the factory posts a stall notice on the spec, naming each stuck ticket and why.

**To restart:** fix the stuck ticket and add **`agent:implement`** to it. Because it has the `spec:<n>` label, the factory builds it on the integration branch and sets the workflow back to active. You don't need to restart the whole spec.

**A ticket closed by hand** stalls the tickets that depend on it. Closing could be an accident, or a `Fixes #N` in an unrelated PR whose code isn't on the integration branch. The stall notice names the dependents and gives two ways forward:

- Reopen the ticket.
- Remove it from each dependent's `## Blocked by`.

**Editing a spec after its tickets exist** doesn't regenerate them. The factory posts a notice ("the spec changed after its tickets were made") but follows the tickets, not the spec. Edit the tickets yourself to match.

**Closing the spec PR** stops the spec: the factory cancels every queued and in-flight run. To start over, close the `spec:<n>` tickets, delete or rename the integration branch, and re-add `agent:implement-spec`.

## Review a PR you wrote by hand

Add **`agent:review`** to a PR you wrote. The factory runs a **findings-only** review: it reads the diff and posts findings, but **pushes nothing** and **doesn't mark the PR ready**. The check still runs before the agent, and a failure is reported.

Same-repo PRs only. Fork PRs aren't run — the runner runs the PR's own code next to the Claude token.

## When it stops and needs you

| Label or state | Where it appears | What it means | What to do |
|---|---|---|---|
| `needs-a-human` | Ticket or PR | A decision is needed, or the agent couldn't build the ticket as written | Read the comment, fix the issue, add `agent:implement` (ticket) or `agent:review` (PR) |
| `waiting` | Ticket | Waiting on information only the reporter has, or on something outside the repo | Get the answer, then add `agent:implement` |
| `agent:blocked` | Ticket or PR | Both attempts failed | Read the status comment for why, then fix and re-add the trigger label |
| `too-big` | Ticket | Clear, but too big for one implement run | Add `agent:implement-spec` to build it as a spec |

After a review, **`needs-a-human` and `agent:blocked` go on the PR**, not the ticket. Look at the PR.

### Status comment

Each issue or PR gets one status comment, created when the first run is queued. It has one line per run, newest last. Example:

```
- `implement` 1/2: succeeded · 12 min · log · run 42
```

Editing the status comment **notifies nobody** — it's for looking, not alerting.

### Notices

A notice is a new comment, posted only when you need to act. It **@mentions** whoever added the trigger label, so GitHub's notifications (email, mobile) are the alert channel. A few notices mention nobody (such as "the spec changed after its tickets were made").

## Watching it

### CLI

The CLI runs on the factory PC. Reach it with:

```
ssh swfactory@<factory-pc> factory <command>
```

| Command | Use it when… |
|---|---|
| `factory status` | You want the factory at a glance: paused, usage, queue, runs in flight |
| `factory runs` | You want the last 20 runs. Add `--repo`, `--ticket`, `--task`, `--outcome` or `--since` to filter |
| `factory runs <id>` | You want one run in full: dispatch, result, check output, the retry chain |
| `factory cancel <run>` | You want to stop one in-flight run |
| `factory pause` | You want to stop all dispatching across all repos |
| `factory resume` | You want to start dispatching again after a pause |

For the other commands (`factory stats`, `factory rules`, `factory logs`, `factory doctor`), see [Observability](orchestrator.md#observability).

### Why is my run waiting?

| Reason | What to do |
|---|---|
| **2 runs in flight** | Wait — the factory runs at most 2 at a time, across all repos |
| **40 runs today** | Wait until midnight (local time on the factory PC) |
| **Claude usage pause** | Wait — a 5-hour or weekly usage threshold was crossed. The status comment says when it resumes |
| **`factory pause`** | Run `factory resume` |
| **`enabled: false`** in `config.yml` | Set it to `true` and merge to the default branch |
| **Runner backing off** | The runner is unreachable (Actions outage, spending limit). The factory retries on its own |
| **One run per issue** | Wait for the current run on that issue to finish |
| **One ticket at a time per spec** | Wait for the current spec ticket to land |

## Stopping it

| What you want to stop | How |
|---|---|
| **One run** | `ssh swfactory@<factory-pc> factory cancel <run>` |
| **All dispatching** | `ssh swfactory@<factory-pc> factory pause` (resume with `factory resume`) |
| **One repo** | Set `enabled: false` in its `.factory/config.yml` and merge |
| **A ticket** | Close the issue |
| **A spec** | Close the **spec PR** (not the spec issue — see the warning below) |
| **A PR's review** | Close the PR |
| **Everything** | Stop the service on the factory PC |

## Rules worth knowing

- **Re-adding a label means "run again."** The factory removes the trigger label once a run is queued; adding it back starts a new run from attempt 1.
- **One trigger label at a time.** An issue with more than one trigger label gets them all removed and a notice instead.
- **New commits don't start a new review.** Re-add `agent:review` when you want one.
- **The factory never rebases its PRs.** If a PR conflicts, resolve the conflicts yourself or close the PR and rebuild.
- **`.factory/` changes need a human merge** to the default branch. A run whose commits touch `.factory/` or `.github/workflows/` is invalid and counts as a failed attempt.
- **Fork PRs aren't run.** The factory posts a notice and queues nothing.
- **Close the open factory PR before rebuilding.** If a ticket already has an open factory PR, `agent:implement` queues nothing. Close the PR first.
- **Review's fixes stay inside the PR's own files and `test_paths`.** Set `test_paths` in `.factory/config.yml` if you want review to fix tests outside the PR's changed files.

> **Warning — `agent:implement` on a `spec` issue.** The factory doesn't reject this, and it would build the entire spec as one ticket. Don't do it. Use `agent:implement-spec` for specs.

> **Warning — stopping a spec.** Close the **spec PR**, not the spec issue. Closing the spec issue stops only the spec-level runs; the ticket queue carries on. This is a known gap.
