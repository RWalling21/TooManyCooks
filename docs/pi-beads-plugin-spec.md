# TooManyCooks Plugin Specification

## 1. Purpose

Build a project-local or packaged Pi extension that helps one or more coding agents coordinate through Beads (`bd` / `beads`) without leaving Pi. The extension should guide agents through the full work lifecycle:

1. Discover current Beads issues and ready work.
2. Claim an issue and role safely.
3. Automatically create an isolated git worktree for the issue.
4. Hand the agent a task-specific implementation prompt.
5. Track progress back to Beads.
6. Validate the work through automated tests plus explicit user review.
7. Acquire a merge slot, merge locally, resolve conflicts with user-visible review, close the issue, and release the slot.

The extension is not a replacement for Beads. It is an orchestration layer that turns the existing Beads CLI workflow into Pi commands, tools, status UI, and guardrails.

**Simplicity is the top project constraint.** TooManyCooks should feel like a thin, predictable workflow helper: a few memorable `tmc-*` commands, small typed wrappers around existing Beads CLI operations, minimal UI, and no hidden automation unless the user explicitly opts in.

## 2. Goals

- Provide a single `/tmc-start` flow that can select/claim ready work and automatically create a new worktree.
- Provide an agent-callable tool suite for Beads operations with typed inputs and normalized JSON results.
- Keep humans in control for review and risk: every issue/error is brought directly to the user; merge requires passing tests and user review.
- Support parallel agents by using Beads issue claiming, git worktrees, and `bd merge-slot`.
- Persist extension state in the Pi session so a restarted Pi instance can recover the current issue/worktree/role.
- Generate concise, repeatable prompts for agents so they work in the newly created worktree and update the correct issue.
- Keep the first implementation small: wrap Beads CLI commands, avoid direct database access, and avoid custom Beads metadata.

## 3. Non-goals for v1

- Building a separate Beads database client.
- Replacing Beads dependency logic or merge-slot semantics.
- Fully automated conflict resolution without agent/human review.
- Managing remote PR review platforms or PR creation.
- Multi-agent spawning from one Pi process. The extension coordinates agents already running in Pi; later versions may add sub-agent/session spawning.

## 4. Assumptions

- Beads is an essential prerequisite. If `bd`/`beads` is unavailable or uninitialized, TooManyCooks stops and tells the user to fix Beads first.
- The repository is a git repository.
- Worktrees are managed by `bd worktree` where possible.
- Issue readiness should use `bd ready`, not only `bd list --ready`, because Beads applies blocker-aware semantics in `bd ready`.
- Atomic issue claiming should use `bd update <id> --claim`.
- Merge serialization should use `bd merge-slot acquire/release`.

## 5. User experience

### 5.1 Primary commands

| Command | Purpose |
|---|---|
| `/tmc-ready [filters]` | Show ready issues. |
| `/tmc-start [issue-id] [--role role]` | Claim/select ready issue, automatically create a new worktree, inject implementation prompt. |
| `/tmc-status` | Show current issue, role, worktree, git state, validation, and merge-slot state. |
| `/tmc-note <text>` | Append progress note to current issue. |
| `/tmc-validate [profile]` | Run tests, collect proof artifacts, generate an HTML review report, and request user review. |
| `/tmc-merge` | Require tests + user review, acquire merge slot, merge locally, close issue if successful. |

Optional advanced commands, added only if they remain simple in implementation:

| Command | Purpose |
|---|---|
| `/tmc-claim <issue-id> [--role role]` | Claim an issue without starting worktree setup. |
| `/tmc-abort` | Safely abandon/release current workflow after confirmation. |
| `/tmc-config` | Show the config path and current effective config. |

### 5.2 Agent-visible tools

The extension should register tools so the LLM can act without raw shell parsing:

| Tool | Description |
|---|---|
| `tmc_ready` | Return normalized ready issues from `bd ready --json` or parse fallback. |
| `tmc_show` | Show one or more issues with long details. |
| `tmc_claim` | Run atomic claim and record a simple Beads note for role/context. |
| `tmc_note` | Append note/comment to an issue. |
| `tmc_worktree_create` | Create a new worktree for the issue. Reuse only if the exact issue worktree already exists and the user approves. |
| `tmc_validation_run` | Run tests, capture stdout/stderr/exit code, and record proof artifact paths. |
| `tmc_merge_slot` | Check/acquire/release merge slot with simple local safety state. |
| `tmc_merge_finish` | Close issue, suggest next issue, clean up worktree if configured. |

The default Pi `bash` tool remains available for coding, but the TooManyCooks workflow uses typed tools for reliability and renderable status.

## 6. Workflow design

### 6.1 Discover ready work

1. Detect CLI binary: prefer `bd`, then `beads`, unless configured.
2. Verify repository context:
   - `git rev-parse --show-toplevel`
   - `bd where`
   - `bd status --json` if available
3. Fetch ready work:
   - `bd ready --json --limit N` preferred.
   - If JSON is unavailable, parse plain output as fallback and surface a warning.
4. Present selectable list in Pi UI with priority, type, title, assignee, labels, and blockers if available.

### 6.2 Claim role and issue

1. Role choices are simple local labels for prompting only, e.g. `implementer`, `reviewer`, `tester`, `merger`, `docs`.
2. Claim issue atomically:
   - `bd update <id> --claim`
3. Do not write custom Beads metadata. If role/context should be visible, append a concise Beads note instead.
4. Persist state with `pi.appendEntry('tmc-state', state)`.
5. Update Pi status line/widget: `issue-id | role | worktree | tests | user-review | merge-slot`.

### 6.3 Create worktree

Suggested branch/worktree naming:

- Branch: `tmc/<issue-id>-<slug>`
- Worktree directory: `../<repo-name>-wt/<issue-id>-<slug>` or configurable template.

Flow:

1. Always create a new issue worktree automatically during `/tmc-start`.
2. Check existing worktrees only to avoid name collisions. If the exact issue worktree already exists, ask the user whether to reuse or stop.
3. Create worktree:
   - `bd worktree create <name> --branch <branch>` if supported.
   - fallback: `git worktree add -b <branch> <path>`.
4. Start the work prompt against the new worktree. v1 may keep the same Pi process but every generated instruction and tool call must target the new worktree path explicitly.
5. Add Beads note: “Started work in branch/worktree …”.

### 6.4 Implementation prompt injection

After successful start, the extension sends a user message to Pi:

```text
You are working on Beads issue <id> as role <role>.
Worktree: <path>
Branch: <branch>

Read the issue details, inspect the code, implement the smallest correct change, update tests/docs, run tests, collect screenshots/videos if behavior is user-visible, and keep Beads notes concise. Bring any issue, uncertainty, failing test, visual mismatch, or merge conflict directly to the user for manual review. Do not close or merge until `/tmc-validate` has generated an HTML review report and the user has approved merge.
```

### 6.5 Progress tracking

- Add a note at important milestones: started, design found, implementation complete, tests pass/fail, user review result, merge attempt, conflict resolution.
- Optional event hook: after agent turn ends, if files changed and no note was added recently, set widget reminder to update Beads.
- Avoid spamming notes on every tool call.

### 6.6 Validation

Validation is testing plus user review. Test commands live in `.pi/toomanycooks.json`:

```json
{
  "validation": {
    "default": ["npm test", "npm run lint"],
    "quick": ["npm test -- --runInBand"],
    "docs": ["npm run docs:check"]
  }
}
```

Validation and review flow:

1. Ensure all commands run in the issue worktree.
2. Run test commands sequentially with timeouts. Tests are the automated validation source of truth.
3. Stop on first failing test unless the user explicitly asks to continue.
4. If functionality is user-visible, collect proof artifacts: screenshots, screen recordings/videos, logs, and before/after notes.
5. Generate an HTML review report in the worktree, e.g. `tmc-review/<issue-id>.html`, linking or embedding screenshots/videos where practical.
6. Bring the report directly to the user and request explicit manual approval.
7. Only allow `/tmc-merge` after tests pass and user review is approved. No silent override.

### 6.7 Merge and conflict resolution

Merge flow should be conservative:

1. Check clean worktree:
   - `git status --porcelain`
2. Confirm tests passed and user review was approved.
3. Acquire merge slot:
   - `bd merge-slot acquire`
4. Update local target branch:
   - configurable target, default `main`.
   - local merge only; no PR creation is needed.
   - `git checkout main`, then optionally `git pull --ff-only` only if configured.
5. Merge feature branch:
   - `git merge --no-ff <branch>` or configured strategy.
6. If conflicts occur:
   - keep merge slot held.
   - inject conflict-resolution prompt.
   - require tests and user review after conflict resolution.
   - bring conflicts directly to the user; do not hide or auto-resolve uncertain conflicts.
   - do not close issue until merge commit exists, tests pass, and user review approves.
7. On success:
   - `bd close <issue-id> --reason "Merged <branch>" --suggest-next`
   - no PR creation and no push in v1; merge is local.
   - release merge slot: `bd merge-slot release`
   - optionally remove worktree after confirmation.
8. On failure:
   - ask whether to abort merge and release slot, or keep slot for manual repair.

## 7. Pi extension architecture

### 7.1 Location and packaging

Recommended project-local development layout:

```text
.pi/extensions/toomanycooks/index.ts
.pi/extensions/toomanycooks/config.ts
.pi/extensions/toomanycooks/tmc.ts
.pi/extensions/toomanycooks/git.ts
.pi/extensions/toomanycooks/state.ts
.pi/extensions/toomanycooks/ui.ts
.pi/toomanycooks.json
```

Later package layout:

```json
{
  "name": "pi-toomanycooks",
  "keywords": ["pi-package"],
  "dependencies": {
    "typebox": "latest"
  },
  "pi": {
    "extensions": ["./src/index.ts"],
    "skills": ["./skills"],
    "prompts": ["./prompts"]
  }
}
```

### 7.2 Extension API usage

- `pi.registerCommand()` for human-facing slash commands.
- `pi.registerTool()` for agent-callable workflow actions.
- `pi.on('session_start')` to restore state and set widgets/status.
- `pi.on('agent_end')` to refresh status/reminders.
- `pi.appendEntry()` to persist state transitions.
- `ctx.ui.select/confirm/input/notify/setStatus/setWidget` for interactive flows.
- `pi.exec()` for CLI calls rather than shell string assembly where possible.
- `ctx.waitForIdle()` in commands before session/worktree operations.

### 7.3 State model

```ts
type TooManyCooksState = {
  version: 1;
  issueId?: string;
  issueTitle?: string;
  role?: string;
  assignee?: string;
  branch?: string;
  worktreePath?: string;
  targetBranch?: string;
  validation?: {
    profile: string;
    status: 'unknown' | 'running' | 'passed' | 'failed';
    lastRunAt?: string;
    commands?: Array<{ command: string; exitCode: number; durationMs: number }>;
    reviewReportPath?: string;
    artifacts?: Array<{ type: 'screenshot' | 'video' | 'log'; path: string; caption?: string }>;
    userReview?: 'pending' | 'approved' | 'changes_requested';
  };
  mergeSlot?: {
    status: 'none' | 'held' | 'waiting';
    acquiredAt?: string;
  };
  lastNoteAt?: string;
};
```

State entries are append-only; on session start the extension reconstructs the latest state from custom entries.

## 8. Configuration

Default config file: `.pi/toomanycooks.json`.

```json
{
  "cli": "auto",
  "targetBranch": "main",
  "worktreeRoot": "../{{repo}}-wt",
  "branchTemplate": "tmc/{{issueId}}-{{slug}}",
  "worktreeTemplate": "{{issueId}}-{{slug}}",
  "roles": ["implementer", "reviewer", "tester", "merger", "docs"],
  "validation": {
    "default": [],
    "quick": []
  },
  "review": {
    "reportDir": "tmc-review",
    "requireUserApproval": true
  },
  "merge": {
    "requireTests": true,
    "requireUserReview": true,
    "localOnly": true,
    "removeWorktreeAfterMerge": "ask",
    "releaseSlotOnFailure": "ask"
  },
  "notes": {
    "autoNoteMilestones": true,
    "remindAfterTurnsWithoutNote": 3
  }
}
```

## 9. Safety and permissions

- Prompt before destructive actions: worktree removal, merge abort, force close, reset, clean. No PR creation is in scope; pushing is out of scope for v1.
- Refuse merge if git working tree is dirty unless user explicitly confirms.
- Refuse issue close unless tests passed and user review was explicitly approved.
- Always release merge slot on successful merge; ask before release on failed/conflicted merge.
- Use argument arrays with `pi.exec(command, args)` to avoid command injection.
- Redact secrets in test output and review reports before storing or linking them in Beads notes.
- Bring any issue directly to the user: failing tests, unclear requirements, unexpected diffs, visual regressions, missing screenshots/videos, dirty worktrees, and merge conflicts.

## 10. Error handling

- Missing or uninitialized Beads CLI: stop immediately and tell the user Beads must be fixed first. TooManyCooks assumes Beads is essential.
- Claim fails because another actor claimed issue: refresh ready list and ask user to pick another.
- Worktree exists: offer reuse/open/remove options.
- Test command missing/failing: surface command, profile, and captured output directly to the user.
- Merge-slot busy: display holder/waiters if available; optionally enqueue/wait in future version.
- Conflict detected: update status widget, inject a conflict-resolution prompt, and require user review before continuing.

## 11. Implementation phases

### Phase 1: Minimal viable extension

- CLI detection and config loading.
- `/tmc-ready`, `/tmc-start`, `/tmc-status`, `/tmc-note`.
- Tools: `tmc_ready`, `tmc_show`, `tmc_claim`, `tmc_note`.
- State persistence and status widget.

### Phase 2: Validation basics

- `/tmc-validate` with one configured default test profile.
- HTML review report with screenshots/videos/log links.
- Clear tests/user-review status in `/tmc-status`.
- Basic validation notes back to Beads.

### Phase 3: Merge

- `/tmc-merge` with merge-slot acquire/release.
- Conflict handling prompts that surface issues directly to the user.
- Local merge, issue close, and optional cleanup. No PR creation.

### Phase 4: Polish and package

- Simple custom renderers for tool calls/results only where they reduce confusion.
- Compact dashboard/status view; avoid building a full TUI unless usage proves it is needed.
- Tests with mocked CLI.
- npm/git pi package.
- Skill/prompt templates for specialized roles.

## 12. Testing plan

- Unit test command builders and output parsers.
- Integration test with fake `bd` executable in PATH.
- Git worktree tests in temporary repositories.
- Failure cases:
  - no Beads CLI
  - no git repo
  - claim race
  - dirty worktree
  - test failure or user review changes requested
  - merge conflict
  - merge-slot busy
- Manual dogfood in a real Beads repo with two simultaneous Pi sessions.

## 13. Open questions

1. Should v1 keep the same Pi process while targeting the new worktree path, or launch a second Pi process in that worktree?
2. Which screenshot/video capture commands should be configured per project?
3. Should merge happen in the feature worktree, a dedicated integration worktree, or the main checkout?
4. Which test commands should be auto-detected from project files versus configured explicitly?

## 14. Recommended v1 decision defaults

- Automatically create a new issue worktree in `/tmc-start`.
- Keep the same Pi process in v1, but target every command/prompt at the new worktree path.
- Do not write custom Beads metadata; use simple notes only.
- Merge locally after acquiring the merge slot.
- Require tests plus explicit user review before merge.
- Generate an HTML review report with screenshots/videos/logs to speed user review.
- Do not create PRs in v1.
