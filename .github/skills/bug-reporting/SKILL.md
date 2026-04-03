# Skill: Bug Reporting

## Description

Generate a well-structured bug report from a failing test, an observed defect, or a reproduction script, following the account-wide bug reporting standard.

## When to Use

Invoke this skill when you need to:
- Document a defect discovered during manual or automated testing.
- Convert a failing test or stack trace into a GitHub issue.
- Provide a minimal reproduction for a reported defect.

## Steps

1. **Capture the observed behaviour** – Record exactly what happened: error message, stack trace, screenshot, or log output.
2. **Identify the expected behaviour** – State what the correct behaviour should be, referencing the specification or acceptance criteria if available.
3. **Determine the severity** – Classify the bug as `Critical`, `High`, `Medium`, or `Low` based on user impact.
4. **Write reproduction steps** – List the minimum steps required to reproduce the issue, numbered and specific.
5. **Provide environment details** – Note the OS, browser/runtime version, application version, and relevant configuration.
6. **Create a minimal reproduction** – If possible, produce a failing test or small code snippet that reproduces the defect.
7. **Suggest a root cause** – If the cause is known or suspected, include a brief analysis.
8. **Draft the GitHub issue** – Format the report using the template below.

## Bug Report Template

```markdown
## Summary
<One-sentence description of the defect>

## Severity
<Critical | High | Medium | Low>

## Steps to Reproduce
1. 
2. 
3. 

## Observed Behaviour
<What actually happens>

## Expected Behaviour
<What should happen>

## Environment
- OS: 
- Browser / Runtime: 
- Application version: 

## Logs / Screenshots
<Attach or paste relevant output>

## Root Cause (if known)
<Brief analysis>

## Suggested Fix (if known)
<Proposed change>
```

## Example Prompt

> "Create a bug report for the issue where the login form submits successfully but the user is not redirected to the dashboard in Safari on iOS 17."
