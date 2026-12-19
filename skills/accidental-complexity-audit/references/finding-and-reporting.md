# Finding and Reporting Reference

Use this reference after evidence collection to classify findings and prepare
the audit report. Do not equate size, duplication, or consistency alone with a
finding.

## Finding classes

Choose one primary area for each finding. Use additional labels when needed:

- `UNREACHABLE_PRODUCTION_CODE`
- `TEST_ONLY_PRODUCTION_CODE`
- `OBSOLETE_CODE_OR_UNUSED_EXTENSION`
- `REDUNDANT_TEST_COLLECTION_OR_EXECUTION`
- `EQUIVALENT_TEST_ASSURANCE`
- `CROSS_LAYER_TEST_REDUNDANCY`
- `LEGACY_TESTING_ARCHITECTURE`
- `NORMATIVE_OR_DOCUMENTATION_REDUNDANCY`
- `ARCHITECTURAL_COMPLEXITY`
- `DUPLICATED_SEMANTIC_AUTHORITY`
- `STATE_OR_LIFECYCLE_COMPLEXITY`
- `OPERATIONAL_OR_ORCHESTRATION_FRICTION`
- `TEST_OR_VALIDATION_COST`
- `AGENT_CONTEXT_COST`
- `GOVERNANCE_OR_APPROVAL_FRICTION`
- `HISTORICAL_COMPATIBILITY_OR_OBSOLETE_CODE`
- `BRANCH_OR_WORKTREE_FRAGMENTATION`
- `RUNTIME_OR_COMPUTATIONAL_COST`
- `OPEN_QUESTION`

## Recommendation classification

Every recommendation must be classified as:

- `BEHAVIOR_PRESERVING_SIMPLIFICATION` — the active normative meaning,
  observable behavior, compatibility promises, security/safety properties,
  data guarantees, and required validation strength remain unchanged. Identify
  the authority that permits the implementation or documentation change.
- `EXPLICIT_NORMATIVE_APPROVAL_REQUIRED` — the change alters requirement
  meaning, authority, scope, strength, compatibility, security/safety
  guarantees, or validation. State the decision and appropriate authority.
- `OPEN_QUESTION` — available evidence or authority is insufficient to
  classify safely. State what evidence or decision is missing.

An apparent cost reduction does not change this classification.

## Finding format

Every finding should contain:

- stable ID and concise title;
- primary area and severity/priority rationale;
- current-path impact (`BLOCKING`, `CONDITIONAL`, `NON_BLOCKING`, or `UNKNOWN`)
  when the audit affects an active delivery path;
- confidence (`HIGH`, `MEDIUM`, or `LOW`);
- observed facts with concrete file, function, test, workflow, or measurement
  evidence;
- production and test consumers, reachability classification, supported
  entry points, and any uncertainty about dynamic or external callers;
- relevant active authority, essential constraint, or guarantee;
- why the complexity appears accidental, including alternatives considered;
- baseline measurement and reproduction details, if applicable;
- proposed simplification and affected boundaries;
- whether removal is possible, what code and tests would be removed together,
  and why consolidation or extraction is needed if removal is unsuitable;
- the mechanism preserving each required guarantee. For every recommendation,
  identify the surviving guarantee and its authoritative test owner, any lost
  boundary coverage, and expected complexity and execution time reduction.
  Name the surviving tests or record a gap. Mark estimates, unknowns, and
  measures that do not apply explicitly;
- recommendation classification and whether human approval is required;
- before/after values when after-state evidence exists, or `NOT MEASURED` plus
  the exact post-remediation comparison procedure and verification evidence;
- cost, risk, trade-offs, uncertainty, and dependencies;
- operational consequence and evidence location/index.

Separate measurements from estimates and proxies. Report when no safe
measurement was available. Do not report projected savings as observed facts.
When no after-state evidence exists because remediation has not been performed,
mark the after-state `NOT MEASURED` and give the exact comparable measurement
and verification procedure to use after authorized remediation.

## Elimination inventory

For each candidate, record a stable ID, production locations and consumers,
associated exclusive and shared tests, required guarantees, and the proposed
disposition. Include the evidence and verification procedure for removal.
Estimate validation savings from the affected collected cases and executions
using available timing evidence. Mark estimates and assumptions explicitly.
Group related candidates and count shared code, tests, and repeated executions
once. Separate observed baseline costs from projected savings.

## Priority

Prioritize based on demonstrated user/system impact, guarantee exposure,
confidence, dependencies, change risk, and recurring cost. Severity and
current-path impact are separate dimensions. Do not prioritize by file size,
line count, number of copies, or number of tests alone.

Follow the preferred investigation order in the skill. Summarize credible
removal candidates before proposals to consolidate or extract components.
Record reasons for changing the order, including critical defects, operational
risk, dependencies, and gaps in evidence. For test removal, identify the
surviving assertions and conditions that provide equivalent assurance.

For cross-layer and legacy tests, record which layer or test owns each
guarantee and which real boundaries still need verification. Classify each
legacy test as a candidate for elimination, consolidation, conversion to a
cheaper layer, or migration. Estimate maintenance effort and execution time
separately using the baseline and account for surviving tests.
For validation changes, record the risk controlled by each affected gate and
the assurance and isolation checks for caching, fixture reuse, consolidation,
or parallelization.

## Full report structure

A full audit should contain:

1. Snapshot, scope, and exclusions
2. Executive summary
3. Active authority and essential constraints
4. Baseline measurements, procedures, and limitations
5. Elimination candidates and production reachability evidence
6. Complexity inventory by applicable area and remaining code
7. Findings summary
8. Detailed findings with evidence and guarantee mapping
9. Behavior-preserving simplifications
10. Changes requiring explicit normative approval
11. Before/after comparison and validation plan
12. Open questions and bounded risks
13. Prioritized remediation recommendations
14. Evidence index and reproduction instructions

An abbreviated audit should retain the same distinctions and provide a
reproducible scope and evidence index.

## Consolidated reporting with specification reconciliation

When both audit skills are requested, produce one consolidated remediation
report with separate sections for reconciliation and complexity findings.
Maintain one evidence index and reuse shared artifacts when their identities
and scope match. Retain the source skill, recommendation classification,
authority, and guarantee impact on each finding. Consolidate common root
causes instead of duplicating them. If findings imply conflicting policy
choices, preserve them as an open question with the relevant authority; do not
resolve the conflict during the audits.
