---
name: build
description: Implement a validated plan with minimal changes, focused tests, real-artifact evidence, and independent diff review. Use when the user asks to build or implement an agreed plan, especially after attack. Do not use only to audit a plan. Do not commit or operate live services unless a higher-level repository workflow explicitly owns that action.
license: MIT
compatibility: Prime Agent CLI with RLM subagents and agent_message.
metadata:
  target: prime-agent
---

# Build

Implement the agreed plan in the parent worktree. Do not start a second build because a test failed or review found an issue. Repository-specific instructions and explicit user constraints take precedence.

## Brief

Use the validated plan from the current conversation: goal, acceptance, write set, protected assets, non-goals, test command, and safety constraints. Include any critical invariant and post-implementation proof path produced by `attack`.

Pack the complete brief into every child prompt because RLM children do not inherit the parent conversation. If no concrete plan exists, ask for it once instead of inventing a large design.

## Steps

### 1. Implement verifiable units

Read the repository instructions, source-of-truth documents, and named seam. Work through the existing interface rather than creating a parallel abstraction.

- Keep one implementation owner for shared state. Delegate writes only when targets are structurally disjoint.
- Sequence work as small units: change → direct check → next unit.
- Make the smallest deep change that satisfies acceptance.
- Do not expand into adjacent lifecycle work.
- Add or update focused tests at the nearest existing verification seam.
- Use the repository's native narrow test runner. Do not install a new runner merely for this task.

Done when you can list changed files, test files, the exact test command, and a short implementation summary. An empty changed-file list is valid only when inspected evidence shows no implementation is needed.

### 2. Test and prove

Run the focused test command from its native working directory. `passed` requires exit status 0.

Compilation, type checking, mocks, model agreement, and self-report prove only what they directly exercise. They do not replace real-artifact evidence when acceptance concerns runtime behavior.

If `attack` supplied a critical invariant, run its exact safe proof command or the closest repository-native equivalent against the implemented artifact. Report:

- the invariant;
- exact command or diagnostic;
- result;
- what it proves;
- what remains unproven.

Do not deploy, migrate shared data, send live traffic, restart services, or use destructive commands as proof unless the user and repository workflow explicitly authorized that operation.

If a test or proof fails, make one fix pass inside the same write set, then retest once. If it still fails, report `failed` and stop.

### 3. Review

Spawn three read-only children in one turn. Each receives the plan, implementation summary, changed files or diff, and one dimension:

```python
correctness = await rlm(correctness_prompt, name="build-correctness")
tests = await rlm(tests_prompt, name="build-tests")
safety = await rlm(safety_prompt, name="build-safety")
```

- **correctness** — bugs against the plan and current interfaces;
- **tests** — missing acceptance coverage and claims stronger than the evidence;
- **safety** — unauthorized side effects, protected assets, shared-state collisions, and scope expansion.

Children reply through `agent_message`. Empty findings are valid only after inspecting the diff or changed files. Cap reports at eight concrete findings.

### 4. Verify findings

Verify each finding against the working tree with read-only evidence. Drop unsubstantiated findings.

If findings survive, report `blocked` and ask once whether to fix them in the same build. If authorized, make one fix pass, rerun the focused test and invariant proof, then repeat the three review dimensions. Do not start another build for the same plan.

## Status

| Status | When | Next |
|---|---|---|
| `done` | tests and required invariant proof pass; no confirmed findings | stop; the repository's outer workflow decides whether to commit |
| `blocked` | evidence passes but confirmed review findings remain | ask once whether to fix them here |
| `failed` | implementation or required evidence remains red | report the exact failing evidence and stop |

## Report

Return a short report in the user's language: status, summary, changed files, tests, critical-invariant evidence when applicable, and confirmed findings. Do not claim checks that were not run.
