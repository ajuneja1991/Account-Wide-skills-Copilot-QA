---
applyTo: "**/*.test.*,**/*.spec.*,**/tests/**,**/test/**"
---

# Test Writing Instructions

## Structure & Naming

- Use the pattern `<unit>_<scenario>_<expected>` or `should <action> when <condition>` for test names.
- Organise tests in `describe` / `context` blocks by feature area.
- Keep each test under 30 lines; extract helpers if the setup is complex.

## Assertions

- Prefer specific matchers over generic equality (e.g., `toContain`, `toThrow`, `toMatchObject`).
- Assert on behaviour and output, not on internal implementation details.
- Include a failure message in assertions where the cause would not be immediately obvious.

## Test Data

- Use **factory functions** or **fixtures** to create test data; avoid duplicating object literals across tests.
- Use realistic but minimal data; do not include sensitive information.
- Reset shared state (e.g., mock call counts, database tables) in `beforeEach`/`afterEach`.

## Mocking & Stubbing

- Mock at the boundary of the system under test, not deep inside it.
- Verify that mocks are called with the expected arguments when the interaction matters.
- Restore original implementations in `afterEach` to avoid cross-test contamination.

## Async Tests

- Always `await` async calls or return the Promise from the test function.
- Set an explicit timeout for tests that involve network or I/O operations.
- Use fake timers when testing time-dependent logic.
