---
name: accidental-complexity-audit
license: MIT
description: >
  Perform a read-only, evidence-driven audit for accidental complexity in
  software systems, including architecture, specifications, operations, tests,
  agent context, governance, historical compatibility, and runtime costs.
---

# Accidental Complexity Audit

## Purpose

Identify avoidable software structure, cost, or workflow friction while
preserving essential domain behavior and required guarantees. The audit is
read-only: inspect source, history, tests, configuration, operational workflows,
and reproducible measurements, but do not modify the audited system. Any
remediation is a separate task.

Read `references/audit-checklist.md` and
`references/finding-and-reporting.md` before beginning.

## Essential and accidental complexity

Classify complexity by why it exists, not by how much material it occupies.

- **Essential complexity** follows from the domain, external contracts,
  explicitly approved requirements, real operating conditions, or guarantees
  the system must keep.
- **Accidental complexity** is structure, state, policy, content, coordination,
  or cost introduced by design or history that can be reduced while preserving
  all required behavior and guarantees.

Specifications, implementation, documentation, and tests can be perfectly
consistent and still encode unnecessary duplication or machinery. Consistency
shows that layers agree; it does not prove that the shared design is necessary.
Trace each apparent excess to the guarantee or constraint it serves, and look
for a simpler way to preserve that guarantee.

Do not infer redundancy or unnecessary complexity from document size, lines of
code, number of tests, abstractions, modules, dependencies, states, branches,
or worktrees alone. Counts and size can locate review targets but cannot prove
that material or structure is unnecessary. Require semantic evidence and a
clear account of what remains guaranteed after the proposed simplification.

## Read-only and approval boundary

Do not edit files, delete tests, change branches or worktrees, alter settings,
run migrations, reorganize workflows, or retire requirements during the audit.
Use existing history and read-only inspection. Run measurements only when the
procedure is isolated and non-mutating; describe any side effects that cannot
be ruled out and do not run that probe.

Label each recommendation as one of:

- **Behavior-preserving simplification** — preserves all active normative
  meaning, observable behavior, compatibility promises, security and safety
  properties, data guarantees, and required validation strength. State which
  authority permits the implementation or documentation change.
- **Requires explicit normative approval** — changes requirement meaning,
  authority, scope, strength, compatibility, security/safety guarantees, or
  required validation. This includes deleting a normative requirement or
  weakening a guarantee, even if current implementation, docs, and tests agree.

When authority is unclear, record an open question. Never treat a lower cost as
permission to change policy.

## Audit workflow

1. Define the system boundary, intended operation, users, environments, and
   exclusions. Record repository/worktree identity, branch, dirty state,
   relevant configuration, and the authority for required behavior.
2. Record a reproducible baseline before recommending simplification. Follow
   `references/audit-checklist.md` for measurement conditions and methods.
   Separate direct measurements from proxies, estimates, and unknowns. Keep
   commands, inputs, environment/version details, raw output, repetition, and
   variance sufficient for another engineer to reproduce the result.
3. Inventory the applicable complexity areas in the checklist. Trace each
   candidate through its meaning, authority, users, consumers, and guarantees.
   Cross-layer semantic consistency is not evidence that duplication is
   required.
4. For each candidate, describe the simpler design or workflow, identify the
   guarantees and constraints it retains, and state what evidence supports
   that claim. If no safe simplification is established, report the uncertainty
   instead of calling the design accidental.
5. Specify a before/after comparison using the same baseline procedure and
   representative conditions. Use post-change measurements if authorized
   remediation has already produced them. Because this audit is read-only, if
   no after-state exists, mark it `NOT MEASURED` and give the exact
   post-remediation measurement and verification procedure. Do not claim
   unmeasured savings.
6. Report using `references/finding-and-reporting.md`. Prioritize by user and
   system impact, confidence, dependencies, and cost of change—not by counts or
   the visual size of a component.

## Required audit coverage

Assess all applicable areas rather than stopping at source-code structure:

- normative and documentation redundancy;
- architecture, unnecessary abstractions, indirection, frameworks, and
  dependencies;
- duplicated semantic authorities such as validators, schemas, policy,
  configuration, and derived state;
- state, lifecycle, migration, recovery, and orchestration complexity;
- operational friction, manual coordination, and unnecessary automation;
- test overlap, test isolation, suite runtime, and validation costs;
- agent context loaded by default, repeated instructions, and retrieval costs;
- governance rules, approval chains, and repeated decision points;
- historical compatibility behavior, obsolete code, and live obligations tied
  to old data or interfaces;
- fragmented development branches and worktrees, including duplicated,
  stale, or conflicting work;
- runtime latency, resource use, storage, network traffic, and computational
  cost where relevant.

For each applicable area, identify the essential constraints first. Consider
whether apparent complexity is caused by genuinely distinct behavior, safety or
reliability guarantees, compatibility needs, independent ownership, deployment
boundaries, or workload characteristics. Report evidence for the distinction.

## Measurements and comparison

Every quantitative claim must be reproducible and relevant to the stated
system boundary. Record measurement method, units, environment, tool/version,
configuration, input/workload, warm-up and repetition where applicable, and
observed spread. Use comparable conditions for baseline and proposed-state
measurements. Distinguish observed values from forecasts and estimates.

Choose measures that fit the candidate, such as execution time, peak memory,
CPU, storage, network requests, test duration, documents or context actually
loaded, manual steps, approval wait time, active overlapping worktrees, or
recovery steps. Do not invent a single complexity score when the dimensions
have different meanings. If direct measurement is unavailable, state the
limitation and use evidence-backed qualitative analysis without claiming a
quantified improvement.

Evaluate the whole affected workflow. A local reduction that increases cost,
weakens guarantees, shifts work to operators, or makes failures harder to
diagnose is not a demonstrated simplification.

## Optional combined audit

This skill is independently usable and does not require loading
`specification-reconciliation-audit`; that skill is also independently usable.
When both are requested, each follows its own audit method and does not rely on
the other to establish its required evidence or conclusions.

The audits may share collected evidence without repeating an investigation
when repository identity, revision, scope, and evidence meaning match. Maintain
one evidence index and produce one consolidated report with separate
reconciliation and complexity findings. Preserve each finding's source skill,
approval classification, evidence, and guarantee impact. Consolidate common
root causes; record conflicting recommendations as open questions for the
appropriate authority. Neither audit performs remediation or changes normative
authority.

## Completion criteria

The audit is complete when:

- scope, active authorities, and essential constraints are explicit;
- all applicable areas in the checklist were assessed or marked not
  applicable with a reason;
- baseline evidence is reproducible and its limits are stated;
- every complexity finding has concrete evidence and a specific candidate
  simplification, or is explicitly an open question;
- required behavior and guarantees are mapped to their retaining mechanism;
- behavior-preserving changes are distinguished from normative changes that
  need approval;
- before/after measures are compared when after-state evidence exists; otherwise
  the missing measurement is explicit and the exact comparison procedure is
  defined;
- savings are not claimed without observed or clearly qualified evidence;
- the report can be reviewed and reproduced without relying on conversation
  history.
