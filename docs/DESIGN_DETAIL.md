# DESIGN_DETAIL
## Detailed Design Document (Implementation & Technical Review)

> Purpose: Make implementation unambiguous and prevent design debates during PR review.

---

## 0. Positioning
- This document concretizes `DESIGN_BASIC.md` and is consistent with `DESIGN_SPEC.md`.
- Complex/critical areas are visualized; trivial or repetitive areas are described via tables/APIs/contracts.
- Engineering rules and naming conventions are enforced via `ENGINEERING_PLAYBOOK.md`.

---

## 1. Module Structure (Required)
```mermaid
flowchart TB
    subgraph Domain
        Rule[Rules]
        Policy[Policies]
    end

    subgraph UseCase
        UC[UseCases]
    end

    subgraph Adapter
        DB[DB]
        ExternalAPI[External API]
    end

    UC --> Rule
    UC --> Policy
    UC --> DB
    UC --> ExternalAPI
```

---

## 2. Responsibilities & Boundaries (SRP)

| Element | Responsibility | Change Reason |
|---|---|---|
| | | |

---

## 3. Key Relationships (Only where necessary)
> Draw only boundary/extension-critical relationships.

```mermaid
classDiagram
    class UseCase {
        +execute(input)
    }
    class Rule {
        +apply()
    }
    class Repository {
        <<interface>>
        +save(model)
    }

    UseCase --> Rule
    UseCase --> Repository
```

---

## 4. Public API List (Required)

```text
UseCase:
- <UseCaseName>.execute(input): Result

Domain:
- <RuleOrPolicy>.apply(model, ...): Output

Ports:
- <Repository>.save(model): void
- <ExternalPort>.call(request): response
```

---

## 5. Contracts (Required where it matters)

| Target (Port/Adapter) | Preconditions | Errors | Notes (timeout/retry/idempotency/etc.) |
|---|---|---|---|
| | | | |

---

## 6. Detailed Flows (Only for risky/complex flows)
```mermaid
sequenceDiagram
    participant UC
    participant D as Domain
    participant A as Adapter

    UC ->> D: validate(...)
    D -->> UC: ok / ng
    UC ->> A: persist/integrate(...)
```

---

## 7. Failure Modes & Handling (Required)

| Failure Type | Handling Policy | User Impact | Observability |
|---|---|---|---|
| Validation error | | | |
| External dependency failure | | | |
| Concurrency conflict | | | |
| Retry / fallback | | | |

---

## 8. Test Design (Required)

| Layer | What to test | Notes |
|---|---|---|
| Domain | rule coverage | fast, deterministic |
| UseCase | flow + representative errors | focus on orchestration |
| Adapter | contract / IO behavior | mocked boundaries where needed |
| E2E | critical journeys only | minimal |

---

## 9. Logging & Operations
- Log policy:
- Key log points:
- Incident triage steps:
