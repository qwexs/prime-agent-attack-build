---
name: attack
description: Audit a proposed implementation plan before code. Map the existing seam, draft one plan, fan out independent skeptics, close non-product questions, and validate the corrected plan. Use when the user asks to attack or stress-test a plan, or when a substantial safety-sensitive implementation lacks a validated plan. Do not use to write code.
license: MIT
compatibility: Prime Agent CLI with RLM subagents and agent_message.
metadata:
  target: prime-agent
---

# Attack

Run a read-only plan audit. Do not implement, mutate repository state, or start a second attack because a question or finding appeared.

## Brief

Use the goal and recommendation already present in the conversation. Pack the complete brief into every child prompt because RLM children do not inherit the parent conversation.

If the request references a missing recommendation or plan, infer only the smallest plan supported by the request and repository. Put unresolved assumptions into the plan and close them later. Ask the user only for a true product fork.

## Steps

### 1. Understand the seam

Use a quick read budget: repository instruction files and documentation index when present, then at most four targeted code, schema, test, or source-of-truth files. One targeted search may locate a named symbol. Do not follow the whole import graph or map the repository.

- If the seam and files are already clear, inspect them directly.
- If the seam is unclear, spawn one read-only child named `attack-understand-seam`. It must return:
  - purpose;
  - `entry → state/write owner → output or external effect`;
  - authority and safety boundaries;
  - nearest focused verification surface;
  - unknowns;
  - every opened path.

The child must not edit, plan, install dependencies, start services, deploy, migrate data, or send live traffic. If it cannot identify the seam inside the budget, it returns the uncertainty and next best file or symbol instead of expanding scope.

Done when the current seam is identified or explicitly unknown.

### 2. Write one plan

Return:

- goal;
- approach through the existing seam;
- acceptance criteria;
- write set;
- protected assets and safety constraints;
- non-goals;
- focused test or evidence command;
- files opened;
- assumptions.

Prefer the smallest deep change. Do not invent a parallel abstraction or expand into adjacent lifecycle work without authorization. An empty write set is valid only when the seam inspection shows no implementation is needed.

### 3. Attack the plan

Spawn three read-only children in one turn. Each receives the full brief, plan, named files, the same small read budget, and one independent dimension:

```python
requirements = await rlm(requirements_prompt, name="attack-requirements")
feasibility = await rlm(feasibility_prompt, name="attack-feasibility")
safety = await rlm(safety_prompt, name="attack-safety")
```

- **requirements** — repository instructions, source-of-truth documents, and stated acceptance;
- **feasibility** — current code seam, interfaces, tests, and whether the write set can achieve the plan;
- **safety** — authorization, protected assets, side effects, scope expansion, and credible failure modes.

Children reply through `agent_message`. Need at least 2/3 usable attack reports. Empty findings are valid only after the assigned files were inspected.

#### Optional blast-radius branch

The safety reviewer decides whether the concrete proposal has a credible risk of serious harm. Do not trigger this merely because a low-risk edit touches money, state, schemas, migrations, lifecycle, delivery, pipelines, concurrency, or an external service.

When triggered, the existing safety reviewer—not a fourth reviewer—must add:

1. direct and credible indirect affected surfaces;
2. **one safety-critical invariant** whose failure would cause the most serious plausible harm;
3. current read-only evidence or preconditions;
4. the exact safe command or focused check that must prove the invariant after implementation;
5. remaining unproven claims.

A future implementation cannot be proved during a plan audit. Mark it unproven and make its proof part of acceptance for `build`.

### 4. Close

Resolve every non-product question from the brief, repository evidence, and attack reports. Default to the smallest authorized change.

Ask the user one closed question only when two incompatible product choices remain and repository evidence does not choose between them. Apply the answer to the same plan. Do not restart attack.

### 5. Validate

Validate the corrected plan across requirements, feasibility, and safety. Use independent children again only when they add evidence. A pass requires inspected files, not model agreement.

If the blast-radius branch triggered, validation also requires one precise invariant and an executable post-implementation proof path. Do not claim the future behavior is already proven.

Need all three dimensions usable and passing.

## Status

| Status | When | Next |
|---|---|---|
| `validated` | questions closed and all three dimensions pass | stop; offer `build`; do not code here |
| `blocked` | one true product fork remains | ask it here, then continue validation |
| `failed` | evidence is unusable or a dimension fails | report the blocker; do not repeat attack unless the goal changes |

## Report

Return a short report in the user's language: status, corrected plan, closed answers, remaining questions, attack findings, validation evidence, and the optional critical invariant/proof path. Then stop.
