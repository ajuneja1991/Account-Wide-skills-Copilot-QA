---
applyTo: "**/e2e/**,**/playwright/**,**/cypress/**,**/*.e2e.test.*,**/*.e2e.spec.*"
---

# End-to-End (E2E) Testing Instructions

## Framework Conventions

- Use the **Page Object Model (POM)** pattern: encapsulate all selectors and interactions for a page in a dedicated class.
- Name page object files as `<PageName>Page.ts` (e.g., `LoginPage.ts`, `CheckoutPage.ts`).
- Prefer role-based or accessible name selectors (e.g., `getByRole`, `getByLabel`) over CSS/XPath.

## Test Design

- Cover complete user journeys, not individual UI components (those belong in unit/component tests).
- Keep each E2E test focused on a single user workflow to make failures easy to diagnose.
- Use test tags (`@smoke`, `@regression`, `@critical`) so subsets can be run in CI.

## Stability & Reliability

- Never use fixed `sleep`/`wait` delays; use explicit waits for element visibility or network responses.
- Retry flaky network interactions using the framework's built-in retry or `waitFor` utilities.
- Set a global test timeout appropriate to the environment (e.g., 30 s locally, 60 s in CI).

## Test Data

- Seed test data via API calls or a dedicated seed script, not through UI interactions.
- Use unique identifiers (timestamp, UUID) for test-created data to avoid conflicts in parallel runs.
- Roll back or delete test data as part of the test teardown.

## Screenshots & Reporting

- Capture screenshots and video recordings on test failure automatically.
- Store artefacts (screenshots, traces) in a CI-accessible path for post-run analysis.
- Include descriptive step annotations so traces are readable without additional comments.

## Cross-Browser & Responsive

- Run the core smoke suite against at least Chrome and Firefox.
- Include viewport tests for key breakpoints (mobile, tablet, desktop) for critical user flows.
