---
name: parallel-worktree-concurrency
description: Manage safe parallel git worktrees for concurrent Codex tasks by running repo readiness checks, enforcing isolation and naming rules, creating one task per branch and worktree, and maintaining shared coordination files. Use when a user asks to create or manage worktrees, run parallel tasks in the same repo, or set up worktree-based concurrency for Codex.
---

# Parallel Worktree Concurrency

## Overview

Enable safe parallel development by preparing a repo for worktrees, enforcing isolation, and coordinating tasks via `.codex/parallel/`. This skill only opens and manages worktrees; do not begin task work until readiness checks fully pass.

## Global Hard Rules

- Never develop in the main working directory for task work.
- Map every task to exactly one git branch and one git worktree.
- Run Phase 0 (Repo Readiness Check) first, every time.
- If readiness is NEEDS-FIX, fix and re-check before continuing.
- Store all shared state under `.codex/parallel/`.
- Place all worktrees under `.worktrees/`.
- Write all decisions that affect other worktrees.
- No parallel work is considered observable or valid unless `EVENTS.log` and `TASKS.md` are kept in sync.
- Treat any rule violation as a skill failure.

## Directory and Naming Conventions

- Worktrees root: `.worktrees/<task-id>-<slug>/`
- Branch name: `codex/<task-id>-<slug>`
- Shared coordination hub: `.codex/parallel/`
  - `ENV.md`
  - `BOUNDARY.md`
  - `TASKS.md`
  - `DECISIONS.md`
  - `MERGE.md`
  - `EVENTS.log`

## Notification Scheme A (Repo-Native Event Log)

### Purpose

Maintain a minimal, repo-native event and status signaling mechanism so a human can observe parallel Codex agents without direct interaction.

### Event Stream Rules

- File: `.codex/parallel/EVENTS.log`
- Append-only: one line per event
- No rewrites or deletions
- Chronological order only
- Do not infer state without writing an explicit event.
- Do not use external services or direct human communication outside the repo.

### Event Format (Single Line, Stable Keys)

```
timestamp=<ISO-8601> task=<task-id> status=<STATUS> agent=<agent-id> worktree=<path> note="<short free text>"
```

Example:

```
timestamp=2026-01-05T17:10:22+08:00 task=t-002 status=PR-READY agent=codex-2 worktree=.worktrees/t-002-ui note="build and tests passed"
```

### Status Enum (Must Match TASKS.md)

- `TODO`
- `DOING`
- `BLOCKED`
- `PR-READY`
- `DONE`
- `NEEDS-DECISION`

### Mandatory Write Points

Append a line to `EVENTS.log` when:

- Worktree bootstrap completes
- Task status changes
- Task becomes `BLOCKED`
- Task reaches `PR-READY`
- Task is marked `DONE`

### TASKS.md Synchronization Rule

- Any status written to `EVENTS.log` must also be reflected in `TASKS.md`.
- `TASKS.md` is the current state.
- `EVENTS.log` is the historical timeline.
- `EVENTS.log` never replaces `TASKS.md`.

### Failure Handling

If an agent cannot proceed:

- Set `status=BLOCKED` in `TASKS.md`.
- Append a `BLOCKED` event with a clear note.
- Silent failure is forbidden.

## Phase 0: Repo Readiness Check (Mandatory)

### 0.1 Detect Repo Profile

Scan the repo root and determine:

- Node / JS: `package.json`, `pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`
- iOS: `ios/Podfile`, `*.xcodeproj`, `*.xcworkspace`
- Android: `android/build.gradle*`, `gradlew`
- Monorepo: `pnpm-workspace.yaml`, `turbo.json`, `nx.json`, `lerna.json`
- Other: `Cargo.toml`, `go.mod`, `pyproject.toml`, `requirements.txt`

Write a repo profile summary at the top of `.codex/parallel/ENV.md`:

- Project type(s)
- Package manager(s)
- Monorepo: yes/no
- Platforms: Node / iOS / Android

### 0.2 Parallel Safety Checks

For each check, classify the result as PASS or NEEDS-FIX:

A. Git validity
- `.git` exists
- `git status` works

B. Existing worktrees (if any)
- `git worktree list`
- All worktrees are inside `.worktrees/`
- All worktrees follow naming rules

C. `.gitignore` coverage (critical)
- Node: `node_modules/`, `.turbo/`, `.next/`, `.vite/`, `dist/`, `build/`
- iOS: `Pods/`, `xcuserdata/`, `*.xcuserstate`, `DerivedData/` in repo
- Android: `**/build/`, `.gradle/`, `local.properties`
- Common: `.DS_Store`, `*.log`, `.env.local` (policy dependent)

D. Dependency and cache strategy defined
- Node: npm / yarn / pnpm identified
- iOS: Pods per worktree? DerivedData path?
- Android: Gradle user home vs repo-local outputs

E. Fixed or absolute output paths
- Detect scripts writing to `../build`
- Detect scripts writing to repo-root build directories
- Detect hardcoded Xcode DerivedData paths
- Detect Android `buildDir` overrides to shared locations

F. CI / Jenkins risk indicators (non-blocking, must warn)
- `git clean -xfd`
- Assumptions of single checkout directory

### 0.3 Phase 0 Result

- If all checks PASS, proceed.
- If any check is NEEDS-FIX, enter Phase 1.
- Record overall readiness status, risks, and notes in `ENV.md`.

## Phase 1: Auto-Fix for Worktree Compatibility (Only if NEEDS-FIX)

### 1.1 Create Required Directories

Create if missing:

- `.worktrees/`
- `.codex/parallel/`
- `.codex/bin/` (optional)

### 1.2 Patch `.gitignore` (Append Only)

Rules:

- Never rewrite existing content.
- Append a clearly marked block:
  - `# codex-parallel`
- Append only entries relevant to the detected repo profile.
- If `BOUNDARY.md` forbids touching iOS ignore rules, do not modify; emit a warning instead.

### 1.3 Write Isolation Policy to `ENV.md`

Specify explicitly:

- Node: `node_modules` per worktree; pnpm/yarn cache shared.
- iOS: `Pods` per worktree; DerivedData at `.xcode/DerivedData` under the worktree.
- Android: Gradle user home shared; `.gradle/` and `**/build/` per worktree.

### 1.4 (Optional) Install `wt` Helper Script

Location: `.codex/bin/wt`

Purpose: create / enter / remove worktrees safely for humans and Codex.

Document usage in `ENV.md` if installed.

### 1.5 Re-run Phase 0

- Re-check readiness.
- Must reach full PASS.
- If not, stop and report.

## Phase 2: Task System Initialization

Create the following if missing:

- `BOUNDARY.md`: define what cannot be changed, directory or API boundaries, and ownership.
- `TASKS.md`: task table with statuses `TODO | DOING | BLOCKED | PR-READY | DONE | NEEDS-DECISION`.
- `DECISIONS.md`: irreversible or cross-worktree decisions only.
- `MERGE.md`: merge order, rebase vs squash, conflict resolution rules.
- `EVENTS.log`: append-only event stream for status signaling.

## Phase 3: Create Worktree and Begin Parallel Work

### 3.1 Task Creation

Given `TASK_ID`, `SLUG`, and optional `BASE_BRANCH`:

- Create branch: `codex/TASK_ID-SLUG`
- Create worktree: `.worktrees/TASK_ID-SLUG`
- Register the task in `TASKS.md`:
  - Branch
  - Worktree path
  - Status = `TODO`
  - Owner = current Codex instance

### 3.2 Worktree Bootstrap (Mandatory)

Inside the worktree:

- Install dependencies.
- Generate local configs.
- Configure DerivedData / build dirs.
- Run a minimal build or health check.
- Append a bootstrap-complete event to `EVENTS.log`.

If bootstrap fails:

- Mark task as `BLOCKED` in `TASKS.md`.
- Append a `BLOCKED` event with a clear note.
- Explain why.

### 3.3 Task Execution Rules

- Work only inside the assigned worktree.
- Use commit format: `TASK_ID: summary`.
- Update `TASKS.md` on status changes.
- Append a status-change event to `EVENTS.log` every time `TASKS.md` changes status.
- Write cross-cutting decisions to `DECISIONS.md`.

### 3.4 Task Completion

When done:

- Set status = `PR-READY`.
- Append a `PR-READY` event to `EVENTS.log`.
- Provide change summary, verification steps, and merge notes (risk, conflicts).

## Merge Behavior (Explicit Only)

- Do not merge unless explicitly instructed.
- Follow `MERGE.md`.
- Resolve conflicts using `BOUNDARY.md`.
- Log decisions.
- After merge: remove worktree, optionally delete branch, mark task `DONE`, and append a `DONE` event.

## Final Constraint

This skill exists only to enable safe parallel worktrees. If readiness, isolation, or coordination cannot be guaranteed, stop and report clearly.
