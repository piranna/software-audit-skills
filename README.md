# Software Audit Skills

A collection of related, independently installable Agent Skills for read-only,
evidence-driven software audits. Each skill has its own `SKILL.md` and
references, and can be installed alone or alongside the other skill. They share
no runtime framework or added dependencies.

## Skills

### `specification-reconciliation-audit`

Reconciles normative authority with implementation, tests, operational
documentation, persisted state, and historical compatibility. It checks for
explicit active authority, classified and traceable historical retirement
records, selective historical retrieval, and continued enforcement of active
compatibility obligations. A project may use one archive for multiple
retirement classes or several archives where that improves retrieval or
ownership. The audit is read-only and does not change normative authority.

### `accidental-complexity-audit`

Identifies avoidable complexity across specifications, architecture, state,
operations, tests, agent context, governance, historical compatibility,
development branches/worktrees, and runtime costs. It distinguishes essential
from accidental complexity even when all layers agree, requires reproducible
baselines and evidence-backed simplification recommendations. It prioritizes
unused and test-only production code and redundant tests before consolidation
or reuse. It separates behavior-preserving changes from changes requiring
explicit normative approval.

## Installation

The canonical repository is `piranna/software-audit-skills`. Each skill is a
self-contained directory under `skills/` and can be installed on its own or
together with the other one. Pick any of the three methods below.

### Option 1: `npx skills`

Uses the [`skills`](https://www.npmjs.com/package/skills) CLI (requires
Node.js). It detects your installed agents and asks where to install.

```bash
# List the skills in the repository
npx skills add piranna/software-audit-skills --list

# Install everything, or a single skill
npx skills add piranna/software-audit-skills
npx skills add piranna/software-audit-skills --skill accidental-complexity-audit

# Non-interactive: global (user) install for a specific agent
npx skills add piranna/software-audit-skills --all -g -a claude-code -y
```

Run `npx skills --help` for the current list of flags and supported agents.

### Option 2: GitHub CLI (`gh skill`)

Requires GitHub CLI v2.90.0 or later. The default scope is `project` (the
current git repository); use `--scope user` for all your projects. Change or
omit `--agent` for another supported target.

```bash
REPOSITORY=piranna/software-audit-skills

# Install either skill individually
gh skill install "$REPOSITORY" specification-reconciliation-audit \
  --agent claude-code --scope user
gh skill install "$REPOSITORY" accidental-complexity-audit \
  --agent claude-code --scope user

# Install both together
gh skill install "$REPOSITORY" --all --agent claude-code --scope user

# Later, update installed skills
gh skill update
```

Installer flags and supported agents are documented by
[`gh skill install`](https://cli.github.com/manual/gh_skill_install).

### Option 3: Manual installation

A skill is just a directory containing `SKILL.md` and its `references/`. Place
it in the skills directory your agent reads:

| Agent | User scope | Project scope |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex, Gemini CLI, Cursor, Copilot and other `.agents` users | `~/.agents/skills/` | `.agents/skills/` |

Other agents use their own directory; check the agent's documentation.

```bash
git clone https://github.com/piranna/software-audit-skills.git
cd software-audit-skills

# Copy both skills (add --skill NAME to install only one)
scripts/install ~/.claude/skills

# Or symlink them so `git pull` updates the installed skills
scripts/install --link ~/.claude/skills

# Replace an existing installation
scripts/install --force ~/.claude/skills
```

Without the script, copy the directories by hand, for example
`cp -R skills/accidental-complexity-audit ~/.claude/skills/`. Keep each
directory name equal to its skill name and do not remove `references/`: the
`SKILL.md` files read from it.

### Verify

Start a new agent session (skills are loaded at start-up) and ask it to use
`specification-reconciliation-audit` or `accidental-complexity-audit`; the
agent should find the skill by name.

### Claude Code and Codex

| | Claude Code | Codex |
| --- | --- | --- |
| User skills directory | `~/.claude/skills/` | `~/.agents/skills/` |
| Project skills directory | `.claude/skills/` | `.agents/skills/` |
| `npx skills` agent flag | `-a claude-code` | `-a codex` |
| `gh skill` agent flag | `--agent claude-code` | `--agent codex` |
| Invoke explicitly | `/specification-reconciliation-audit` | `$specification-reconciliation-audit` |

Both agents also pick a skill automatically when your request matches its
description. Restart the session after installing so the skills are loaded.
Project scope installs are shared with your team when you commit the directory.

Install for both agents at once:

```bash
# npx skills
npx skills add piranna/software-audit-skills --all -g -a claude-code -a codex -y

# gh skill
for agent in claude-code codex; do
  gh skill install piranna/software-audit-skills --all --agent "$agent" --scope user
done

# manual
scripts/install ~/.claude/skills
scripts/install ~/.agents/skills
```

Notes:

- Older Codex versions read `~/.codex/skills/`; if `~/.agents/skills/` is not
  picked up, install there instead.
- The audits are read-only: they need only file reading, search, and (for
  measurements) the ability to run the audited project's own commands. They
  never need write access to the audited repository.

## Usage

Request either skill by name and describe the scope. For example:

> Use `specification-reconciliation-audit` for a full, read-only audit of the
> active requirements and their implementation.

> Use `accidental-complexity-audit` to assess the design and operating costs of
> this service, with a reproducible baseline and behavior-preserving proposals.

Either skill can be used without loading the other. When both are requested,
each follows its own audit method; reuse matching collected evidence and
produce one consolidated report with separate finding sections. Neither audit
performs remediation or changes normative authority.

## Repository structure

- `skills/specification-reconciliation-audit/` — reconciliation skill and its
  audit checklist and finding/reporting references.
- `skills/accidental-complexity-audit/` — complexity skill and its own checklist
  and finding/reporting references.
- `scripts/install` — manual installer (copy or symlink) for any skills
  directory.
- `scripts/validate` — structural, frontmatter, reference, and Agent Skills
  validation for both skills; also run by CI.

## Development

Preserve the read-only boundary, independent installability, and MIT license.
Keep skill names aligned with their directory names. Changes to requirements
must preserve the distinction between active authority, evidence, inference,
recommendations, and open policy questions.

Run the validation script (needs `python3` and GitHub CLI `gh` with the
`skill` command) before committing or publishing. CI runs the same script:

```bash
./scripts/validate
```
