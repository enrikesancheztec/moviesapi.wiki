# Movies API Code Review Checklist

Use this checklist during pull request reviews for this project.

## 1. Scope and Design

- [ ] The change has a clear purpose and is limited to the stated scope.
- [ ] Public API behavior changes are documented in the PR description and, if needed, in README/API docs.
- [ ] Error handling and edge cases are considered (nulls, invalid IDs, empty results, duplicates).

## 2. Project Structure and Layering

- [ ] Code follows the existing package structure (`controller`, `service`, `dao`, `repository`, `entity`, `mapper`, `config`).
- [ ] Controllers are thin: no business logic in controller methods.
- [ ] Services contain business rules and orchestration.
- [ ] Repositories/DAOs are focused on data access concerns.
- [ ] Mappers only map data and do not add side effects.

## 3. API and Controller Quality

- [ ] Endpoints use correct HTTP methods and status codes (`200`, `201`, `400`, `404`, `409`, etc.).
- [ ] Request validation is implemented with Bean Validation where appropriate.
- [ ] Path variables, query params, and payload IDs are validated consistently.
- [ ] Responses do not expose internal or sensitive fields.
- [ ] Swagger/OpenAPI output remains correct for changed endpoints.

## 4. Security

- [ ] No credentials/secrets are hardcoded or logged.
- [ ] Security-related failures return appropriate responses without leaking internals.

## 5. Persistence and Data Integrity

- [ ] Database constraints and uniqueness assumptions are enforced in code and/or schema.
- [ ] Changes avoid N+1 query patterns and unnecessary eager loading.

## 6. Error Handling and Logging

- [ ] Exceptions are translated into stable API error responses.
- [ ] Logging levels are appropriate (`INFO` vs `DEBUG`) and do not flood output.
- [ ] No sensitive data is written to logs.

## 7. Tests

- [ ] Unit and/or integration tests cover the new behavior and regressions.
- [ ] Negative-path tests exist for validation and not-found/conflict scenarios.
