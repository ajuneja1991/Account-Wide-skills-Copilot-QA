# Account-Wide QA Copilot Instructions

These instructions apply to all QA repositories in this account and guide GitHub Copilot to produce high-quality, consistent test automation code.

## General QA Principles

- Follow the **Arrange-Act-Assert (AAA)** pattern for all unit and integration tests.
- Write **one assertion per test** where possible; keep tests focused and independent.
- Use **descriptive test names** that clearly state the scenario and expected outcome (e.g., `should_return_404_when_user_not_found`).
- Prefer **data-driven tests** (parameterized/table-driven) for testing multiple input combinations.
- Always clean up test state in `afterEach`/`tearDown` to prevent test pollution.
- Mock or stub external dependencies (databases, third-party APIs) to keep tests fast and deterministic.
- Avoid hard-coded credentials, URLs, or environment-specific values in test code; use environment variables or configuration files.

## Test Organisation

- Group tests by feature or module, mirroring the structure of the source code.
- Place unit tests alongside the source files they test (e.g., `src/utils/parser.test.ts`).
- Place integration and E2E tests in a top-level `tests/` or `e2e/` directory.
- Name test files consistently: `<module>.test.<ext>` for unit tests, `<feature>.spec.<ext>` for E2E/integration tests.

## Code Style

- Prefer async/await over callbacks or raw Promises in asynchronous tests.
- Use meaningful variable names; avoid single-letter names except in loop counters.
- Keep test helper functions small and focused; extract shared setup into fixtures or factories.
- Add a brief comment only when a test covers a non-obvious edge case.

## Coverage & Quality

- Aim for at least **80% code coverage** on business-critical modules.
- Include tests for happy paths, edge cases, and error/exception scenarios.
- Treat test code with the same quality standard as production code (review, lint, refactor).

## CI / CD Integration

- All tests must pass before a pull request is merged.
- Keep the test suite fast: unit tests should complete in under 2 minutes; integration tests under 10 minutes.
- Tag slow or environment-dependent tests so they can be skipped locally if needed.
