---
name: team-skills-qa-sign-off
description: "Use when explicitly requested to prepare and run local QA sign-off for a selected implementation, recording traceable test cases, results, and evidence."
disable-model-invocation: true
---

# Local QA sign-off

Gather requirements, run agreed checks, and record traceable results. An
authorised human remains responsible for sign-off.

## 1. Agree on scope and sources

1. Confirm the implementation, relevant work items or issues, and requirements
   with the engineer. Read the available acceptance criteria and supporting
   sources using the available tools and permissions. Identify affected
   behaviour and record source links or references and requirement headings.
   Ask about missing, conflicting, or unmeasurable criteria; do not invent them.
2. Inspect the implementation, existing test commands, and relevant test
   configuration and environments. Identify checks that can be run locally
   and those needing services, data, credentials, or manual participation.
   Do not assume a tool or service is available.
3. Agree on the test scope, environment, safe data, manual checks, and where
   cases, results, and evidence will be retained. Confirm the target work item
   and what may be posted or attached before updating it. Do not target
   production, mutate shared data, install dependencies, or start infrastructure
   without explicit approval.

## 2. Prepare test cases

Cover applicable requirements and risks with proportionate success, failure,
boundary, and regression cases. Consider relevant non-functional areas,
including security and privacy, accessibility, reliability, performance, and
usability. Record gaps and reasons for uncovered or inapplicable areas. For
measurable criteria, record the threshold, units, workload, and environment;
if these are missing or cannot be measured, record a blocked case.

For each case, record a stable ID, source and requirement or risk,
preconditions and test data, steps or exact command, expected observable
result, and planned evidence. Map requirements to case IDs or an explicit
uncovered reason. Show cases and gaps to the engineer and obtain approval for
the scope and environment before running checks.

## 3. Run checks and capture evidence

1. Run approved checks using suitable existing tools and tests, such as
   Playwright for browser checks or Bruno for API checks when available.
   Ask before creating tests, run-specific probes, or changing project files.
   Do not change application code as part of this workflow.
2. Capture actual output, assertion results, logs, or reports as appropriate,
   linked to case IDs. Record the command, exit status, target, and time for
   automated checks. For browser cases, capture real screenshots of relevant
   states when feasible; a screenshot supplements rather than replaces an
   assertion and is not required for non-visual checks.
3. Use synthetic data and inspect evidence for secrets, personal data, and
   sensitive content before retaining or sharing it. Use an approved location
   with suitable access controls. If safe evidence cannot be retained, mark the
   case blocked and explain. Never claim evidence was captured when it was not.
4. Classify each case as **PASS**, **FAIL**, **BLOCKED**, or **NOT RUN**.
   PASS requires observed expected behaviour and retained supporting evidence;
   FAIL means an observed outcome violates the expected result. Distinguish
   environment or setup blockers from product failures. Record actual results
   and blocker details. Manual checks require the engineer's observed outcome
   and safe evidence, not merely instructions to perform them.
5. Continue independent safe checks after a failure. Report unrun cases and
   missing evidence; do not turn missing tools, thresholds, or evidence into
   passes.

## 4. Record and share results

Record the cases and results in the agreed location, using a unique run ID
without overwriting previous runs. Include:

- Change and source references, run time, environment, code revision and
  working-tree state, scope, and relevant configuration or tool versions.
  If code changes during the run, rerun affected cases or mark them not verified.
- Every case ID, status, actual result, evidence reference, and issue or
  blocker; counts by status; uncovered requirements, missing evidence,
  non-functional gaps, and approved exceptions.
- **READY FOR HUMAN REVIEW** only if all applicable cases pass, requirements
  are covered, evidence is retained, and no unresolved gaps remain; otherwise
  **NOT READY**, with reasons. This recommendation is not approval.
- Human sign-off initially **PENDING**. Record an attributed decision and time
  only when the authorised person explicitly provides it.

When approved, add the summary to the selected work item or issue using the
available integration, and attach screenshots or other evidence where supported
and permitted. Otherwise link to retained evidence accessible to the intended
reviewers. Verify that updates succeeded and links or attachments are
accessible; do not use local file paths as if they were accessible remotely.
If access, upload, or retention is unavailable, report the limitation and
provide a copyable summary and the actual evidence location for the engineer
to share. Do not commit evidence without instruction.

Show the engineer the summary, counts, recommendation, gaps, and where cases
and evidence were saved or shared. This is a local, agent-guided process, not
a pipeline gate or human approval.
