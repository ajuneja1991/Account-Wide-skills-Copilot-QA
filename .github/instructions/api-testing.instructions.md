---
applyTo: "**/api/**,**/integration/**,**/*.api.test.*,**/*.api.spec.*"
---

# API Testing Instructions

## Request Construction

- Use a dedicated HTTP client wrapper (e.g., `supertest`, `axios`, `requests`) rather than raw fetch calls.
- Define base URLs and common headers in a shared configuration file or fixture.
- Parameterise endpoint paths using constants or helper functions, never raw strings inline.

## Response Validation

- Assert on the HTTP status code first, then on the response body schema.
- Use JSON Schema or a typed assertion library to validate response structure.
- Validate required fields, data types, and value ranges for every critical endpoint.
- Check `Content-Type`, `Cache-Control`, and other relevant response headers where applicable.

## Authentication & Authorisation

- Test both authenticated and unauthenticated access paths for every protected endpoint.
- Verify that users with insufficient permissions receive a `403 Forbidden` response.
- Use short-lived test tokens or mocked auth middleware; never use production credentials.

## Error Scenarios

- Test all documented error codes (4xx, 5xx) by triggering the conditions that produce them.
- Verify that error response bodies follow the agreed error schema (e.g., `{ error, message, code }`).
- Include boundary tests for pagination limits, payload size limits, and rate limiting.

## Test Isolation

- Each API test must be independently runnable; use unique resource identifiers or transaction rollbacks.
- Clean up created resources in `afterEach`/`afterAll` to avoid state leakage between runs.
- Use contract tests (e.g., Pact) to decouple consumer and provider test suites in microservice environments.
