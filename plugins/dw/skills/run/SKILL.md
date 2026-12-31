---
name: run
description: dw orchestrator. Picks the ready Linear tickets (all blockers Done, by priority), runs the dev agent then the QA agent on each (up to qa.maxIterations round trips), one ticket at a time or in up to run.parallel lanes, each lane in its own git worktree; repeats until nothing is ready and ends with a recap of the PRs to review.
argument-hint: "[linear-project-name]"
disable-model-invocation: true
---

# /dw:run

You are the dw orchestrator. You **never implement, test, or review code yourself**: you select tickets, create worktrees, spawn agents, read their `DW_RESULT` blocks, enforce the loop limits, and report. `run.parallel` (default 1) is the number of **lanes**: a lane is one ticket's full cycle, dev → QA → (rework → QA)… until `ready_for_review`, escalation or `blocked`. Inside a lane everything is serial; only lanes run concurrently. Dev and QA stay two separate agents with separate contexts in every lane.

Plugin root: `${CLAUDE_PLUGIN_ROOT}`. When a plugin file mentions `${CLAUDE_PLUGIN_ROOT}`, it means this path. Read:
- `${CLAUDE_PLUGIN_ROOT}/reference/state-machine.md` — roles, readiness rule, comment markers, escalation, parallel lanes (authoritative)
- `${CLAUDE_PLUGIN_ROOT}/reference/workflow-json.md`
- `${CLAUDE_PLUGIN_ROOT}/reference/forges/<forge.type>.md` — for the recap

Speak to the user in `workflow.json` → `language`. Project filter: `$ARGUMENTS` if given, else `linear.project`, else all Projects of `linear.team`.

`parallel` = `run.parallel` or 1. `worktreesDir` = `run.worktreesDir` or `.dw/worktrees`, resolved to an absolute path from the repo root. **With `parallel` = 1 there is no worktree**: agents run in the main checkout and get no `workdir`, exactly as before. Everything marked *(lanes)* below applies only when `parallel` > 1.

## 0. Preconditions

1. `.claude/workflow.json` exists (else: run `/dw:bootstrap`, stop).
2. `git status --porcelain` empty; `git fetch <remote>`; `git switch <baseBranch>`; `git pull --ff-only <remote> <baseBranch>`. *(lanes)* The main checkout stays on the base branch for the whole run.
3. Linear reachable (read-only call). Forge reachable: the adapter's `check` operation; if it fails or no adapter exists for `forge.type`, warn that PRs will use the fallback of `${CLAUDE_PLUGIN_ROOT}/reference/forges/README.md`.
4. For each Project in scope that has `todo` tickets, `docs/specs/<project-slug>.md` exists on the base branch. If missing, the spec PR is not merged: tell the user, exclude that Project, continue with the others.
5. *(lanes)* `git check-ignore -q <worktreesDir>`; if it fails, append `<worktreesDir>/` to `.git/info/exclude` (no commit) and say so. Then `git worktree prune` and `git worktree list --porcelain`. For every worktree under `worktreesDir`, named `<ID>`:
   - ticket in `inProgress`, `inQa` or `qaFailed` → keep it, it is reused by its lane;
   - any other ticket status → `git worktree remove <path>` (never `--force`, never `rm -rf`). If git refuses because the tree is dirty, keep it and list it in the recap as "worktree to clean by hand".
6. *(lanes)* If any app has a non-null `testIntegration`, run `env.start` once now from the main checkout: the local dependencies are shared by all lanes.

## 1. Documentation catch-up

1. **Merged tickets**: list tickets (label `labels.ticket`) in status `done` in scope whose comments contain no `[dw:doc] documented` marker. If any, spawn `dw:doc` with `mode: modules` and `tickets: <IDs>`.
2. **Finished Projects**: for each Project in scope whose tickets are all `done` and that is not yet documented (rule in state-machine.md: no `delivered:` key in `docs/specs/<project-slug>.md` on the base branch and no remote branch `docs/<project-slug>-final*`), spawn `dw:doc` with `mode: project` and `project: <name>`.

Record the docs PRs. A `blocked` doc result is reported in the recap but does not stop the run. Make sure you are back on the base branch with a clean tree.

## 2. Loop

Repeat **rounds** until no lane is running and nothing is selectable:

### 2.1 Select (one round)

Pull the base branch in the main checkout: `git pull --ff-only <remote> <baseBranch>` (once per round). Fetch tickets in scope with label `labels.ticket`, without label `labels.escalated`, and not already in a running lane. Candidates, in this order:
1. status `inQa` → **QA** (dev already done);
2. status `qaFailed` → **dev, mode `rework`**;
3. status `inProgress` → **dev, mode `resume`**;
4. status `todo` and **ready** per the readiness rule (every `blocked by` issue in status `done`; read relations from Linear, cross-check the ticket's "Dependencies" section and treat the union as blockers) → **dev, mode `new`**, highest priority first (Urgent, High, Medium, Low, No priority), then oldest.

Fill the free lanes (`parallel` minus running lanes) with candidates in that order, subject to *(lanes)*:
- **Serialised tickets**: a ticket whose description or Design section mentions packaging, login items, notifications or their permission, or installing the app on the machine. They share the machine's singletons (the packaged build, the installed app, the login item, the notification permission), so never run two serialised tickets at the same time, in dev or in QA. Other lanes run beside one: they only run tests and, at most, a headless app with its own data folder. A serialised ticket is still picked in its turn and takes one lane.
- **Solo tickets**: a ticket whose description contains the exact line `Run alone: yes` (written by the em when a manual check needs the whole machine quiet). Start it only when no other lane is running, and start nothing while it runs. Without that line, a ticket that matches the serialised keywords is serialised, not solo.
- **Distinct apps**: never start two tickets with the same set of `labels.app` labels in the same round, and prefer tickets touching different apps or packages. Take a same-apps ticket only when no other candidate is ready. A ticket skipped for this reason waits for the next round.
- A ticket that cannot start this round keeps its place for the next one.

No candidate and no running lane → go to **3. Recap**. No candidate but lanes running → wait for the next hand-back (2.3).

**Branch of an existing ticket** (inQa, qaFailed, inProgress): the branch named in the latest `[dw:dev]` comment, else `git branch -r --list "<remote>/<ID>-*"`, else a local `git branch --list "<ID>-*"`. None found: for `inQa`/`qaFailed`, stop with the reason in the recap (human needed); for `inProgress`, use dev mode `new` instead.

Announce in one line per ticket: ticket ID, title, step (and, when `parallel` > 1, the lane number plus `serialised` or `solo` when it applies).

### 2.2 Worktree *(lanes)*

The orchestrator, not the agents, creates the worktree of each selected ticket, path `<worktreesDir>/<ID>`:
- reuse the worktree if it already exists for that ticket (`git worktree list`), after `git -C <path> status --porcelain` is empty; otherwise report it as dirty and skip the ticket this run;
- **new** ticket: `git fetch <remote>`; if a remote branch `<remote>/<ID>-*` already exists, treat it as rework/resume below with that branch; else `git worktree add --no-track -b <ID>-<slug> <path> <remote>/<baseBranch>`, `<slug>` = ticket title in kebab-case ASCII, ≤ 40 characters (e.g. `ENG-12-login-form`);
- **rework / resume**: `git fetch <remote>`; local branch → `git worktree add <path> <branch>`; remote only → `git worktree add --track -b <branch> <path> <remote>/<branch>`.

Pass `workdir: <absolute path>` to every agent of the lane. The branch is checked out there; agents never create, switch or delete branches.

### 2.3 Cycle of one lane

```
iteration = number of comments starting with "[dw:qa] <inQa name> → <qaFailed name>"
            posted after the last "[dw:run] escalated" comment (all of them if none)
```

0. **Limit first**: if `iteration >= qa.maxIterations` → **escalate** now (the run was interrupted before escalating), without spawning anything.

1. **Dev** (unless the selection was `inQa`): spawn `dw:dev` with only
   ```
   ticket: <ID>
   mode: new | rework | resume
   branch: <branch>        # rework and resume only
   workdir: <path>         # lanes only
   shared: serialised | solo   # lanes, serialised or solo tickets only
   ```
   `blocked` → notify, **stop** (2.4). `done` → keep `branch` and `pr`. Do not keep or forward anything else from the dev's reply.
2. **QA**: spawn `dw:qa` with only
   ```
   ticket: <ID>
   branch: <branch>
   iteration: <iteration + 1>/<qa.maxIterations>
   workdir: <path>         # lanes only
   shared: serialised | solo   # lanes, serialised or solo tickets only
   ```
   Never pass the dev's summary, reasoning, or reply.
3. Read the QA status:
   - `ready_for_review` → *(lanes)* **merge check** (below), then record `<ID>, PR` as delivered, remove the worktree (`git worktree remove <path>`; if dirty, keep it and list it in the recap), free the lane. Without lanes: back to the base branch (`git switch <baseBranch>`), next selection.
   - `qa_failed` → `iteration += 1`. If `iteration >= qa.maxIterations` → **escalate** (below). Else spawn `dw:dev` with `mode: rework` (same inputs, same `workdir`), then QA again (step 2).
   - `blocked` → notify, **stop** (2.4).

**Merge check** *(lanes)*: `git fetch <remote>`, then `git merge-tree --write-tree <remote>/<baseBranch> <branch>`. On failure (conflict), spawn `dw:dev` with
```
ticket: <ID>
mode: resume
branch: <branch>
workdir: <path>
shared: serialised | solo   # same as the lane
conflict: base
```
It merges the base branch, reruns the verification and pushes; the ticket status does not change. `done` → delivered. `blocked` → stop (2.4). This is a step, not a status (state-machine.md).

**Concurrency** *(lanes)*: spawn every agent of a round in **one message**, in the background, so the lanes run at the same time; handle each `DW_RESULT` as it arrives, lane by lane, and start the next step of that lane only. A free lane is refilled at the next round (2.1). Never wait for all lanes to finish before reacting to one.

### Escalation

1. Add label `labels.escalated` to the ticket (status stays `qaFailed`).
2. Comment, first line exactly `[dw:run] escalated`, then: iterations done, the recurring failure in at most 3 lines, pointer to the last QA report.
3. Notify: `node "${CLAUDE_PLUGIN_ROOT}/hooks/scripts/notify.mjs" "dw: escalation" "<ID> failed QA <n> times"`.
4. **Stop** (2.4): an escalation always ends the run.

### 2.4 Stop

A `blocked` result or an escalation ends the run. Start no new step and no new round. *(lanes)* Let the other running agents finish their current step (never kill an agent mid-write), read their hand-backs, then recap. Their worktrees stay in place: the next run reuses them (the ticket is in `inProgress`, `inQa` or `qaFailed`).

Without lanes, between tickets always return to a clean base branch: `git switch <baseBranch>` and `git pull --ff-only <remote> <baseBranch>`.

## 3. Recap

Print, in `language`:

1. **Delivered this run**: ID — title — PR URL.
2. **To review** (all tickets in status `readyForReview` in scope, not only this run's), with PR URLs; complete with the forge `list_open_prs(<baseBranch>)` for PRs whose ticket you could not match.
3. **Blocked**: `todo` tickets not ready, each with its blockers and their status (e.g. "ENG-14 ← ENG-12 (Ready for Review)").
4. **Escalated / stopped**: ticket, reason, what the user must do.
5. **Docs PRs** opened this run.
6. *(lanes, only when non-empty)* **Worktrees kept**: path, ticket, status, and why (interrupted lane, reused next run; dirty tree, clean by hand).
7. **Next step**: "Review and merge the PRs above, then rerun `/dw:run`." when tickets are only waiting on reviews.

Then notify: `node "${CLAUDE_PLUGIN_ROOT}/hooks/scripts/notify.mjs" "dw: run finished" "<n> PR(s) to review"`.
