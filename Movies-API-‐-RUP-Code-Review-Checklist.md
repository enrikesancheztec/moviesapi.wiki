# Movies API - RUP Code Review Checklist

This checklist applies Rational Unified Process (RUP) principles and guidelines to code reviews in this Spring Boot project.

## Review Metadata

- Reviewer:
- Author:
- Date:
- PR / Branch:
- Iteration:
- RUP Phase: [ ] Inception  [ ] Elaboration  [ ] Construction  [ ] Transition
- Use Case / Requirement ID:
- Risk Level: [ ] Low  [ ] Medium  [ ] High
- LOC reviewed:

## 1. RUP Principles Compliance

### 1.1 Iterative and Incremental Development

- [ ] The change is small enough for one iteration and has clear iteration goals.
- [ ] Scope is controlled; no unrelated refactors are mixed in.
- [ ] Increment can be validated independently.

### 1.2 Use-Case Driven Development

- [ ] The implementation traces to a use case, user story, or requirement.
- [ ] Main flow and alternative/error flows are addressed.
- [ ] Acceptance criteria are reflected in code and tests.

### 1.3 Architecture-Centric Development

- [ ] The change respects project layering (`controller`, `service`, `dao/repository`, `entity`, `mapper`, `config`).

### 1.4 Quality as a Continuous Objective

- [ ] Build and tests are green for this increment.
- [ ] Code quality remains stable or improves.

## 2. RUP Disciplines - Review Checks

### 2.1 Requirements Discipline

- [ ] Functional requirements are fully implemented.
- [ ] Requirement-to-code traceability is clear in PR description and test naming.

### 2.2 Analysis and Design Discipline

- [ ] Design is coherent, minimal, and follows existing patterns.
- [ ] Responsibilities are well separated among classes.
- [ ] Interfaces/DTOs are stable and do not leak internal details.

### 2.3 Implementation Discipline

- [ ] Code is readable, maintainable, and consistent with project style.
- [ ] No dead code, duplicated logic, or hidden side effects were introduced.
- [ ] Exceptions are handled predictably and mapped to proper API responses.

### 2.4 Test Discipline

- [ ] Unit tests cover core logic and edge conditions.
- [ ] Integration tests validate endpoint behavior and contracts.
- [ ] Negative paths are tested (`400`, `404`, `409`, auth failures, etc.).
- [ ] Test environment assumptions are respected (`test` profile with H2).


## 3. Technical Deep Checks for Movies API

### 3.1 API Contract and Controller

- [ ] Correct HTTP methods/status codes are used.
- [ ] Bean Validation is applied where needed.
- [ ] Path ID vs payload ID consistency is enforced.
- [ ] API docs remain accurate (Swagger/OpenAPI).

### 3.2 Security

- [ ] No secrets or sensitive data are hardcoded or logged.

## 4. Final Review Decision

- Decision: [ ] Approve  [ ] Request Changes
- Summary:
- Risks accepted (if any):
- Required follow-up actions:
