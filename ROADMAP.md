# Quality Engineering Portfolio Roadmap

All new projects below are **planned**, not completed. Use synthetic data and personal demo systems only.

## Quality gates

| Criterion | Weight |
| --- | ---: |
| Architecture | 20 |
| Maintainability | 20 |
| Test strategy and assertions | 15 |
| CI and reproducibility | 15 |
| English documentation | 10 |
| Security and secrets management | 10 |
| Reports and evidence | 10 |

Target: 85/100 or higher, no critical security findings, reproducible execution and documented limitations. Review source and CI evidence before promoting a project. Never claim an unexecuted test passed.

## Existing public projects

- [ ] mobile-api-ai-assessment: review architecture, secrets, dependencies and CI artifacts.
- [ ] random-quote-api: review contracts, tests, coverage and CI.
- [ ] DemoBlaze: review Cypress architecture and modernization needs.
- [ ] MobileDeviceChallenge: review Appium architecture and reproducibility.
- [ ] KaratePractice: inspect implementation and documentation.
- [ ] AutomationPracticeSerenityScreenplay: inspect implementation and documentation.

## Planned projects

| Project | Acceptance criteria |
| --- | --- |
| playwright-enterprise-framework | Typed fixtures, page objects, isolated data, Chromium/Firefox/WebKit, parallel execution, traces and CI reports |
| modular-api-testing-framework | REST and GraphQL clients, schema validation, authentication, negative cases, data isolation, contract tests and CI |
| agentic-qa-engineering | Requirements analysis, risk matrix, test generation and review agents, structured outputs, MCP integration, evaluation and human approval |
| jira-quality-integration | Sandbox Jira issue traceability, test result publishing, idempotency, secure credentials, dry-run and human approval for writes; Xray optional |
| performance-engineering-k6 | Smoke, load, stress, spike and soak against an owned demo service; thresholds, percentiles, throughput, dashboards and analysis |
| security-and-accessibility-testing | Authorized demo target, access-control tests, axe-core and safe OWASP ZAP checks |
| data-quality-automation | Pytest and SQL checks for integrity, duplicates, transformations and data contracts |

## Delivery order

1. Audit public personal repositories and curate the profile.
2. Modernize selected projects and validate execution.
3. Implement missing web and API demonstrations.
4. Add agents, Jira, performance and remaining demonstrations.
5. Publish a portfolio website and verify links.
6. Update English and Spanish CVs (editable Word and PDF), preserving verified employment facts.

No private or employer/client repositories, credentials, or confidential data may be used. No job applications are sent as part of this project.

## Greenfield-first strategy

New projects are the primary evidence of current engineering skills. Legacy public projects are historical evidence: review, modernize selectively, and consider archiving only after owner approval. Do not delete repositories or change visibility.

### CommerceLab (planned)

An owned, synthetic commerce and operations application, not a classic automation challenge site. Proposed stack: Next.js/TypeScript frontend, modular Node.js API, PostgreSQL, Redis-backed jobs and Docker Compose. Start with a modular monolith; introduce service boundaries only when justified.

MVP: authentication, role-based authorization, product search/filtering/pagination, inventory, orders, simulated payment, asynchronous order processing, audit history and deterministic seed/reset tooling. No real payments or personal data.

Acceptance: documented API contracts, unit/integration tests, reproducible local setup, isolated test data, CI and observable application behavior. Load and security tests run only against owned authorized environments.

### Shared engineering standards

Create reusable agent instructions and skills before building new frameworks. See [ENGINEERING_STANDARDS.md](ENGINEERING_STANDARDS.md). Treat generated code as untrusted until reviewed and tested. Keep agents provider-neutral where possible.

### Delivery priority (supersedes earlier ordering)

1. Establish shared standards and audit the two current portfolio candidates.
2. Build CommerceLab MVP and its baseline quality gates.
3. Build independent Playwright web and modular API suites against CommerceLab.
4. Add performance, Jira traceability and agent workflows.
5. Add accessibility, security and data quality; modernize selected legacy projects in parallel as capacity permits.
6. Publish curated portfolio and update both CVs. Only validated projects are featured.
