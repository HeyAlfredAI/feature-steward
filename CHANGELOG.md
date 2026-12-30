# Changelog

## 0.1.2 — 2026-12-30

- Approvals and authorizations must come from the human in the coordinator's chat;
  approval relayed by another agent no longer opens a gate.
- Made native Orca `--deps` optional. The coordinator orders work from the approved
  plan and still checks prerequisite evidence before each dependent start.
- Coordinators now supply the Run ID, which Orca's worker preamble does not include.
- Assignments must be final before their Task is created, because Orca stores the text
  then. Dependent Tasks wait until their prerequisite SHAs are known.

## 0.1.1 — 2026-12-30

- Renamed the skill to Feature Steward, invoked with `/feature-steward`.
- Updated installation paths and the public repository URL.

## 0.1.0 — 2026-12-30

- Added the manually invoked Claude Code feature-steward skill.
- Added four phase playbooks and four standardized handoff templates.
- Documented native local Orca orchestration, evidence gates, installation, updates,
  and a worked example with parallel and dependent slices.
- Recorded available validation and the unverified Claude end-to-end checks.
