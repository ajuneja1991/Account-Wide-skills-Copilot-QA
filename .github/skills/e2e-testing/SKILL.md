# Skill: End-to-End (E2E) Testing

## Description

Build or extend E2E tests using the Page Object Model pattern to cover complete user workflows in a web application.

## When to Use

Invoke this skill when you need to:
- Add E2E coverage for a new user-facing feature.
- Refactor existing E2E tests to use the Page Object Model.
- Create a smoke suite for critical user journeys.

## Steps

1. **Define the user journey** – Document the sequence of steps a user takes to complete the workflow (e.g., login → add item to cart → checkout).
2. **Identify the pages involved** – List each page or modal that is part of the journey.
3. **Create or update Page Objects** – For each page:
   - Define locators as class properties using accessible selectors (`getByRole`, `getByLabel`, `data-testid`).
   - Implement methods that represent user actions on that page (e.g., `login(username, password)`, `addToCart(itemName)`).
4. **Write the test** – Compose the journey by calling Page Object methods in sequence.
5. **Add assertions** – Assert on the final state (URL, page content, success message) using the Page Object's getter methods.
6. **Handle test data** – Seed required data via API before the test; clean up afterwards.
7. **Tag the test** – Apply appropriate tags (`@smoke`, `@regression`) for CI filtering.
8. **Run and verify** – Execute the test against the target environment and confirm it passes.

## Output

- One or more Page Object files (`src/pages/<PageName>Page.ts`).
- A test spec file (`e2e/<feature>.spec.ts`) that uses those Page Objects.
- Any required fixtures or helper utilities.

## Example Prompt

> "Write an E2E test for the user login journey: navigate to `/login`, enter valid credentials, submit the form, and assert that the user is redirected to the dashboard."
