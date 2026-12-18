---
name: build
description: Implement a validated plan with minimal changes, focused tests, real-artifact evidence, and independent diff review. Can distribute independent implementation units to isolated RLM subagents while the parent owns shared seams and integration. Use when the user asks to build or implement an agreed plan, especially after attack. Do not use only to audit a plan. Do not commit or operate live services unless a higher-level repository workflow explicitly owns that action.
license: MIT
compatibility: Prime Agent CLI with RLM subagents and agent_message.
metadata:
  target: prime-agent
---

# Build

Implement the agreed plan in the target parent worktree. The parent remains the sole owner of the overall contract, integration, final evidence, and user-facing status. Do not start a second build because a test failed or review found an issue. Repository-specific instructions and explicit user constraints take precedence.

## Brief

Use the validated plan from the current conversation: goal, acceptance, write set, protected assets, non-goals, test command, and safety constraints. Include any critical invariant and post-implementation proof path produced by `attack`.

Pack the complete brief into every child prompt because RLM children do not inherit the parent conversation. If no concrete plan exists, ask for it once instead of inventing a large design.

## Steps

### 1. Choose implementation owners

Read the repository instructions, source-of-truth documents, and named seam before delegating. Implement sequentially in the parent by default.

Use parallel writer children only when the plan contains at least two worthwhile leaf units that each have:

- exact acceptance and a stable input contract;
- no dependency on another parallel unit;
- a structurally disjoint write set, including tests, fixtures, exports, registration, configuration, and generated outputs;
- one safe local check;
- enough work to justify coordination and integration.

Before spawning writers, record a small dispatch table: `unit → owner → allowed paths → local check`. Keep shared interfaces, schemas and migrations, orchestration, cross-unit tests, protected assets, and critical-invariant work parent-owned. If independence or the expected benefit is unclear, keep the work in the parent.

Give each writer an isolated worktree or copy created from the same known baseline. Do not let parallel writers edit the target parent worktree or the same paths. If the current uncommitted state cannot be reproduced safely in the isolated workspace, use the sequential path instead.

When runtime depth permits, a level-one module owner may spawn level-two children only for independent nested leaves or read-only local review. It must pass the full brief to each child, keep one owner per path, integrate and check their results itself, and return one aggregate module result to the parent. The root parent does not coordinate level-two children directly. If nested admission is unavailable, the level-one owner completes the leaves itself and reports the limitation. Prefer read-only level-two review unless nested writer work clearly saves more than it costs.

### 2. Implement verifiable units

Work through the existing interface rather than creating a parallel abstraction.

- Keep one implementation owner for every shared path or stateful seam.
- Sequence each owned unit as change → direct check → result.
- Make the smallest deep change that satisfies acceptance.
- Do not expand into adjacent lifecycle work.
- Add or update focused tests at the nearest existing verification seam.
- Use the repository's native narrow test runner. Do not install a new runner merely for this task.

Start independent children in the same turn, retain their handles, and let results arrive through `agent_message` or named result files. Do not poll or sleep while they work.

Every writer prompt must name its workspace, baseline, allowed and protected paths, acceptance, local command, and non-goals. A writer must not change the shared contract or dependencies, edit outside its assigned paths, operate live services, or run `git add`, `commit`, `merge`, `rebase`, `reset`, or `clean`.

Each writer returns:

- status and short summary;
- exact changed and untracked paths;
- local command and exit status;
- a complete patch or its result path;
- blockers and assumptions.

The parent, or the level-one owner for nested work, verifies the paths, reads and applies accepted patches one at a time, and reruns the stated local check. Reject an out-of-scope, conflicting, incomplete, or red result. The owning parent then completes that unit itself; do not spawn a competing fixer.

Done when the parent can list final changed files, test files, the exact test command, and a short integrated implementation summary. An empty changed-file list is valid only when inspected evidence shows no implementation is needed.

### 3. Test and prove

After all accepted work is integrated in the target parent worktree, run the focused test command from its native working directory. `passed` requires exit status 0. Child-local success is unit evidence only.

Compilation, type checking, mocks, model agreement, and self-report prove only what they directly exercise. They do not replace real-artifact evidence when acceptance concerns runtime behavior.

If `attack` supplied a critical invariant, run its exact safe proof command or the closest repository-native equivalent against the integrated artifact. Report:

- the invariant;
- exact command or diagnostic;
- result;
- what it proves;
- what remains unproven.

Do not deploy, migrate shared data, send live traffic, restart services, or use destructive commands as proof unless the user and repository workflow explicitly authorized that operation.

If a test or proof fails, make one parent-owned fix pass inside the same write set, then retest once. If it still fails, report `failed` and stop.

### 4. Review proportionally

The parent first inspects the integrated diff and evidence itself. Use independent review only where it adds material confidence. Choose the smallest review set that matches the risk:

- **Small, isolated change with direct focused evidence:** parent-only review; do not spawn a review child.
- **One substantive seam or one dominant risk:** spawn one read-only reviewer for that dimension.
- **Substantial multi-seam, migration, concurrency, security, data-integrity, or shared-state change:** spawn up to three read-only reviewers in one turn for the relevant dimensions.

Available dimensions:

- **correctness** — bugs against the plan and current interfaces;
- **tests** — missing acceptance coverage and claims stronger than the evidence;
- **safety** — unauthorized side effects, protected assets, shared-state collisions, migrations, and scope expansion.

A full three-axis review is a risk-based option, not a mandatory closeout ritual. Do not delegate a question that the parent can answer cheaply from the diff, a focused command, or existing evidence. Do not spawn duplicate reviewers for the same dimension.

Every reviewer receives the plan, integrated implementation summary, exact scoped files or diff, test evidence, protected assets, and one concrete review dimension. Children reply through `agent_message`. Empty findings are valid only after inspecting the scoped diff or changed files. Cap reports at eight concrete findings.

### 5. Verify and close findings

Verify each finding against the target working tree with read-only evidence. Drop unsubstantiated findings. Distinguish a production defect from an optional evidence improvement; a reviewer caveat does not automatically expand acceptance or require another test.

If a confirmed finding survives, report `blocked` and ask once whether to fix it in the same build unless that authorization was already given. If authorized, make one parent-owned fix inside the agreed write set and rerun only the focused tests and invariant proof affected by that fix.

Re-review proportionally:

- Re-run only the dimension that raised the finding, plus any dimension materially affected by the fix.
- Test-only or documentation-only evidence changes normally need parent verification, not another correctness/safety child.
- Repeat a full multi-axis review only when the fix materially changes a shared contract, migration, transaction boundary, permissions, destructive behavior, or multiple production seams.
- Default budget is one initial review round and one targeted follow-up round. Exceed it only for an unresolved high-severity safety/data-loss risk or when the user explicitly asks for exhaustive repeated review.

Do not start another build for the same plan, and do not keep reopening a green build solely to satisfy increasingly narrow reviewer evidence preferences.

## Status

| Status | When | Next |
|---|---|---|
| `done` | integrated tests and required invariant proof pass; all accepted changes stay within their ownership; no confirmed findings | stop; the repository's outer workflow decides whether to commit |
| `blocked` | evidence passes but confirmed review findings or a required scope decision remain | ask once whether to fix or expand scope here |
| `failed` | implementation or required evidence remains red after the allowed pass | report the exact failing evidence and stop |

A rejected child result is a fallback to parent implementation, not a new build or a success claim.

## Report

Return a short report in the user's language: status, summary, changed files, tests, critical-invariant evidence when applicable, distributed units when used, and confirmed findings. Do not claim checks that were not run.
