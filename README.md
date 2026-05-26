# Apache Causeway Agentic AI Skills Pack

This pack defines reusable rules and skills for agentic AI working on Apache Causeway applications.

The central design principle is:

> Causeway feature work is not complete when code compiles. It is complete when the domain behaviour, metamodel exposure, layout/security impact, fixture support, and tests have all been implemented and verified.

## Contents

- `guardrails/`
  - Cross-cutting rules that apply to all skills.
- `skills/`
  - Individual task-oriented skills.
- `workflows/`
  - Orchestrator-style workflows that combine multiple skills.

## Recommended usage

Use the orchestrator workflow for any non-trivial feature request:

```text
workflows/causeway-feature-change-workflow.yaml
```

Every feature-adding skill should inherit:

```text
guardrails/causeway-feature-definition-of-done.yaml
guardrails/causeway-testing-and-verification.yaml
guardrails/causeway-metamodel-safety.yaml
guardrails/causeway-security-layout-review.yaml
```

## Philosophy

Do not make these generic Java skills with Causeway terminology sprinkled on top.

Make them metamodel-aware.

Every change should ask:

- What domain behaviour is being changed?
- Where should the behaviour live: entity, mixin, domain service, view model, repository, fixture, or test?
- What member appears in the generated UI/API?
- What business rules govern visibility, usability, validation, defaults, choices, and auto-complete?
- How is the member laid out?
- How is it secured?
- How can the behaviour be verified with fixtures and tests?
