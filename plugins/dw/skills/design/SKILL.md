---
name: design
description: Design session with the dw designer on a Claude Design canvas. From a validated Linear Project, designs screens, states and flows, iterates with the product-engineer, then after the human gate snapshots the design into docs/design/ and into the user stories (label designed). Runs between /dw:epic and /dw:spec when design.enabled is true.
argument-hint: "<linear-project-name> [changes]"
disable-model-invocation: true
---

# /dw:design

Plugin root: `${CLAUDE_PLUGIN_ROOT}`. When a plugin file mentions `${CLAUDE_PLUGIN_ROOT}`, it means this path. Follow `${CLAUDE_PLUGIN_ROOT}/reference/agent-relay.md`, including its "Agent-to-agent review" section. You are only the relay: do not design, judge the design or write docs yourself.

1. **Preconditions**: `.claude/workflow.json` exists (else `/dw:bootstrap`); `design.enabled` is true (else tell the user how to enable it: `design.enabled: true` in `.claude/workflow.json`, label `linear.labels.designed`, or rerun `/dw:bootstrap`); `git status --porcelain` empty; base branch up to date (`git fetch`, `git pull --ff-only <remote> <baseBranch>`). Speak in `workflow.json` → `language`.
   Artifacts must be available: an `Artifact` tool or `mcp__claude-artifacts__*` tools exist in this session. If not, stop: Claude Design needs Claude Code ≥ 2.1.281 logged in with a claude.ai Pro/Max/Team account (`/login`), not an API key or a cloud provider.
2. **Project**: first word(s) of `$ARGUMENTS` up to a Project name that exists; the rest, if any, are change requests. If empty, list the team's Projects whose stories are in `productReady` and ask which one. Check the stories are in `productReady`; if not, tell the user to finish `/dw:epic` first and stop. Check that `docs/product/features/<project-slug>.md` exists on the base branch; if not, the product docs PR is not merged: ask whether to wait (recommended) or continue.
3. **Mode**: if `docs/design/<project-slug>.md` exists on the base branch or the stories carry `labels.designed` → `revise`, else `design`.
4. **Run** `dw:designer` with:
   ```
   mode: design | revise
   project: <Project name>
   brief: <the user's words, verbatim>      # design, optional
   changes: <the user's words, verbatim>    # revise
   ```
   Relay `needs_input` rounds to the user. Relay `product_review` rounds to `dw:product-engineer` (`mode: design-review`, same agent instance for the whole session) as described in agent-relay.md, at most `design.maxProductRounds` rounds (default 3), until `draft_ready`.
5. **Gate**: show the canvas URL (remind the user it is private to their claude.ai account until they share it), the screen → artboard table with links, the product review outcome (approved, or the open points), the assumptions. Tell the user they can also comment directly on the canvas and say so. Notify, ask for explicit approval; loop on changes. On approval send `APPROVED` (+ last changes) and wait for `done` (stories labelled `designed`, `## Design` sections written, snapshot in `docs/design/`).
6. **Publish** with `${CLAUDE_PLUGIN_ROOT}/reference/docs-pr.md`: branch `docs/<project-slug>-design`, title `docs(design): <Project name>`, paths `docs/design/`, `docs/INDEX.md`.
7. **Next**: the design PR must be **merged** before `/dw:spec <Project name>` (the em reads `docs/design/<project-slug>.md` from the base branch). In `revise` mode after the spec already exists, tell the user to rerun `/dw:spec` so the em refreshes the tickets' Design sections.
