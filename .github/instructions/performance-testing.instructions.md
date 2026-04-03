---
applyTo: "**/performance/**,**/load/**,**/*.perf.test.*,**/*.load.test.*"
---

# Performance Testing Instructions

## Baseline & Thresholds

- Define and document baseline metrics (p50, p95, p99 response times; requests per second; error rate) before running load tests.
- Configure hard failure thresholds in the test script so CI fails automatically when they are breached.
- Store baseline results in version control so regressions are detectable over time.

## Test Scenarios

- Model realistic user behaviour using production traffic profiles where available.
- Include ramp-up, steady-state, and ramp-down phases in every load test.
- Test at 1×, 2×, and 5× expected peak traffic to identify the breaking point.

## Environment

- Run performance tests in an environment that mirrors production (same tier, same configuration).
- Isolate the SUT from unrelated workloads during a performance test run.
- Record CPU, memory, and DB connection metrics alongside application-level metrics.

## Tooling

- Use k6, Locust, or Gatling for load testing; document the chosen tool in the project README.
- Export results in a machine-readable format (JSON, CSV) for trend analysis.
- Integrate performance tests into CI as a scheduled job, not a blocking check on every PR.
