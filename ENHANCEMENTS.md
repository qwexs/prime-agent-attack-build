# What We Added to Attack and Build

This document explains the design extensions in the packaged skills. The goal was not to add more ceremony. The goal was to make plan review and implementation safer, more reusable, and portable across Prime Agent projects.

## Comparison baseline

The comparison baseline is the earlier local workflow definitions used before this package was created. Those files are not published in this repository, so this document is a design summary rather than a line-by-line historical changelog.

The baseline provided this core split:

- `attack` mapped a proposed plan, asked independent reviewers to challenge it, and stopped before implementation.
- `build` implemented an agreed plan, ran a focused test, reviewed the diff, and reported the result.

The packaged skills keep that split and add the capabilities described below.

## Additions to `attack`

### 1. Conditional seam discovery

`attack` can now delegate one bounded read-only scout when the relevant code path is unclear.

The scout must return:

- the purpose of the seam;
- `entry → state/write owner → output or external effect`;
- authority and safety boundaries;
- the nearest verification surface;
- remaining unknowns;
- every opened path.

This branch is optional. When the seam and files are already known, `attack` reads them directly and avoids the extra delegation.

### 2. A stronger plan contract

The plan now records:

- goal and acceptance criteria;
- the existing seam used by the change;
- write set;
- protected assets and safety constraints;
- non-goals;
- a focused test or evidence command;
- opened files and assumptions.

This gives `build` a concrete implementation contract instead of a narrative recommendation.

### 3. Repository-neutral review dimensions

The three independent attack roles are now generic:

- **requirements** — repository instructions, source-of-truth documents, and acceptance;
- **feasibility** — current interfaces, implementation seam, tests, and write-set viability;
- **safety** — authorization, protected assets, side effects, scope, and credible failures.

The workflow no longer assumes a particular documentation layout, language, test runner, service, or model provider.

### 4. Optional blast-radius analysis

For a proposal with credible risk of serious harm, the existing safety reviewer performs an additional analysis. It is not a fourth reviewer and is not triggered merely because a low-risk edit touches a sensitive-looking file.

The analysis identifies:

1. direct and credible indirect effects;
2. one safety-critical invariant;
3. current read-only evidence or preconditions;
4. the exact safe check required after implementation;
5. claims that remain unproven.

Because `attack` runs before code is changed, it does not pretend to prove future behavior. Instead, it hands the invariant and proof path to `build` as part of acceptance.

### 5. Explicit closure and validation

Non-product questions are resolved from repository evidence. The user is asked only when a real product fork remains. The corrected plan then has to pass requirements, feasibility, and safety validation before implementation can begin.

## Additions to `build`

### 1. Structural ownership for writes

Shared state has one implementation owner. Work is delegated only when write targets are structurally disjoint.

Parallel writers work in isolated copies or worktrees from the same baseline. The parent checks patch scope, integrates accepted patches one at a time, and reruns local checks. Only the integrated result can establish completion.

### 2. Verifiable implementation units

Implementation is sequenced as:

```text
small change → direct check → next change
```

This keeps failures local and makes the resulting evidence easier to audit.

### 3. Repository-native verification

`build` uses the current repository's focused native test runner. It does not assume a language, directory, or command and does not install a new runner just for the task.

The skill also distinguishes evidence levels:

- compilation proves compilation;
- type checking proves type constraints;
- mocks prove the mocked contract;
- real-artifact checks prove the behavior they actually exercise.

No stronger claim is allowed than the executed evidence supports.

### 4. Critical-invariant handoff

When `attack` supplies a critical invariant, `build` must run the corresponding safe proof against the implemented artifact and report:

- the invariant;
- exact command or diagnostic;
- result;
- what the result proves;
- what remains unproven.

This is the main connection between the two skills: `attack` defines the safety claim, and `build` produces the implementation evidence.

### 5. Risk-based post-implementation review

After tests and any required invariant proof, the parent inspects the integrated diff. Small, isolated changes with direct evidence need no additional reviewer. For larger changes, the parent assigns up to three read-only reviewers to the relevant risks:

- correctness against the plan and interfaces;
- acceptance coverage and evidence quality;
- side effects, protected assets, shared-state collisions, and scope.

Findings must be verified against the working tree. Unsubstantiated model opinions are discarded. After a fix, review normally covers only the affected dimensions.

### 6. Safer side-effect boundaries

Deployment, shared-data migration, live traffic, service restarts, and destructive commands are not accepted as routine verification. They require explicit authorization from the user and the repository workflow.

## Combined workflow

```text
request
  ↓
attack
  ├─ optional bounded seam scout
  ├─ one concrete plan
  ├─ requirements / feasibility / safety review
  └─ optional critical invariant + proof path
  ↓
validated plan
  ↓
build
  ├─ small verifiable implementation units
  ├─ focused native tests
  ├─ real-artifact invariant proof when required
  └─ risk-based review of correctness, tests, and safety
  ↓
evidence-backed result
```

## What we intentionally did not add

- no mandatory wrapper workflow that must run before every task;
- no mandatory seam scout for already-known code paths;
- no mandatory blast-radius review for ordinary low-risk changes;
- no hardcoded model or provider selectors;
- no project-specific paths, commands, or domain rules;
- no automatic commit, deployment, migration, or live-service operation.

## Independent verification

`verify` provides a separate entry point for existing work, including changes made outside Prime Agent. It can reuse acceptance criteria from `attack` and inspect evidence from `build`. It checks target identity and reports gaps explicitly so a successful check on another revision cannot establish readiness.

The original two-step workflow remains complete on its own. Run `verify` when you need an independent verdict without a fix pass.
