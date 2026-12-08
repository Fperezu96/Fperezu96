# Quality Engineering Lab — Engineering Standards

Status: baseline specification; agents and executable skills are not yet implemented.

## Agent responsibilities

| Agent | Inputs | Outputs |
| --- | --- | --- |
| Requirements analyst | Story, acceptance criteria, contracts | Ambiguities, risk matrix, traceable test plan |
| Automation architect | Test plan, repository conventions | Framework design, ADRs, implementation tasks |
| Web automation engineer | Approved scenarios, UI contracts | Playwright tests, fixtures and page/component objects |
| API automation engineer | OpenAPI/GraphQL contracts, scenarios | Typed clients, schemas, isolated tests |
| Performance engineer | Workload model, SLOs, owned target | k6 scripts, thresholds and evidence-based analysis |
| Quality reviewer | Diff, test results, requirements | Findings by severity, evidence gaps and release recommendation |
| Traceability agent | Approved test results and issue IDs | Dry-run Jira payloads, traceability matrix |
| Security reviewer | Diff, dependency and secret scan results | Findings and remediation recommendations |

Agents do not approve their own changes. Human approval is required for external writes, publishing, destructive changes and access to sensitive environments.

## Planned reusable skills

Each skill will have a SKILL.md with trigger, inputs, procedure, output contract, validation commands, failure handling and examples.

- risk-based-test-design: equivalence partitions, boundaries, state transitions, decision tables and risk coverage.
- playwright-web-tests: semantic locators, web-first assertions, isolated fixtures, no fixed sleeps, browser matrix.
- modular-api-tests: typed clients, runtime schemas, authentication, positive/negative cases, deterministic setup and cleanup.
- k6-performance-tests: explicit workload, thresholds, authorized target, warm-up and reproducible reporting.
- jira-traceability: stable IDs, idempotency, dry-run, redaction and approved writes.
- framework-code-review: SOLID where useful, duplication, flaky tests, dependency and secret scanning.
- ci-quality-gates: lint, typecheck, tests, artifacts, failure propagation and reproducibility.
- portfolio-documentation: English README, architecture, limitations, setup and verified evidence.

## Definition of done

- Requirements and risks trace to tests; meaningful assertions verify behavior.
- Tests are independent and reproducible; retries do not hide defects.
- Use pinned dependencies/lockfiles, linting and static checks where supported.
- Never commit secrets, client data or production endpoints.
- CI retains evidence and propagates failures.
- Review actual execution results before claiming success; document failures and limitations.
- Keep implementation simple; introduce abstractions only for demonstrated needs.
- Public projects use synthetic data and owned or explicitly authorized targets.
