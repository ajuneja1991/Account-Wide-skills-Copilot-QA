# Skill: Performance Testing

## Description

Create or enhance performance and load test scripts to validate application behaviour under expected and peak traffic conditions.

## When to Use

Invoke this skill when you need to:
- Establish a performance baseline for a new service.
- Validate that a feature meets defined SLA thresholds.
- Investigate a performance regression identified in production or monitoring.

## Steps

1. **Define the test objectives** – Document the SLA targets: p95 response time, max error rate, target throughput (RPS).
2. **Identify critical scenarios** – Select the user flows or endpoints that carry the most traffic or have the highest business impact.
3. **Choose the tool** – Use the tool already configured in the project (k6, Locust, Gatling, or JMeter); install it if not present.
4. **Write the script** – Implement the load test with:
   - Ramp-up phase (gradual increase to target load).
   - Steady-state phase (sustain peak load for a defined duration).
   - Ramp-down phase.
5. **Configure thresholds** – Set hard failure thresholds in the script so CI automatically detects breaches.
6. **Parameterise test data** – Use CSV files or data factories to vary inputs across virtual users.
7. **Run the test** – Execute against the target environment; collect metrics (response time percentiles, RPS, error rate).
8. **Analyse results** – Compare against baseline and SLA targets; document findings.
9. **Report** – Produce a summary with: peak RPS achieved, p95 latency, error rate, and any threshold violations.

## Output

- A load test script in the project's chosen tool format.
- A `results/` directory structure for storing raw output.
- A short summary report in Markdown format.

## Example Prompt

> "Write a k6 load test for the `GET /api/products` endpoint. Ramp up to 100 virtual users over 30 seconds, hold for 2 minutes, then ramp down. Fail if p95 latency exceeds 500 ms or error rate exceeds 1%."
