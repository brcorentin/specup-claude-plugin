# Bootstrap — empty project

`${CLAUDE_PLUGIN_ROOT}` below is the plugin root given in SKILL.md. Agents are run with `${CLAUDE_PLUGIN_ROOT}/reference/agent-relay.md`. Three human gates, four when the design phase is enabled; **no application code is written in this skill**.

## A. Setup

1. Linear: list teams, ask which one. Map statuses and plan labels exactly as in `existing-repo.md` section B (statuses checklist, labels `dw:story`, `dw:ticket`, `dw:escalated`, plus `dw:designed` if the design phase is enabled; app labels come later). Ask about the design phase as in `existing-repo.md` B.7 (recommend yes when the product has a user interface).
2. **Linear Project** for the Foundations work, chosen as in `existing-repo.md` B.2, without the "no default Project" option: **use an existing Project** (picked from the team's list) or **create a new one** (proposed name: "Foundations" translated into `language`, e.g. "Fondations"; description written after gate 1 from the vision). It becomes `linear.project`. Nothing is created before gate 3.
3. Forge: parse `git remote get-url <remote>` (owner, repo, host → type). Base branch: as computed in SKILL.md precondition 4. Record whether the remote base branch **exists** (`git ls-remote --heads <remote> <baseBranch>`): it decides how step E publishes.

## B. Discovery — gate 1

Spawn `dw:product-engineer` with `mode: discovery`, `language: <user's language>` and the user's description of the product (ask for it first if `$ARGUMENTS` is empty). Relay until `draft_ready` (`docs/product/vision.md`, `docs/product/personas.md`, `docs/glossary.md`, `docs/INDEX.md`). Gate. Wait for `done`.

## C. Architecture — gate 2 (before any code)

Spawn `dw:em` with `mode: architecture` and `language: <user's language>`. Relay until `draft_ready` (ADRs `docs/architecture/0001-…`, `docs/architecture/overview.md`, `docs/conventions.md`). Gate: make it explicit to the user that approving fixes the stack before any code is written. Wait for `done`.

## C bis. Design foundations — gate 3 (design phase enabled only)

Skip this section when the design phase is disabled or the ADRs define no user interface (API-only product): say so in one line. Otherwise the app skeleton must not be built blind: the designer sets the visual foundations **before** the Foundations tickets are written.

1. Artifacts must be available (an `Artifact` tool or `mcp__claude-artifacts__*` tools); if not, tell the user the design foundations are skipped and why (Claude Code logged in with a claude.ai account is required), and continue to D.
2. Ask the user whether to **create a Design System artifact** (recommended when no `design.designSystem` link was given in A.1: it becomes the reference of every later `/dw:design`), or to keep the visual direction inside the canvas only.
3. Spawn `dw:designer` with
   ```
   mode: foundations
   language: <user's language>
   project: <the Foundations Project name chosen in A.2>
   designSystem: <link given in A.1> | create | none
   ```
   Relay `needs_input` to the user and `product_review` to the product-engineer instance of gate 1 (`mode: design-review`, agent-relay.md "Agent-to-agent review"), at most 3 rounds, until `draft_ready` (canvas URL, design system URL if created, screen table). Gate: remind the user that the canvas and the design system are private to their claude.ai account. Wait for `done` (`docs/design/<project-slug>.md` and `docs/design/<project-slug>/` written, `designSystem:` in the result).
4. Keep `designSystem:` for D.1.

## D. Provisional config and Foundations — gate 4 (gate 3 without design)

1. Write the provisional `.claude/workflow.json`: `language`, `linear` (with `linear.project` = the chosen Project, and `labels.designed` when the design phase is enabled), `forge`, `packageManager` and `monorepo.tool` from the approved ADRs, `env` from the ADRs (e.g. `docker compose up -d --wait`) or `null`, **`apps: []`**, `design` (from A.1, with `designSystem` = the URL returned in C bis, or the link given, or `null`), `qa.maxIterations: 3`, `run: { "parallel": 1, "worktreesDir": ".dw/worktrees", "install": null }`, `docs.root: "docs"`. Add a `.dw/` line to `.gitignore` (create the file if needed). Write `.claude/settings.json` from `${CLAUDE_PLUGIN_ROOT}/reference/settings.template.json` (no app commands yet; drop the artifact allow rules if the design phase is disabled) and a short `CLAUDE.md` (points to `docs/INDEX.md`, dw commands). Show these three files, and the Project to create (name, description) or the existing one chosen, before writing anything (part of this gate).
2. Create the Linear Project if the user chose "create" (report its URL), then the labels.
3. Spawn `dw:em` with `mode: foundations` and `project: <linear.project>`. With a foundations design, the em reads `docs/design/<project-slug>.md` and adds the design-driven tickets (tokens and theme, app shell, base components, home empty state) with their Design sections. Relay until `draft_ready` (story and tickets in that Project, in Backlog with blocked-by relations, `docs/specs/<project-slug>.md`). Gate. Wait for `done` (tickets in `todo`).

## E. Publish

- **Remote base branch exists**: `${CLAUDE_PLUGIN_ROOT}/reference/docs-pr.md` with branch `dw/bootstrap-<YYYY-MM-DD>`, title `chore: set up dw workflow and foundations plan`, paths `CLAUDE.md`, `.claude/`, `docs/`, `.gitignore` (the foundations design in `docs/design/` travels with it). The user merges it before `/dw:run`.
- **Remote is empty** (no base branch): there is nothing to open a PR against. Create the initial commit locally on `<baseBranch>` (`git switch -c <baseBranch>` if needed, add the same paths plus `.gitignore`/`README.md` if present, commit `chore: initial dw setup`). Do **not** push it: the guard hook forbids pushing to the base branch. Ask the user to push it themselves from their own terminal: `git push -u <remote> <baseBranch>`.

## F. Wrap up

Tell the user, in order:
1. Merge the PR (or push the initial commit), then `git pull`.
2. Complete the Linear checklist if states are missing.
3. Run `/dw:run` to build the Foundations tickets one by one (`run.parallel` stays at 1 until the Foundations are merged: they all touch the same files); review and merge each PR.
4. When the Foundations Project is merged, run `/dw:bootstrap` again: it switches to existing-repo mode and fills `apps[]`, commands and module docs.

When starting the first feature, `/dw:epic` creates its own Project and offers to make it the new `linear.project`; with the design phase enabled, `/dw:design` then designs its screens before `/dw:spec`.

Notify: `node "${CLAUDE_PLUGIN_ROOT}/hooks/scripts/notify.mjs" "dw: bootstrap done" "Foundations planned in Linear"`.
