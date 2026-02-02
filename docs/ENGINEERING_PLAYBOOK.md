# ENGINEERING_PLAYBOOK
## Engineering Rules for Implementation, Review, and Operations

## 0. Purpose and positioning
This document defines **implementation and operational rules** to keep the codebase consistent with:

- `DESIGN_SPEC.md` (decision source of truth)
- `DESIGN_BASIC.md` (alignment targets)
- `DESIGN_DETAIL.md` (implementation-ready design)

> Note on NFR: NFR targets are agreed in `DESIGN_BASIC.md`; implementation and verification practices here must satisfy those targets.

---

## 1. Non-negotiable principles
### 1.1 Return to design decisions
If a change affects architecture/boundaries/contracts:
- update `DESIGN_SPEC.md` / `DESIGN_DETAIL.md` first,
- do not “absorb” architectural change purely in code.

### 1.2 Do not cross boundaries
- Domain must not reference external systems/frameworks.
- External I/O must be isolated in adapters.

### 1.3 Abstraction is an investment
- Do not introduce interfaces for a single implementation unless a documented driver requires it.

---

## 2. Naming rules (mandatory)
### 2.1 Principles
- Names must make responsibility obvious.
- Avoid unexplained abbreviations.
- Prefer searchable, explicit terms.

### 2.2 Allowed suffixes
- UseCase
- Rule
- Policy
- Repository
- Adapter
- Factory
- Mapper
- Validator

### 2.3 Forbidden words
- Manager
- Util / Utility
- Helper
- Common
- Base (except true abstract base types where justified)

---

## 3. Directory & placement rules
### 3.1 Baseline layout
```
/domain
/usecase
/adapter
```

### 3.2 Placement constraints
- Do not put I/O in domain.
- Keep data transformation in mappers.
- Do not introduce “catch-all” modules for convenience.

---

## 4. Dependency rules
- UseCase may depend on Domain and Ports.
- Adapters implement Ports.
- Domain depends on nothing external.

Violations are treated as implementation defects.

---

## 5. Public API discipline
### 5.1 Definition
A “public API” is any function/type meant to be used across module boundaries.

### 5.2 Rules
- Public APIs must be listed in `DESIGN_DETAIL.md`.
- API changes require updating design docs before merging.

---

## 6. Error handling rules
### 6.1 General
- Prefer explicit error types/results over generic exceptions in core logic.
- Avoid leaking infrastructure exceptions into domain.

### 6.2 External failures
- Do not silently swallow failures in adapters.
- Surface meaningful failures to use cases.

---

## 7. Testing rules
### 7.1 Priority order
1) Domain (thick)
2) UseCase (medium)
3) Adapter (thin, contract-focused)
4) E2E (minimal)

### 7.2 Expectations
- Domain tests: deterministic, fast, broad coverage.
- UseCase tests: orchestration and representative failure modes.
- Adapter tests: contract and boundary behavior.
- E2E: only critical journeys.

---

## 8. Logging & operations
- Log errors with enough context for diagnosis.
- Keep normal-path logs minimal.
- Ensure incident triage is feasible from logs and metrics.

---

## 9. PR template (copy/paste)

```markdown
## Summary
-

## Design impact
- Impacts architecture/boundaries/contracts?
  - [ ] No
  - [ ] Yes (design docs updated)

## Checks
- [ ] Boundary/dependency rules not violated
- [ ] Naming rules followed (no forbidden words)
- [ ] Public API changes reflected in DESIGN_DETAIL
- [ ] Tests added/updated according to strategy
- [ ] NFR targets are not degraded (performance/availability/observability/security)
```

---

## 10. Reviewer focus
- Does this conflict with architecture drivers?
- Did change reasons get mixed?
- Did extension points degrade into edits?
- Did contracts/failure handling become ambiguous?
