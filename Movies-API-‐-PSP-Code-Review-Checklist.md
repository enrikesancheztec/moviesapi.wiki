# Movies API - PSP Code Review Checklist

This checklist follows PSP (Personal Software Process) principles and is tailored to this Spring Boot project.

## Review Metadata (PSP)

- Reviewer:
- Author:
- Date:
- PR / Branch:
- Module(s):
- Estimated review time (min):
- Actual review time (min):
- LOC reviewed:

## 1. Entry Criteria (Before Starting)

- [ ] Requirements or user story are clear and testable.
- [ ] Acceptance criteria are defined.
- [ ] Reviewer understands impacted layers (`controller`, `service`, `dao/repository`, `entity`, `mapper`, `config`).

## 2. Design and Architecture Checks

- [ ] Change is consistent with existing architecture and package boundaries.
- [ ] Controller logic is thin; business decisions are in services.
- [ ] Data access concerns remain in DAO/repository layer.
- [ ] Mapping logic does not contain hidden business rules.
- [ ] New dependencies are justified and minimal.

## 3. Functional Correctness Checks

- [ ] API behavior matches acceptance criteria.
- [ ] Correct HTTP codes are returned (`200`, `201`, `400`, `404`, `409`, etc.).
- [ ] Input validation is complete and consistent.
- [ ] Error paths are implemented and predictable.
- [ ] Edge cases are covered (null/empty/boundary/duplicate/missing resource).

## 4. Security and Privacy Checks

- [ ] No sensitive information is exposed in responses or logs.

## 5. Data and Transaction Checks

- [ ] Entity relationships and constraints are correct.
- [ ] Uniqueness and referential integrity are enforced.
- [ ] Query behavior avoids obvious N+1 and unnecessary eager loading.

## 6. Test and Verification Checks

- [ ] Unit tests cover new logic and failure paths.
- [ ] Integration tests cover endpoint behavior changes.

## 7. Documentation and Maintainability Checks

- [ ] README/API docs updated when behavior or setup changed.
- [ ] Code is readable and intention-revealing.
- [ ] Naming is consistent with domain language.
- [ ] Logging is useful and appropriately leveled.
- [ ] TODOs or deferred work are tracked explicitly.

## 8. PSP Defect Recording

Record each issue found during review.

| # | File | Type | Severity | Injected Phase | Removed Phase | Description | Fix Verified |
|---|------|------|----------|----------------|---------------|-------------|--------------|
| 1 |      |      |          |                | Code Review   |             | [ ] |
| 2 |      |      |          |                | Code Review   |             | [ ] |
| 3 |      |      |          |                | Code Review   |             | [ ] |

### PSP Defect Type Reference

Use one of these PSP-oriented types:

- Function: wrong or missing behavior.
- Interface: API contract mismatch (request/response/DTO).
- Checking: missing validation or guards.
- Data: schema/entity/query/data consistency issue.
- Assignment: wrong value/initialization/constants/config.
- Timing/Serialization: order/concurrency/state issues.
- Documentation: incorrect or missing docs/comments.
- Syntax/Build: compile/config/build problems.

## 9. PSP Metrics (Fill After Review)

- Total defects found:
- Defects per KLOC:
- Major defects:
- Minor defects:
- Review rate (LOC/hour):
- Defect removal leverage (review defects vs test defects):
- Rework time after review (min):

## 10. Exit Criteria (Review Complete)

- [ ] All major defects are fixed and verified.
- [ ] Minor defects are fixed or explicitly accepted.
- [ ] No unresolved security/data-integrity risk remains.
- [ ] Tests and build are green after fixes.
- [ ] Reviewer recommendation is explicit: Approve / Request Changes.

---

## Quick Reviewer Recommendation

- Decision: [ ] Approve  [ ] Request Changes
- Summary:
- Follow-up actions:
