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

## Investigation order

Look for code and validation work that can be removed before investing in
consolidation or new abstractions. Prefer this order of investigation.

1. Completely unused or unreachable production code.
2. Production code used exclusively by tests.
3. Obsolete implementations, legacy paths, compatibility shims, and unused
   extension points.
4. Redundant test collection and repeated execution.
5. Tests providing equivalent assurances.
6. Duplicate or equivalent implementations.
7. Incomplete, overlapping, or conflicting implementations of the same
   responsibility.
8. Unnecessary abstractions, indirection, and architectural complexity.
9. Opportunities for extracting reusable components.

Identify credible elimination candidates and their dependencies first. Then
investigate the code and tests that remain necessary. Avoid consolidating
implementations that can safely be removed altogether. Consider operational
risk, dependencies, and available evidence when ordering work. Investigate a
demonstrated critical defect promptly regardless of this preferred order.

During steps 3–5, inspect the testing architecture and compare guarantees
across layers. Eliminate superseded tests before migrating survivors. After
assessing removal, compare remaining implementations and consider reuse only
where it reduces the total work needed to understand and maintain the system.

For remaining implementations, compare the responsibility, supported callers,
active authority, and behavior. Identify obsolete or superseded paths, exact
duplicates, incomplete implementations, and overlaps or conflicts. Check
whether the whole path can be removed before proposing consolidation. Preserve
distinct behavior and active compatibility obligations.

## Production reachability

Define the supported production environments and entry points before judging
whether code is used. Identify consumers outside the repository and supported
public interfaces as well as internal callers. Trace direct and indirect
references through import and call graphs, including CLI entry points and
command registries, dependency injection, callback registration, dynamic
imports, reflection, plugins, decorators, and framework lifecycle hooks.
Inspect configuration, generated registrations, scheduled jobs, and supported
deployment variants where applicable.

Trace production paths separately from test fixtures, test helpers, mocks, and
test entry points. A test calling a production function demonstrates test use.
It does not establish a production consumer. Follow registrations and dispatch
to their callers and check whether apparently test-only code serves a public
contract or an external consumer.

Classify each candidate as production reachable, test only, unreachable, or
unknown within the stated scope. Record the entry points, paths, references,
configuration, and evidence supporting the classification. Static searches can
miss dynamic or external consumers. Existing runtime evidence can demonstrate
use, but absence in sampled traffic cannot establish nonuse. Where supported
consumers or dynamic registration cannot be ruled out, retain the uncertainty
and identify the evidence needed before removal.

Start from supported entry points and follow calls and registrations to each
candidate. Trace references back from the candidate as a cross-check. Inspect
package exports and configuration for consumers that do not appear in the
internal call graph. Where available, use existing coverage or usage records to
confirm observed paths and record which environments they represent.

For a removal recommendation, trace the candidate's dependencies and callers,
active requirements, compatibility promises, and tests. Explain what can be
removed together and what must remain. Check whether a test-only production
path represents missing production integration or a required contract. State
the validation needed to establish safe removal. The audit only recommends
changes. Authorized remediation performs any deletion.

Explicitly list production code whose only consumers are tests. Determine why
the implementation exists and whether any active requirement still needs it.
Identify its exclusive tests and shared tests. Recommend removing exclusive
tests with an unnecessary implementation only when their required guarantees
remain covered or no longer apply under active authority.

## Test evidence and assurance

Distinguish unique test functions, parameterized cases, collected cases, and
imported tests. Trace discovery and execution to determine whether the same
case runs more than once and why each run exists. Inspect repeated setup and
the cost of creating fixtures. Compare duplicate bodies and equivalent
assertions against inputs, environments, setup, failure modes, and guarantees.
Identify each assertion's independent purpose. Identical text can provide
distinct assurance in different contexts.

Check coverage of required invariants, negative cases, failure paths,
compatibility, and integration boundaries. Distinguish redundant tests from
intentional defense in depth and independent regression protection. For
expensive validation gates, establish the risk each gate controls.

Code coverage shows execution of code. Behavioral assurance depends on the
assertions and conditions that demonstrate required behavior. Removing an
unnecessary implementation and its exclusive tests can reduce coverage counts
without losing active guarantees. Check explicit coverage requirements and map
each active guarantee to surviving validation before recommending removal.

### Cross-layer test redundancy

Compare tests by the guarantees they provide across mocks, fixtures, fakes,
and real components. Look for integration tests that repeat decision logic
already exhaustively verified by deterministic unit tests. Verify the unit
tests' actual assertions and cases before treating the repeated scenarios as
redundant. Real boundaries can independently verify serialization, protocols,
configuration, transactions, or other integration behavior.

Prefer comprehensive inexpensive unit coverage and a minimal sufficient set
of real-boundary integration tests. Consider shared contract tests parameterized
by backend when they reduce duplication and verify substitutability. Running
the same exhaustive matrix against simulated and real components does not by
itself establish proportionally greater assurance. Measure maintenance effort
and execution cost separately, including the cost of the surviving tests.
Consider caching, fixture reuse, consolidation, and parallelization where they
preserve isolation and required assurance. Specify how to compare costs and
verify guarantees before and after the proposed change.

### Legacy testing architecture

Identify the project's established testing structure from its configuration,
discovery commands, documentation, and current practice. Look for historical
and replacement approaches in use together, including executable tests outside
that structure regardless of their declared markers. Distinguish executable
tests from shared helpers, fixtures, and configuration before classifying them.

For each legacy test, determine whether to eliminate it, consolidate its
guarantee, convert it to a cheaper testing layer, or migrate it. Assess removal
of superseded tests first. Migrate only surviving tests whose guarantees still
need an owner in the project's testing structure. Use the project's own
conventions to identify that structure.

## Audit efficiency

Reuse evidence when its revision, scope, configuration, and meaning match.
Prefer deterministic inspection of entry points, references, registrations,
and test discovery. Record findings once and reuse them across related candidates.
Load only context needed for the question. Avoid expensive full-suite runs
solely to investigate static elimination candidates. Use focused evidence when
needed and reserve required validation for authorized remediation or the
appropriate completion boundary.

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
3. Investigate elimination candidates in the preferred order and establish
   production reachability. Record evidence and uncertainty for each candidate.
   Then inventory the remaining applicable complexity areas in the checklist.
   Trace each candidate through its meaning, authority, consumers, and
   guarantees. Agreement across layers does not establish necessity.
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
loaded, manual steps, approval wait time, active overlapping worktrees, recovery
steps, or net production and test code retained after removal. Pair code counts
with reachability and guarantee evidence. Do not invent a single complexity
score when the dimensions have different meanings. If direct measurement is
unavailable, state the limitation and use evidence-backed qualitative analysis
without claiming a quantified improvement.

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
