# Account-Wide-skills-Copilot-QA

A centralised repository of GitHub Copilot account-wide AI skills, instructions, and agent definitions for QA automation. These resources are automatically applied to all QA repositories in the account, providing consistent coding standards, reusable workflows, and guided automation patterns.

---

## Repository Structure

```
.github/
├── copilot-instructions.md          # Global QA instructions (applied to all repositories)
├── instructions/                    # Path-specific instruction files
│   ├── test-writing.instructions.md
│   ├── api-testing.instructions.md
│   ├── e2e-testing.instructions.md
│   └── performance-testing.instructions.md
├── agents/
│   └── qa-agent.md                  # QA automation agent instructions
└── skills/                          # Reusable, task-based Copilot skills
    ├── write-test-cases/
    │   └── SKILL.md
    ├── api-testing/
    │   └── SKILL.md
    ├── e2e-testing/
    │   └── SKILL.md
    ├── performance-testing/
    │   └── SKILL.md
    └── bug-reporting/
        └── SKILL.md
```

---

## Available Skills

| Skill | Location | Description |
|-------|----------|-------------|
| **Write Test Cases** | `.github/skills/write-test-cases/` | Generate comprehensive unit/integration test cases using AAA pattern |
| **API Testing** | `.github/skills/api-testing/` | Create REST/GraphQL API tests with contract validation and error-scenario coverage |
| **E2E Testing** | `.github/skills/e2e-testing/` | Build end-to-end tests using the Page Object Model pattern |
| **Performance Testing** | `.github/skills/performance-testing/` | Create load test scripts with SLA thresholds (k6, Locust, Gatling) |
| **Bug Reporting** | `.github/skills/bug-reporting/` | Generate structured bug reports and minimal reproductions |

---

## Path-Specific Instructions

| File | Applies To | Purpose |
|------|-----------|---------|
| `test-writing.instructions.md` | `**/*.test.*`, `**/*.spec.*`, `**/tests/**` | Test structure, naming, mocking, and async patterns |
| `api-testing.instructions.md` | `**/api/**`, `**/*.api.test.*` | API request construction, response validation, auth testing |
| `e2e-testing.instructions.md` | `**/e2e/**`, `**/playwright/**`, `**/cypress/**` | Page Object Model, stability, cross-browser, reporting |
| `performance-testing.instructions.md` | `**/performance/**`, `**/*.perf.test.*` | Baselines, thresholds, tooling, environment isolation |

---

## Usage

### In Any QA Repository

The global instructions in `.github/copilot-instructions.md` are applied automatically when GitHub Copilot is active.

To invoke a specific skill in agent mode, reference it by name:

```
Use the "Write Test Cases" skill to generate tests for the `OrderService.calculateTotal()` method.
```

```
Use the "API Testing" skill to create tests for the POST /api/v1/orders endpoint.
```

```
Use the "Bug Reporting" skill to document the checkout redirect failure in Safari.
```

### Adding a New Skill

1. Create a new directory under `.github/skills/<skill-name>/`.
2. Add a `SKILL.md` file following the existing format (Description, When to Use, Steps, Output, Example Prompt).
3. Open a pull request with a description of the new skill.

---

## Contributing

Pull requests adding new skills or improving existing instructions are welcome. Please ensure that:
- Skill steps are actionable and reference the account-wide QA standards.
- Instruction files include the correct `applyTo` glob pattern in their front matter.
- Changes are reviewed by at least one other QA team member before merging.
