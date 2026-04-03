# Skill: Write Test Cases

## Description

Generate comprehensive test cases for a given function, module, or user story, following the account-wide QA standards.

## When to Use

Invoke this skill when you need to:
- Add test coverage for a new feature or bug fix.
- Generate a full test suite for an untested module.
- Produce test cases from a user story or acceptance criteria.

## Steps

1. **Identify the unit under test** – Determine the function, class, or API endpoint to be tested.
2. **List test scenarios** – Enumerate happy paths, edge cases, boundary values, and error conditions.
3. **Map to test structure** – For each scenario, define:
   - **Arrange**: the inputs and preconditions.
   - **Act**: the call or interaction.
   - **Assert**: the expected output or side effect.
4. **Write the tests** – Implement the test cases using the framework already in use in the repository.
5. **Run and verify** – Execute the tests to confirm they pass (happy paths) and fail meaningfully for incorrect code.
6. **Review coverage** – Check that all listed scenarios are covered and no important case was missed.

## Output

A complete, runnable test file with:
- Descriptive test names following the repository's naming convention.
- All necessary imports and setup.
- Inline comments only for non-obvious edge cases.

## Example Prompt

> "Write test cases for the `calculateDiscount(price, couponCode)` function that applies a percentage discount when the coupon is valid and returns the original price when it is not."
