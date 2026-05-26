# Apache Causeway Agentic AI Rules — Copy/Paste Version

## Core rule

Causeway feature work is not complete when code compiles. It is complete when the domain behaviour, metamodel exposure, layout/security impact, fixture support, and tests have all been implemented and verified.

## Causeway feature Definition of Done

A change is not complete unless it has:

- domain behaviour implemented in the right place: entity, mixin, service, repository, view model, fixture, or test
- Causeway-visible surface reviewed: actions, properties, collections, menus, view models, contributed members, REST/API surface, or security features
- business rules implemented or reviewed: hide, disable, validate, defaults, choices, auto-complete, naming, descriptions, and action semantics
- fixture data or builders sufficient to exercise the feature deterministically
- automated tests, or an explicit written justification for why they were not added
- happy-path and negative/business-rule verification where applicable
- persistence verification where persisted state or relationships changed
- security/permission impact reviewed
- layout/menu impact reviewed
- exact verification commands and outcomes reported
- honest list of anything not verified

## Orchestrator rule

For every feature request:

1. Classify the change.
2. Inspect existing project conventions.
3. Choose the most specific implementation skill.
4. Add fixtures/test data.
5. Add automated tests.
6. Review metamodel, layout, and security impact.
7. Run narrow tests first.
8. Run module-level tests if practical.
9. Produce an evidence-based final report.

## Final report format

```text
Implemented:
- ...

Verified:
- Tests added/changed: ...
- Commands run: ...
- Behaviours verified: ...

Not verified / follow-up:
- ...
```

## Mandatory testing rules

- Prefer tests that exercise Causeway-visible domain behaviour.
- Prefer fixture-backed tests over ad hoc setup for persisted or UI/API-visible features.
- Every feature test set should include at least one happy path and one negative/business-rule case unless inapplicable.
- Test hide/disable/validate/default/choices/auto-complete support methods when feature behaviour depends on them.
- For persisted entities and relationships, verify round-trip persistence, transaction boundaries, cascading/orphan behaviour, ordering, and reload behaviour where relevant.
- If permissions are affected, include a security verification or state why it is handled elsewhere.
- If layout is affected, verify layout member references are still valid.
- Do not claim tests were run if they were not.

## Metamodel safety rules

- Determine whether the change affects an action, property, collection, service, menu, view model, mixin, or fixture.
- Ensure support methods match the member they support.
- Ensure actions have suitable semantics: SAFE, IDEMPOTENT, or NON_IDEMPOTENT.
- Avoid accidentally exposing technical getters, persistence internals, mutable collections, framework state, injected services, or audit fields.
- Preserve member IDs unless the change intentionally breaks compatibility.
- Check layout XML references after changing member names or visibility.
- Check for duplicate contributed members or conflicting mixins.
- Be explicit about transaction boundaries for state-changing actions.

## Security/layout rules

- Identify feature identifiers affected by new or changed members.
- Apply least privilege.
- Be cautious with destructive, administrative, batch, export, import, or integration-triggering actions.
- Follow the module's existing layout style.
- Ensure parent/child navigation and associated actions make sense.
- Consider whether REST/API exposure should be hidden, secured, or wrapped.

## Recommended skill list

- causeway-analyse-domain-object
- causeway-add-domain-action
- causeway-add-property-or-collection
- causeway-create-mixin
- causeway-create-domain-service
- causeway-create-view-model
- causeway-author-layout
- causeway-add-business-rules
- causeway-create-fixture-script
- causeway-generate-integration-test
- causeway-review-security-permissions
- causeway-validate-metamodel
- causeway-refactor-to-mixin
- causeway-modernize-isis-to-causeway
- causeway-document-domain-lifecycle
- causeway-run-and-summarise-tests
- causeway-review-test-coverage-for-feature
