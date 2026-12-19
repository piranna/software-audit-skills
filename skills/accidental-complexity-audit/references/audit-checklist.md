# Accidental Complexity Audit Checklist

Use this as a coverage guard. Mark an item `N/A` with a brief reason. A count,
file size, or consistent repetition can identify a candidate but cannot by
itself establish accidental complexity.

## Preferred investigation order

Start with elimination candidates, then examine what remains necessary. Record
any departure from this order due to operational risk, dependencies, or
available evidence. Investigate a demonstrated critical defect promptly.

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

## Production reachability and removal evidence

- [ ] Identify supported production entry points, deployment variants, public
      interfaces, and external consumers within the audit scope.
- [ ] Trace direct and indirect references using imports, call graphs, CLI
      registries, configuration, and generated registrations where applicable.
- [ ] Inspect dependency injection, callback registration, dynamic imports,
      reflection, plugins, decorators, and framework lifecycle hooks.
- [ ] Trace test callers separately, including fixtures, mocks, and test-only
      helpers. Check for production integration that may be missing.
- [ ] Classify each candidate as production reachable, test only, unreachable,
      or unknown. Record the paths and evidence supporting the result.
- [ ] Check supported compatibility contracts, scheduled jobs, and external
      consumers before recommending removal. Record gaps in dynamic or external
      reachability evidence.
- [ ] Identify callers, dependencies, and tests that would be removed together.
      Map active guarantees to surviving code and validation.
- [ ] List production code consumed only by tests. Establish whether the
      implementation is still required and identify its exclusive and shared
      tests before recommending removal.
- [ ] Specify how authorized remediation would verify removal and preserve
      required behavior. Missing references or sampled traffic alone do not
      prove nonuse.
- [ ] Defer consolidation and extraction until credible removal candidates
      have been assessed.

## Evidence reuse and audit cost

- [ ] Reuse existing evidence when revision, scope, configuration, and meaning
      match. Record its source and avoid repeating the same investigation.
- [ ] Prefer deterministic inspection of references, registrations, and test
      discovery. Load only context relevant to the question.
- [ ] Avoid full-suite runs solely to investigate static elimination candidates.
      Use focused evidence where needed and record validation required after
      authorized remediation.

## 1. Scope and snapshot

- [ ] Record system/repository identity, revision, branch, and dirty state.
- [ ] Define the user operation, system boundary, environments, and exclusions.
- [ ] Record relevant configuration, toolchain, versions, and deployment mode.
- [ ] Identify active normative authority, accepted decisions, and required
      guarantees.
- [ ] Identify representative users, workloads, and operating conditions.
- [ ] Record existing audits or trusted baselines that can be reused.
- [ ] Confirm the audit is read-only and measurement probes are non-mutating.

## 2. Reproducible baseline

Record before recommending simplification:

- [ ] Measurement question, unit, boundary, and collection method.
- [ ] Command, script, query, or manual procedure and its exact inputs.
- [ ] Revision, environment, tool/version, configuration, workload, and data
      profile.
- [ ] Warm-up, run count, sampling interval, and aggregation method where
      applicable.
- [ ] Raw output or evidence location, observed spread, and known noise.
- [ ] Direct observations separated from proxies, estimates, and unknowns.
- [ ] Safety and side-effect review for any executable probe.

Possible relevant measures include runtime, latency, CPU, peak memory, storage,
network traffic, test duration, time spent in manual steps, approval wait time,
number of context documents actually loaded, retrieval steps, overlapping
worktrees, and recovery effort. Choose measures tied to the candidate. Do not
collapse unrelated dimensions into one complexity score.

## 3. Essential constraints and guarantees

- [ ] Identify domain rules, external contracts, active requirements, and
      compatibility promises.
- [ ] Identify safety, security, reliability, availability, privacy, and data
      integrity guarantees.
- [ ] Identify workload, scale, latency, resource, and deployment constraints.
- [ ] Identify ownership, isolation, auditability, and governance constraints.
- [ ] For each apparent excess, name the guarantee or constraint it serves.
- [ ] Check whether a simpler design preserves that guarantee through another
      mechanism.
- [ ] Separate observed fact, inference, recommendation, and open question.

## 4. Normative and documentation redundancy

- [ ] Find repeated requirements, rules, examples, runbooks, and agent
      instructions across active material.
- [ ] Determine whether repeated text has one authority or creates multiple
      semantic authorities.
- [ ] Check whether the copies drift, conflict, differ in scope, or impose
      separate maintenance/retrieval costs.
- [ ] Verify apparent duplication is semantically equivalent, not a deliberate
      explanation for a distinct audience or operating context.
- [ ] Distinguish consolidation that preserves meaning from deleting or
      weakening an approved requirement that needs normative approval.
- [ ] Measure documents/context actually read when context cost is claimed;
      do not use repository size as a proxy without explaining its limits.

## 5. Architecture and semantic authority

- [ ] Trace layers, modules, services, plugins, wrappers, interfaces,
      frameworks, and dependencies through a representative operation.
- [ ] Identify indirection, extension points, or generic frameworks without a
      supported use case or required isolation boundary.
- [ ] Locate duplicated validation, parsing, schemas, configuration,
      authorization, business rules, derived state, and error mapping.
- [ ] Check whether one canonical authority could remove drift while retaining
      required boundaries and ownership.
- [ ] Determine whether abstractions reduce total change/review cost or move
      complexity into configuration, indirection, or debugging.
- [ ] Do not recommend unification solely because code is repeated; preserve
      genuinely different semantics.

## 6. State, lifecycle, and orchestration

- [ ] Inventory important states, transitions, persisted fields, migrations,
      retries, recovery, and cleanup paths.
- [ ] Identify states/transitions that represent distinct guarantees or
      externally visible lifecycle stages.
- [ ] Find redundant flags, derived state persisted as authority, duplicated
      sources of truth, and transitions without consumers.
- [ ] Trace failure, interruption, re-entry, rollback, and recovery costs.
- [ ] Identify orchestration steps and handoffs; establish which are required
      by risk, ownership, or external systems.
- [ ] Examine whether a simpler lifecycle preserves provenance, idempotency,
      recoverability, and failure visibility.

## 7. Operations and governance

- [ ] Map operator actions, commands, handoffs, repeated setup, and manual
      verification for a common task.
- [ ] Identify unnecessary sequencing, polling, retries, wrappers, or
      coordination while preserving safety and observability.
- [ ] Map required approvals, approvers, policy sources, queues, and decision
      points.
- [ ] Find repeated approval of the same decision or approvals with no distinct
      risk, ownership, or policy purpose.
- [ ] Measure elapsed time and active effort separately when practical.
- [ ] Do not describe required risk review or authority as accidental solely
      because it adds time.

## 8. Tests and validation costs

- [ ] Record test/validation commands, scope, environment, duration, failures,
      and relevant resource use.
- [ ] Distinguish code coverage from behavioral assurance. Check active
      coverage requirements and map guarantees to surviving validation before
      removing unnecessary implementations and their exclusive tests.
- [ ] Distinguish unique functions, parameterized cases, collected cases, and
      imported tests. Trace discovery, fixtures, and CI commands for repeated
      runs and record why each execution exists.
- [ ] Inspect repeated setup and expensive fixture creation. Assess whether
      fixture reuse preserves isolation and independent assurance.
- [ ] Check assertions for required invariants, negative cases, failure paths,
      compatibility, and integration boundaries.
- [ ] Identify expensive validation gates and the risk each gate controls.
      Preserve required gates and their assurance in the proposed plan.
- [ ] Measure maintenance effort and execution cost separately. Record the
      evidence and limits of estimates.
- [ ] Consider removal, consolidation, caching, fixture reuse, and
      parallelization. Specify isolation and assurance checks and comparable
      before/after measurements for the proposed changes.

### Cross-layer test redundancy

- [ ] Compare guarantees across mocks, fixtures, fakes, and real components.
      Inspect assertions, inputs, environments, and failure modes. Identify
      the independent purpose of repeated assertions and distinguish redundant
      tests from intentional defense in depth.
- [ ] Identify integration scenarios repeating decision logic exhaustively
      checked by deterministic unit tests. Verify the unit cases and identify
      distinct real-boundary guarantees before recommending removal.
- [ ] Prefer comprehensive inexpensive unit coverage and a minimal sufficient
      set of real-boundary tests. Consider backend-parameterized contract tests
      for substitutability and reduced duplication.
- [ ] Check whether running the full matrix against real and simulated
      components adds distinct assurance. Preserve independent regression and
      integration guarantees even when assertions match.

### Legacy testing architecture

- [ ] Establish the project's testing structure from configuration, discovery,
      documentation, and practice. Check for coexisting historical and
      replacement approaches, including executable tests outside that structure
      regardless of markers. Separate helpers, fixtures, and configuration.
- [ ] For each legacy test, assess elimination, consolidation, conversion to a
      cheaper layer, or migration. Remove superseded tests in the proposed plan
      before migrating survivors.
- [ ] For each recommendation, identify the surviving guarantee and its test
      owner, any lost boundary coverage, and expected complexity and execution
      time reductions. Define a comparable before/after verification procedure.

## 9. Agent context and retrieval

- [ ] Identify instructions and documents agents load by default for the task.
- [ ] Measure token/byte estimates or document count with method and tool; mark
      estimates as estimates.
- [ ] Find repeated rules, unrelated mandatory context, stale context, and
      historical material loaded without a task-specific need.
- [ ] Check if selective retrieval preserves discoverability and required
      behavior.
- [ ] Determine whether more concise context increases misses, tool calls, or
      errors; measure these costs when making a savings claim.

## 10. Historical compatibility and obsolete code

- [ ] Identify active compatibility requirements for historical data,
      protocols, APIs, configuration, and persisted formats.
- [ ] Separate active compatibility obligations from obsolete implementation
      paths and retired requirements.
- [ ] Find migration shims, fallback code, branches, and old formats; trace
      real consumers and supported lifetimes before classifying as obsolete.
- [ ] Check usage evidence, fixture provenance, migration evidence, or
      documented support windows where available.
- [ ] Do not recommend removal of an active compatibility guarantee without
      explicit normative approval.
- [ ] Record uncertainty when usage or authority cannot be established.

## 11. Branches and worktrees

- [ ] Record branch and worktree inventory read-only, with identity and dirty
      state where available.
- [ ] Identify overlapping, stale, duplicate, or conflicting efforts and the
      coordination/rebase/integration costs they create.
- [ ] Distinguish a fragmented development process from intentional parallel
      work, isolation, release, or recovery practices.
- [ ] Do not clean up, switch, merge, or delete refs/worktrees during the audit.
- [ ] Avoid counting branches/worktrees as a defect without evidence of
      duplicate work, blocked integration, or additional maintenance cost.

## 12. Runtime and computational costs

- [ ] Identify relevant hot paths, repeated work, allocations, I/O, network
      requests, storage, and scaling behavior.
- [ ] Measure representative workloads with a reproducible procedure when safe.
- [ ] Record performance distribution and resource constraints, not only one
      average run.
- [ ] Compare end-to-end effects, including cache invalidation, coordination,
      observability, and recovery costs.
- [ ] Separate measured costs from complexity proxies and theoretical concerns.

## 13. Recommendation quality and before/after plan

- [ ] State the observed problem and its concrete evidence.
- [ ] State why the complexity is accidental rather than essential.
- [ ] Describe a specific simplification and the affected boundaries.
- [ ] Map every required behavior and guarantee to the mechanism that keeps it.
- [ ] Classify the proposal as behavior-preserving or requiring explicit
      normative approval.
- [ ] State known trade-offs, uncertainty, risks, and dependencies.
- [ ] Define the same reproducible measurements and correctness checks to use
      before and after authorized remediation.
- [ ] Compare after-state evidence with baseline when it exists; otherwise mark
      the after-state `NOT MEASURED` and specify the exact post-remediation
      procedure.
- [ ] Do not claim savings that have not been measured or clearly qualified.

## 14. Final quality check

- [ ] Every applicable area was assessed or given a reason for `N/A`.
- [ ] No finding relies on size, count, or alignment alone.
- [ ] Essential constraints and preserved guarantees are explicit.
- [ ] Evidence is sufficient for another engineer to reproduce the conclusion.
- [ ] Conflicts about policy or authority remain open questions.
- [ ] No remediation or prohibited mutation was performed during the audit.
