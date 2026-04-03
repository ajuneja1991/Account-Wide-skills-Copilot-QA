# Skill: API Testing

## Description

Create or enhance API tests for REST or GraphQL endpoints, covering contract validation, authentication, error handling, and edge cases.

## When to Use

Invoke this skill when you need to:
- Write integration tests for a new or changed REST/GraphQL endpoint.
- Validate the API contract between a consumer and provider.
- Improve error-scenario coverage for existing API tests.

## Steps

1. **Gather endpoint details** – Collect the HTTP method, URL pattern, request schema, response schema, and authentication requirements.
2. **Identify test scenarios** – Include:
   - Valid request → expected 2xx response and body.
   - Invalid/missing fields → expected 4xx response and error schema.
   - Unauthorised access → expected 401/403 response.
   - Edge cases: empty lists, maximum payload sizes, special characters.
3. **Set up the test client** – Initialise the HTTP client (e.g., `supertest`, `axios`, `requests`) with the base URL and shared auth headers.
4. **Write request/response assertions** – Assert on status code, response body fields, and relevant headers.
5. **Add schema validation** – Use a schema validator (e.g., Zod, Joi, JSON Schema) to assert the full response structure.
6. **Handle test isolation** – Create any required resources via API before the test and delete them in teardown.
7. **Run and verify** – Execute the tests; confirm that all assertions pass against the real or mocked service.

## Output

A complete, runnable API test file using the project's established framework, with:
- A `describe` block per endpoint.
- Separate `it`/`test` blocks for each scenario.
- Shared setup (base URL, auth token) factored into `beforeAll`/`beforeEach`.

## Example Prompt

> "Write API tests for `POST /api/v1/users` that verify successful user creation, duplicate email rejection, and unauthorised access."
