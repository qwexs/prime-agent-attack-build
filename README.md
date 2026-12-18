# Attack, Build & Verify for Prime Agent

Three complementary engineering skills for **Prime Agent CLI**:

- **`attack`** audits an implementation plan before code is written.
- **`build`** implements a validated plan, proves the result, and reviews the diff.
- **`verify`** checks existing work independently and reports what the evidence supports.

They are repository-neutral. Each skill reads the current project's own instructions, source-of-truth documents, code, and native test commands instead of assuming a language, framework, or directory layout.

## Requirements

- [Prime Agent CLI](https://github.com/PrimeIntellect-ai/prime-agent)
- For `attack` and `build`, RLM subagents through `rlm(...)` and `agent_message` for child-to-parent reports

The target runtime is Prime Agent. The skills are not Cursor plugins or standalone command-line programs.

## Install

Clone the repository:

```bash
git clone https://github.com/qwexs/prime-agent-attack-build.git
cd prime-agent-attack-build
```

### Persistent global installation

Prime Agent discovers compatible global skills in `~/.agents/skills`:

```bash
mkdir -p "$HOME/.agents/skills"
for skill in attack build verify; do
  dst="$HOME/.agents/skills/$skill"
  if [ -e "$dst" ] || [ -L "$dst" ]; then
    printf 'Destination already exists: %s\n' "$dst" >&2
    exit 1
  fi
done
ln -s "$PWD/skills/attack" "$HOME/.agents/skills/attack"
ln -s "$PWD/skills/build" "$HOME/.agents/skills/build"
ln -s "$PWD/skills/verify" "$HOME/.agents/skills/verify"
```

The preflight checks all three destinations before creating any link, including dangling symlinks. Move or remove an existing installation only after reviewing it.

Run `/reload` in an existing interactive session. New sessions discover the skills automatically.

### Upgrade from two skills

If you already linked both original skills, add only the new link from the repository root and run `/reload`.

```bash
dst="$HOME/.agents/skills/verify"
if [ ! -e "$dst" ] && [ ! -L "$dst" ]; then
  ln -s "$PWD/skills/verify" "$dst"
else
  printf 'Destination already exists: %s\n' "$dst" >&2
fi
```

### One-session loading

You can also pass the skill directories explicitly:

```bash
prime-agent --skill "$PWD/skills/attack" --skill "$PWD/skills/build" --skill "$PWD/skills/verify"
```

## Workflow

### 1. Attack the plan

Invoke explicitly:

```text
/skill:attack
```

Or ask Prime Agent to attack or stress-test a proposed implementation plan.

`attack`:

1. maps the existing code seam with a small read budget;
2. optionally delegates a bounded read-only seam scout when the path is unclear;
3. writes one concrete plan;
4. runs independent requirements, feasibility, and safety reviews;
5. optionally identifies one critical invariant when there is credible safety risk;
6. validates the corrected plan without modifying code.

### 2. Build the validated plan

Invoke:

```text
/skill:build
```

`build`:

1. implements small, verifiable changes sequentially by default;
2. delegates independent units only in isolated workspaces with disjoint write sets;
3. keeps shared interfaces and integration with the parent, who checks each accepted patch;
4. runs focused native tests and any critical invariant proof from `attack` on the integrated result;
5. reviews the diff in the parent and adds up to three independent reviewers based on risk;
6. verifies findings and limits follow-up review to affected areas.

### 3. Verify existing work independently (optional)

```text
/skill:verify Check the current diff against the requirement that revoked users lose access after reload.
```

Run this directly on existing work or after a handoff. No prior plan, build session, or project-specific configuration is required. For the example above, a passing type check alone leaves the reload behavior unverified.

The report identifies the target, maps each criterion to observed evidence, and explains missing checks. Verdicts are `PASS`, `PARTIAL`, `BLOCKED`, or `FAIL`. Verification stops before fixes. Normal `build` runs retain their own required checks.

## Design boundaries

- `attack` is read-only and never implements the plan.
- Seam scouting and blast-radius analysis are optional internal branches, not mandatory extra workflows.
- `build` does not claim checks that were not run.
- Live services, deployment, migrations, and destructive operations require explicit authorization.
- Repository-specific instructions override generic workflow defaults.
- Commit behavior is owned by the repository's outer workflow.

## Design notes

See [`ENHANCEMENTS.md`](ENHANCEMENTS.md) for the design extensions layered around the core attack/build workflow and the reasons for them.

## Repository layout

```text
skills/
  attack/
    SKILL.md
  build/
    SKILL.md
  verify/
    SKILL.md
```

## License

MIT. See [`LICENSE`](LICENSE).
