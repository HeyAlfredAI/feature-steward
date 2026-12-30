# Independent review

Entry: committed implementation, its base/result SHAs, worker report, relevant specs,
acceptance criteria, and verification artifacts. Freeze the reviewed revision.

Dispatch a fresh Orca reviewer who did not implement the reviewed work. Use a separate
child worktree based on the exact result SHA; no concurrent edits to the author's
workspace. Give the reviewer the Run ID, review-report template, and this assignment:

- Inspect the actual diff and connected code against specifications and acceptance
  criteria. Assess correctness, repository conventions, shared contracts, security,
  compatibility, migration behavior, and regression risks as applicable.
- Check both requirements compliance and implementation correctness. Map each
  criterion to evidence; missing evidence is not a pass. Identify missing tests.
- Run appropriate checks where possible and record their actual results. Do not
  substitute the worker's self-assessment for inspection or independent verification.
- Do not change implementation files. Report actionable findings with file/line or
  commit evidence, impact, severity, and concrete remediation/verification guidance.
- Recommend `approve` or `reject` for this exact SHA. Report `reject` when required
  verification is unavailable; explain the blocker rather than guessing.

Severity:

| Severity | Meaning | Gate effect |
| --- | --- | --- |
| Critical | Severe security, safety, or data-loss defect | Blocks |
| High | Core correctness failure or serious regression | Blocks |
| Medium | Material requirement gap or limited correctness defect | Blocks |
| Low | Non-blocking improvement with no material requirement failure | Record disposition |

Within the rejection limit below, send fixes to the implementer. Obtain a new worker
report and independent verification of remediation, including regression checks and the
new SHA. A previous approval does not cover later changes. Track each finding as fixed
with evidence, invalid with evidence, or outstanding; never silently downgrade blockers
to obtain approval.

When a rejection arrives, record it in the plan and check the count before sending any
fix or message to a worker: messaging a finished Dispatch can start a new attempt.
After two rejections for blocking findings on the same slice, the foundation, or the
final integrated feature, stop remediating it. Give the human both reports and your
view of whether the specification, contract, or plan is at fault.
Resume only as the human directs: revise the plan, allow another attempt, or stop.
Continue unaffected slices. Rejections caused only by unavailable checks do not count;
those are blockers to report. A new worker, Task, or session does not reset the count.

Exit: an independent approval for the current SHA, no unresolved blocking findings,
and evidence for required checks. Record low-severity deferrals and their risks.
Reviewer Task completion alone never opens the gate.

Use this protocol again for final integrated review. Its reviewer must not have
implemented slices or integration fixes; review the complete feature and interactions,
not only the merge diff. A fresh reviewer is preferable to reusing slice reviewers.
