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

The canonical repository is `piranna/software-audit-skills`.

Install for Codex at user scope with GitHub CLI `gh skill` (v2.90.0 or later).
Change or omit the agent/scope flags for another supported target.

```bash
REPOSITORY=piranna/software-audit-skills

# Install either skill individually
gh skill install "$REPOSITORY" specification-reconciliation-audit \
  --agent codex --scope user
gh skill install "$REPOSITORY" accidental-complexity-audit \
  --agent codex --scope user

# Install both together
gh skill install "$REPOSITORY" --all --agent codex --scope user
```

Installer flags and supported agent targets are documented by
[`gh skill install`](https://cli.github.com/manual/gh_skill_install).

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
- `scripts/validate` — structural, frontmatter, reference, and Agent Skills
  validation for both skills.

## Development

Preserve the read-only boundary, independent installability, and MIT license.
Keep skill names aligned with their directory names. Changes to requirements
must preserve the distinction between active authority, evidence, inference,
recommendations, and open policy questions.

Run the validation script before committing or publishing:

```bash
./scripts/validate
```
