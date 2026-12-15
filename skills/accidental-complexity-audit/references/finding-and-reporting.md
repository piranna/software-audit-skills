# Finding and Reporting Reference

Use this reference after evidence collection to classify findings and prepare
the audit report. Do not equate size, duplication, or consistency alone with a
finding.

## Finding classes

Choose one primary area for each finding. Use additional labels when needed:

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
- relevant active authority, essential constraint, or guarantee;
- why the complexity appears accidental, including alternatives considered;
- baseline measurement and reproduction details, if applicable;
- proposed simplification and affected boundaries;
- explicit mapping of required guarantees to the mechanism that preserves
  them;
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

## Priority

Prioritize based on demonstrated user/system impact, guarantee exposure,
confidence, dependencies, change risk, and recurring cost. Severity and
current-path impact are separate dimensions. Do not prioritize by file size,
line count, number of copies, or number of tests alone.

## Full report structure

A full audit should contain:

1. Snapshot, scope, and exclusions
2. Executive summary
3. Active authority and essential constraints
4. Baseline measurements, procedures, and limitations
5. Complexity inventory by applicable area
6. Findings summary
7. Detailed findings with evidence and guarantee mapping
8. Behavior-preserving simplifications
9. Changes requiring explicit normative approval
10. Before/after comparison and validation plan
11. Open questions and bounded risks
12. Prioritized remediation recommendations
13. Evidence index and reproduction instructions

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
